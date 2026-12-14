# dnsx: a comment in a resolver file became a resolver

Upstream: [projectdiscovery/dnsx](https://github.com/projectdiscovery/dnsx), MIT licence, by ProjectDiscovery. My fork with the fix: [ahmed-diaa1/dnsx](https://github.com/ahmed-diaa1/dnsx).

## What was broken

`-r` takes a file of resolvers, one per line. The file was read like this:

```go
rs, err := linesInFile(options.Resolvers)
for _, rr := range rs {
    if resolver := prepareResolver(rr); resolver != "" {
        dnsxOptions.BaseResolvers = append(dnsxOptions.BaseResolvers, resolver)
    }
}
```

`prepareResolver` trimmed the whitespace and added `:53`, so every line that was not blank became a resolver. Resolver lists in the wild look like this, because a human wrote them:

```
# Cloudflare
1.1.1.1
# Google
8.8.8.8
```

Those two comment lines became `# Cloudflare:53` and `# Google:53` and joined the resolver pool.

With a mixed file the scan still worked, because the real resolvers were there too, but half the pool was garbage and a share of the queries went nowhere. With a file of comments alone, every query failed, and this is what the tool said:

```
[WRN] 1 domains failed to resolve (consider increasing -retry or reducing -threads)
```

Exit code 0. So a typo, a stale file, or a resolver list that was commented out for a reason all produced a clean-looking run that reported live domains as unresolvable, and a hint that sent the user off to tune retries and threads that were never the problem.

## How I found it

Reading the resolver loading block in `internal/runner/runner.go`. Upstream had just fixed blank lines in the same function (commit `fc5113f`, "skip blank entries in the resolver list"), which is the same class of bug one step further along: a blank line was handled, a comment line was not.

## What changed

The comment is removed before anything else happens to the line, in `prepareResolver`, which is the single place every resolver from a file or from `-r 1.1.1.1,8.8.8.8` passes through:

```go
func prepareResolver(resolver string) string {
	if i := strings.IndexByte(resolver, '#'); i >= 0 {
		resolver = resolver[:i]
	}
	resolver = strings.TrimSpace(resolver)
	if resolver == "" {
		return ""
	}
	...
```

Cutting at the first `#` handles both the whole-line comment and the trailing one (`9.9.9.9 # Quad9`), and the existing empty-string return already told callers to skip the entry, so no caller changed.

Behaviour after the fix, on the same binary:

```
$ dnsx -l domains.txt -r comments-only.txt
[FTL] Could not create runner: resolvers list must not be empty
```

That is a run that stops and says why, instead of a run that finishes and lies.

## How it is tested

`TestPrepareResolverDropsComments` in `internal/runner/util_test.go`, five cases: a comment line, a comment with no space after the hash, an indented comment, an inline comment after a real address, and a plain address that must still work. It sits next to upstream's existing `TestPrepareResolver`, which covers the blank-line behaviour, so the two read together.

`go test ./internal/runner/` passes, and so does `go vet ./internal/runner/`.

## The commit

[b65771e](https://github.com/ahmed-diaa1/dnsx/commit/b65771e)
