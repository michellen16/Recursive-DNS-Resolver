# Recursive-DNS-Resolver

A from-scratch recursive DNS resolver in Python (built on `dnspython`), implemented as a replacement for the `host` command — it starts at the root nameservers and performs every step of resolution itself, without ever delegating to another recursive resolver like `8.8.8.8`.

## Overview

```bash
python resolve.py yahoo.com
```

prints the A, AAAA, and MX records for `yahoo.com` (plus CNAME chains where relevant) — but instead of asking a public DNS resolver to do the work, `resolve.py` queries one of the 13 hardcoded IANA root server IPs (`ROOT_SERVERS`) itself, follows referrals down through TLD and authoritative nameservers, and assembles the final answer.

Multiple domains can be looked up in one run:
```bash
python resolve.py first.com second.edu third.org
```

## How resolution works (`lookup`)

For a given `(name, record type)` query, `lookup()`:

1. **Checks an exact-match cache** first — if this exact `(name, qtype)` has already been resolved, the cached response is returned with no network traffic at all.
2. **Picks a starting point**: if any ancestor zone of the target name has already had its nameservers discovered (via the intermediate cache), it starts there instead of at the root — so resolving `illinois.edu` after `uic.edu` doesn't re-walk the root → `.edu` path from scratch.
3. **Queries servers one at a time** (`query_servers`), using UDP with a 3-second timeout, and never retries a server that already failed or didn't respond.
4. Based on each response:
   - A direct **answer** is returned (after following any CNAME chain via `handle_answer`, recursing to resolve the alias's target).
   - A **referral** (authority + additional/glue records) is followed to the next zone's nameservers. If glue A records are present, those IPs are queried directly; if a nameserver is "unglued" (no glue record), its own A record is resolved first (recursively, through the same `lookup` function) before it can be queried.
   - An **SOA** in the authority section with no answer is treated as an authoritative "no such record" and returned as-is.
   - **NXDOMAIN** short-circuits immediately.
5. Recursion depth/loops are bounded with an `in_progress` set (so a name can't be resolved while it's already being resolved, and at most 10 lookups can be in flight at once) and failures degrade to a `SERVFAIL` response rather than raising an exception.

## Caching

Two caches persist for the life of the process (stored as function attributes on `lookup`):
- **`exact_cache`** — keyed by `(name, qtype)`; an identical repeated query (e.g. looking up `uic.edu` twice) is served from cache with zero additional queries.
- **`intermediate_cache`** — keyed by zone name, storing the nameserver IPs discovered for that zone; this lets related lookups (e.g. `uic.edu` then `illinois.edu`) skip re-resolving shared ancestor zones like `.edu`.

## Error handling

- All queries use a 3-second timeout and IPv4 only.
- A server is queried at most once per lookup; non-responsive or erroring servers are skipped rather than retried.
- All failure paths (timeouts, malformed responses, exhausted referral chains) resolve to a `SERVFAIL`-coded response instead of an unhandled exception, so the program never crashes or prints a stack trace — it just omits results it couldn't resolve.

## Files

- `resolve.py` — the full resolver and CLI: `collect_results`, `lookup` (the recursive resolution engine), and `print_results`

## Requirements

```bash
pip install dnspython
```

## Context

This was built as coursework in CS 450 on how DNS resolution actually works end-to-end — hardcoding only the root server addresses and manually implementing referral-following, glue/unglued nameserver handling, CNAME chasing, caching, and robust error handling that a typical recursive resolver performs under the hood.
