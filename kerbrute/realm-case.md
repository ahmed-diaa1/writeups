# kerbrute: the realm was forced to upper case

Upstream: [ropnop/kerbrute](https://github.com/ropnop/kerbrute), MIT licence, by Ronnie Flathers. My fork with the fix: [ahmed-diaa1/kerbrute](https://github.com/ahmed-diaa1/kerbrute).

## What was broken

kerbrute builds a `krb5.conf` in memory before it talks to a KDC. The line that produced the realm was this:

```go
realm := strings.ToUpper(options.Domain)
```

So `-d corp.example.com` asked the KDC for tickets in the realm `CORP.EXAMPLE.COM`. On Active Directory that is harmless, because AD compares realm names without regard to case. Kerberos itself does not require that, and MIT and Heimdal KDCs compare the realm byte for byte. Point kerbrute at a MIT KDC whose realm is configured as `corp.example.com` and the KDC rejects the request with `KDC_ERR_WRONG_REALM`. Every attempt fails, and the failure looks like a bad password or a bad username, not like a realm mismatch.

The same line made a second case impossible. Plenty of Kerberos installations outside AD have a realm that is not the domain: `example.com` with realm `EXAMPLE.ORG` is normal. There was no flag to say so, so those installations could not be tested at all.

## How I found it

Reading `session/session.go` to work out how the tool assembles its Kerberos config. The `ToUpper` call sits one line above the config template, and it is the kind of line that only exists because the author had one kind of KDC in mind.

## What changed

The domain is now used exactly as it was typed, and there is a `--realm` flag for the case where the realm genuinely differs:

```go
realm := options.Realm
if realm == "" {
    realm = options.Domain
}
```

The flag is wired through `cmd/kerbrute.go` and `cmd/setup.go` into `KerbruteSessionOptions.Realm`. The default behaviour changes only for people who were relying on the upper-casing: on AD nothing changes, because the realm matches either way.

## How it is tested

Upstream had no tests at all, so this came with the first ones in `session/`:

- `TestRealmKeepsDomainCase` builds a session with `corp.Example.com` and asserts the generated krb5 config contains `default_realm = corp.Example.com`, not the upper-cased form.
- `TestRealmOverride` passes `Domain: corp.example.com` with `Realm: AD.EXAMPLE.COM` and asserts the override wins.
- `TestEmptyDomainRejected` covers the case where neither is given.

`go test ./session/... ./cmd/...` passes.

## The commit

[fc99a347c0](https://github.com/ahmed-diaa1/kerbrute/commit/fc99a347c0)
