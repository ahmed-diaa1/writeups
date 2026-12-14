# kerbrute: clock skew looked like wrong passwords

Upstream: [ropnop/kerbrute](https://github.com/ropnop/kerbrute), MIT licence, by Ronnie Flathers. My fork with the fix: [ahmed-diaa1/kerbrute](https://github.com/ahmed-diaa1/kerbrute).

## What was broken

Kerberos pre-authentication includes a timestamp, and a KDC rejects it when its clock and the client's clock disagree by more than five minutes. The error is `KRB_AP_ERR_SKEW`. The important part is that this check happens before the password is verified, so every attempt fails, including attempts with the correct password. The result of a run against a skewed KDC is a list of failures that means nothing.

kerbrute recognised the error, but it printed it at debug level, once per attempt, and carried on:

```go
logger.Log.Debugf("[!] %v - %v", login, errorString)
```

Without `--verbose` the operator sees nothing at all, just a wall of failed logins, and concludes the password is wrong. With `--verbose` they see the same line several thousand times, which is not much better, because the line does not say that the whole run is invalid or what to do about it.

## How I found it

Reading `cmd/worker.go` to see how a failed login is reported. The skew case was already in the code, handled at debug level, and the upstream history has two earlier commits about clock skew (`Fix clock skew err #30` and `#31`), so it had bitten people before and the logging had stayed at debug through both.

## What changed

The error is recognised in one place, and the worker prints a warning once per run instead of once per attempt:

```go
var clockSkewOnce sync.Once

func warnClockSkew() {
	clockSkewOnce.Do(func() {
		logger.Log.Errorf("[!] CLOCK SKEW: the KDC and this host disagree by more than 5 minutes, so it rejects the request before checking the password.")
		logger.Log.Errorf("[!] Every attempt will be reported as a failure until the clocks agree, including correct passwords.")
		logger.Log.Errorf("[!] Sync this host to the domain controller (for example 'chronyc makestep' or 'ntpdate <dc>') and run again.")
	})
}
```

Three lines, at error level, so they appear without `--verbose`. They say what happened, what it means for the results, and how to fix it. The per-attempt detail still goes to debug for anyone who wants it. `sync.Once` is what keeps a 10,000-user spray from printing 10,000 copies.

The detection also got less brittle. Upstream matched the full string `KRB_AP_ERR_SKEW Clock skew too great`, which misses any KDC that words the message differently. It now matches the error code, with the message text as a fallback:

```go
func IsClockSkew(message string) bool {
	return strings.Contains(message, ClockSkewMessage)
}
```

Both call sites, the spray worker and the username enumeration worker, use it, because enumeration hits the same wall.

## How it is tested

`TestClockSkewWarnsOnce` in `cmd/worker_test.go` swaps stdout for a pipe, calls the warning twice, and counts the occurrences of `CLOCK SKEW` in the output. It expects exactly one, and it also asserts the output contains the fix hint, so a future edit cannot quietly drop the part that tells the user what to do.

`go test ./cmd/...` passes.

## The commit

[408c741d1e](https://github.com/ahmed-diaa1/kerbrute/commit/408c741d1e)
