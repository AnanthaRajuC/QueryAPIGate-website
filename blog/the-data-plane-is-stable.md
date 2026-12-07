# The data plane is stable. Here is what that promises.

Five weeks ago we wrote about a [prototype](Guide.dc.html?p=python-decides-rust-serves): a small Rust process in
front of QueryAPIGate that serves saved-query reads itself and leaves every decision to Python. QueryAPIGate 0.58
makes it stable. This post is about what that word covers, what it leaves out, and what it took to say it.

## What it does, in one paragraph

The data plane takes the public port. The first time a scoped key calls a saved query, it forwards the call to
Python, which answers as usual and hands back a **plan**: the statement to send, the columns to mask and how, and
digests of the rows the verdict came from. On later calls the data plane re-reads those rows, serves the call only
if they still match, and reports the run to Python, which records it as if it had served it. Anything it doesn't
handle goes to Python unchanged. It never answers 401 or 403 on its own, so it can never disagree with Python about
one.

## What the promise covers

From 0.58 on, the data plane is under the same compatibility promise as the rest of QueryAPIGate. These don't
change in a minor release except through the deprecation process:

- the `queryapigate-dataplane` binary in the image;
- its settings, `QUERYAPIGATE_DATAPLANE_*` and `QUERYAPIGATE_BIND`;
- the Helm chart's `dataplane` values;
- the `X-QAG-Served-By` header, which says which process answered;
- and the rule behind all of it: **a call it serves is answered as Python would answer it, header for header, and
  recorded as Python records it.**

That last line is the one that matters. You don't have to know which process answered a call: the body, the headers,
the errors and the history row are the same either way. CI checks it on every change with a differential gate that
sends the same calls to Python directly and through the data plane, and compares the answers whole.

## What it doesn't cover

Two things are left out on purpose.

**Which calls it serves.** Today that's reads of saved queries on PostgreSQL, MySQL and MariaDB, with a scoped key in
the `default` workspace, from the second call on. A later release may serve more. Since a call is answered the same
whichever process answers it, serving more isn't a change you'd notice, except in the `X-QAG-Served-By` header and
the CPU graph.

**What passes between it and Python.** The `X-QAG-` headers it adds, its plans and the `/internal/` routes are
private to one release. The image ships both binaries, so a deployment's two processes always come from one release,
and a data plane paired with a Python from another release serves nothing.

## What it took

QueryAPIGate graduates a feature when it meets six terms, written down in
[ADR 0017](https://github.com/AnanthaRajuC/QueryAPIGate/blob/main/documentation/adr/0017-what-graduates-for-1-0-0-rc1.md).
For the data plane:

1. **Tested for real in CI.** The differential gate runs against PostgreSQL 16 (also over TLS and behind PgBouncer),
   MySQL 8.4 and MariaDB 11.4, with runs written to a ClickHouse run store, and rate limits and cached answers kept in
   Redis, Valkey, Dragonfly and Garnet. None of its tests may skip. The image's smoke test and the Helm chart on kind
   each serve a call through it.
2. **A security review of the shipped form.** Since it shipped in 0.47 it had learned rate limits (0.48), keyset
   pages and compression (0.54), TLS to the database (0.56), and cached answers and pool shares (0.57): 14 changes,
   about 4,500 lines. The review on 2026-12-04 read all of it against Python's own path and found ten issues, three of
   them medium. The worst: a key limited to some tables could be given another key's cached answer from a table it is
   refused. All ten were fixed in 0.57.0, and they're listed in the
   [threat model](https://github.com/AnanthaRajuC/QueryAPIGate/blob/main/documentation/THREAT_MODEL.md).
3. **Its shape unchanged for a release.** 0.57.0 shipped it as it graduates, and nothing in it changed before 0.58.
4. **Gaps closed or written down as limits.** They're in the deployment guide, below.
5. **The dependency versions tested are the ones shipped.** Its crates are locked and built with a pinned toolchain,
   and `cargo audit` checks them on every CI run.
6. **What may still be added is written down:** settings, chart values, and calls it serves.

## The limits

[DEPLOYMENT.md](https://github.com/AnanthaRajuC/QueryAPIGate/blob/main/documentation/DEPLOYMENT.md#a-rust-data-plane-in-front-of-q)
lists them, so nobody finds them in production:

- With tracing on, it serves nothing: every call goes to Python, which traces it.
- It isn't in the PyPI package, only the image. It isn't for FIPS 140 deployments: its cryptography is ring and
  RustCrypto, not a validated module.
- Without a run store, one pod's Python records about 17,000 of its runs a second. Keep a pod's data plane near
  2 CPUs and scale out with pods, or write runs to ClickHouse
  ([guide 65](https://github.com/AnanthaRajuC/QueryAPIGate/blob/main/how-to/65-keep-runs-in-clickhouse.md)), where it
  kept up at 20,000 a second.

## What you get for it

On the calls it serves, it measured 3.2-9.4x the calls a second per gateway core, with p99 lower in every cell
([Performance, v5](https://github.com/AnanthaRajuC/QueryAPIGate/blob/main/documentation/PERFORMANCE_V5.md)). A key
with a rate limit made 4.4x the calls a second per gateway core that it makes on Python alone. In a quicker test on a
laptop, a saved query with a `cache_ttl` answered its hits at 26,867 calls a second, against 873 on Python alone.

Every run it serves is reported to Python for history, the event log and `/metrics`. If they come faster than they can
be recorded, the ones that don't fit are counted in `/metrics` as dropped. A cache hit isn't a run, here or in Python:
it's counted in `/metrics` and leaves no history.

## Upgrading

Nothing changes. There's no schema change and no setting to change, and setting `QUERYAPIGATE_DATAPLANE_SECRET` no
longer logs a warning at startup. If you don't run the data plane, nothing starts it: the image's default command
runs gunicorn alone.

To turn it on, set `dataplane.enabled: true` in the Helm chart, or run a second container from the same image.
[Guide 64](https://github.com/AnanthaRajuC/QueryAPIGate/blob/main/how-to/64-try-the-rust-data-plane.md) walks through
it and lists which calls it serves. The decision record is
[ADR 0030](https://github.com/AnanthaRajuC/QueryAPIGate/blob/main/documentation/adr/0030-shipping-the-data-plane.md).
