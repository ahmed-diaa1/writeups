# dnsx: the documented trace recursion default was wrong by a factor of 128

Upstream: [projectdiscovery/dnsx](https://github.com/projectdiscovery/dnsx), MIT licence, by ProjectDiscovery. Reported as [issue #1134](https://github.com/projectdiscovery/dnsx/issues/1134). My fork with the fix: [ahmed-diaa1/dnsx](https://github.com/ahmed-diaa1/dnsx).

## What was broken

Two numbers for the same flag.

```
README.md:124:   -trace-max-recursion int  Max recursion for dns trace (default 32767)
options.go:192:  flagSet.IntVar(&options.TraceMaxRecursion, "trace-max-recursion", 255, "Max recursion for dns trace")
```

A user reading the README expects `-trace` to follow a pointer chain up to 32,767 levels before giving up. The flag has defaulted to 255 since it was added. Nobody's trace has ever gone 32,767 levels deep, so this never broke anyone's scan, but the documentation is the contract, and someone writing a wrapper or a check against the documented default would get it wrong.

## How I found it

This one was already reported. Issue #1134 on the upstream tracker is exactly this mismatch and was still open, which made it a good second fix for the fork: small, real, and verifiable without a network.

## What changed

The README now says 255. The code is the part that is right: 255 is a sensible cap for recursion over a name that can be at most 255 octets, and raising the flag to 32,767 by default would let a hostile or looping zone keep a trace going for far longer than any useful answer needs.

I did not change the flag default. Changing behaviour to match a stale document is the wrong direction when the behaviour is the safer one.

## How it is tested

Documentation does not have a test, so the check is mechanical: `dnsx -h` prints the flag defaults from the code, and the README block that documents them was copied from that output. After the change the two agree:

```
$ dnsx -h | grep trace-max-recursion
   -trace-max-recursion int  Max recursion for dns trace (default 255)
```

## The commit

[a1a624c](https://github.com/ahmed-diaa1/dnsx/commit/a1a624c)
