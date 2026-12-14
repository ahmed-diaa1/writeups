# kerbrute: disabled, expired and locked accounts all read as "USER LOCKED OUT"

Upstream: [ropnop/kerbrute](https://github.com/ropnop/kerbrute), MIT licence, by Ronnie Flathers. My fork with the fix: [ahmed-diaa1/kerbrute](https://github.com/ahmed-diaa1/kerbrute).

## What was broken

Kerberos has one error code, `KDC_ERR_CLIENT_REVOKED`, for three different situations: the account is locked out, the account is disabled, or the account has expired. The protocol does not say which one you hit, and it cannot, because the KDC is deliberately vague.

kerbrute turned that code into one message:

```go
return true, "USER LOCKED OUT"
```

and in safe mode:

```go
return false, "USER LOCKED OUT and safe mode on! Aborting..."
```

The first line is wrong two times out of three. That matters in a real engagement. A locked-out account will unlock itself after the domain's lockout duration, so waiting is a sensible response. A disabled or expired account will never unlock, so waiting is wasted time and the operator is looking for a lockout that was never triggered. Worse, they may conclude they caused it and stop spraying, when nothing they did locked anything.

In safe mode it is worse again. Safe mode exists to stop a spray before it locks out the whole user list, so aborting on a locked account is right. Aborting on a disabled service account that happened to be in the list is not, because that account could never log in and the spray against everyone else was still safe to finish.

## How I found it

Reading `session/errors.go` while tracing which failures stop a run. The single message for a three-way error code stood out, and the safe-mode branch made the consequence obvious.

## What changed

The message names all three causes and says plainly that Kerberos will not tell you which:

```go
const RevokedMessage = "ACCOUNT REVOKED - locked out, disabled or expired (Kerberos does not say which)"
```

Safe mode still aborts, because that is what safe mode is for and an abort is the conservative choice when the cause is unknown. The difference is that the message now describes the situation accurately instead of sending the operator after a lockout:

```go
if k.SafeMode {
    return false, RevokedMessage + " and safe mode on! Aborting..."
}
return true, RevokedMessage
```

## How it is tested

Two tests in `session/errors_test.go`, built around the real error string a KDC returns:

- `TestRevokedAccountIsNotCalledLockedOut` feeds the actual `KDC_ERR_CLIENT_REVOKED` message through `HandleKerbError` and asserts the result mentions disabled and expired accounts, and does not contain "LOCKED OUT".
- `TestRevokedAccountAbortsInSafeMode` asserts safe mode still stops the run, so the fix does not quietly remove the protection.

`go test ./session/...` passes.

## The commit

[f70dbcfecd](https://github.com/ahmed-diaa1/kerbrute/commit/f70dbcfecd)
