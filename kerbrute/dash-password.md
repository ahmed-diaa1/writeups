# kerbrute: a password starting with a dash could not be sprayed

Upstream: [ropnop/kerbrute](https://github.com/ropnop/kerbrute), MIT licence, by Ronnie Flathers. My fork with the fix: [ahmed-diaa1/kerbrute](https://github.com/ahmed-diaa1/kerbrute).

## What was broken

`passwordspray` takes the password as the second positional argument:

```
kerbrute passwordspray -d corp.com users.txt Summer2026!
```

That works until the password starts with a dash. Then the command line looks like this:

```
kerbrute passwordspray -d corp.com users.txt -Summer2026!
```

and cobra, the argument parser kerbrute uses, reads `-Summer2026!` as a bundle of short flags. The run dies before it sends anything:

```
Error: unknown shorthand flag: 'S' in -Summer2026!
```

Passwords that start with a dash are not exotic. `-Summer2026!`, `-Password1`, `-changeme` all satisfy a typical complexity policy, and any of them was impossible to spray without knowing a trick that the tool never mentioned.

The trick is a `--` separator, which tells cobra to stop parsing flags and treat the rest as positional arguments. It works, and it is what the shell tools do. But a user hitting the error above has no way to know that, because the command's own help text described the password as a plain positional argument and nothing else.

## How I found it

Reading `cmd/passwordspray.go`, which accepted the password only as `args[1]`. It reproduces in one command, against the built binary, with no KDC involved:

```
$ kerbrute passwordspray -d corp.com users.txt -Summer2026!
...
unknown shorthand flag: 'S' in -Summer2026!
```

And with the flag added, the same password reaches the request:

```
$ kerbrute passwordspray -d corp.com users.txt -p '-Summer2026!' --dc 127.0.0.1
> Using KDC(s): 127.0.0.1:88
> [!] user1@corp.com:-Summer2026! - NETWORK ERROR - Can't talk to KDC. Aborting...
```

There is no KDC on 127.0.0.1 in that second run, which is the point: the password was parsed and used instead of being eaten by the argument parser.

## What changed

There is now a `-p/--password` flag, and the positional form still works:

```
kerbrute passwordspray -d corp.com users.txt -p '-Summer2026!'
kerbrute passwordspray -d corp.com users.txt -- -Summer2026!
```

The resolution lives in one small function so it can be tested without running a spray:

```go
func resolveSprayPassword(args []string, flagPassword string) (string, error) {
	if flagPassword != "" {
		return flagPassword, nil
	}
	switch {
	case len(args) == 2:
		return args[1], nil
	case len(args) > 2:
		return "", fmt.Errorf("too many arguments: expected <username_wordlist> <password>, got %d. Quote the password or pass it with -p", len(args))
	default:
		return "", fmt.Errorf("you must specify a password to spray with, or --user-as-pass")
	}
}
```

The flag wins if both are given, which is the least surprising rule. The error messages changed too: "too many arguments" is what you get when a password contains an unquoted space and the shell splits it into two arguments, and saying so is more useful than the old "you must specify a password" that appeared in that situation. Both forms are documented in the command's long help, since the whole bug was that the workaround was invisible.

## How it is tested

Seven tests in `cmd/passwordspray_test.go`, none of which need a KDC:

- the plain positional case
- a dash-leading password arriving after `--`
- the flag form
- the flag winning over a positional value
- no password at all
- too many arguments
- the flag being registered with `p` as its shorthand, which is the part that silently breaks if someone renames it later

`go test ./cmd/...` passes.

## The commit

[38cab4972e](https://github.com/ahmed-diaa1/kerbrute/commit/38cab4972e)
