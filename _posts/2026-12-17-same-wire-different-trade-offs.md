---
date: 2026-12-17 00:00:00 -0300
title: "Same wire, different trade-offs: benchmarking enigma-go against @qlik/api"
---

At the end of [the last post](/whose-goroutine-is-this/), I said it was time to stop talking about porting and start speaking Go out in the real world. The obvious next step was to benchmark [my fork of enigma-go](https://github.com/CatWithEyebrows/enigma-go) against [@qlik/api](https://github.com/qlik-oss/qlik-api-ts), the TypeScript library I ported the helpers from.

The easy story with a Go-versus-Node benchmark is "Go is faster and uses less memory." At first glance the numbers look like that: **790–970 MB of RAM versus 30–58 MB** for the exact same batch job.

What matters is *why*. Once profiled, most of that gap isn't Go versus JavaScript at all. It's a design trade-off baked into `@qlik/api`: **delta updates and a client-side layout cache**, trading client CPU and memory for fewer bytes on the wire. A great trade for a browser on a slow link, and a costly one for a server process or a batch job.

## First: check parity before reading timings

Both libraries run the same workloads against the same Qlik Cloud tenant, count websocket frames *below* the library layer, and compare object counts per app. If both sides aren't doing the same work, the timings mean nothing.

That check paid off on the first run. Across 31 apps on my dev tenant, Go returned **2 errors and 744 fewer objects** than `@qlik/api`. Two 612 MB apps had a sheet storing `columns` and `rows` as the string `"32"` instead of `32`. Sheet properties are free-form JSON, and I had copied `@qlik/api`'s `number` types when porting the list helpers in [the first post](/go-has-no-undefined/). Go rejected `"32"`; `@qlik/api` let it pass straight through (`col + colspan` becomes `"012"`, and sorting ranks puts `"10"` before `"9"`).

Porting caught where JavaScript was implicit; real data caught where the types *both* libraries assumed were wrong. The fork now decodes those fields with a `PropertyFloat64` type that accepts numbers, numeric strings, and `""`.

## Reading everything once: the flatten probe

With parity restored—same objects, same frames, same **93 MB** received on the wire—I ran a single-run probe (`N = 1..31` concurrent apps) that opens apps, fetches every sheet and object, and writes NDJSON.

- **Up to 8 apps at once, both libraries are roughly even** (network and engine bound).
- **From 16 apps onward, Node stops scaling.** At 31 apps, Go finished in **3.8 s** versus **6.5 s** for TypeScript (median RPC latency **158 ms** vs **432 ms**), with Node burning **8.2 s of CPU** in 6.5 s of wall time.
- **Peak RSS:** **30–58 MB** in Go versus **790–970 MB** in TypeScript.

This wasn't lazy GC. Capping V8's heap at 128 MB made TypeScript crash out of memory even *one app at a time*. It wasn't a memory leak, either: the memory is released once the session closes... with a [caveat\*](#close-caveat).

A V8 heap snapshot and a CPU profile (`node --cpu-prof`) showed what's actually happening. Under `@qlik/api`'s default session (which wraps `enigma.js`), every fetched layout is held **three times** while the session stays open:

1. `enigma.js`'s delta state (to apply JSON patches to future responses)
2. `@qlik/api`'s layout cache (built with a deep merge)
3. The layout returned to your code (plus deep copies on responses)

For a batch job that reads each object **once**, there is never a second layout to patch against—you store the whole app in triplicate (~290 MB live for one 612 MB app) for zero bytes saved. On the CPU profile, delta patching and layout-cache merges took **48%** of Node's main thread one app at a time and **58%** at 31 apps (frame parsing was ~15%, GC ~10%).

Go's own advantages here are real—a **7 MB vs 85 MB** fixed startup footprint and spreading work across every core—but most of the headline gap is library design.

## Watching a live sheet: where deltas are supposed to shine

A batch dump is the worst case for deltas, so the second workload tests what they were built for: watching a live sheet as a user makes selections.

Both sides use the same reactive pattern—`WatchLayout` in Go and `layoutSubscribe` in `@qlik/api`—fetching a layout only when the engine's `change` list invalidates an object. Setup: **20 selections** through a list object, **3 repetitions** per library, on a 25-object KPI sheet (small layout changes) and a 25-object pivot-table sheet (larger changes). Both sides ran the exact same frames and layouts every time.

| Per selection (median of 3 reps) | KPI sheet (Go / TS) | Table sheet (Go / TS) |
|---|---|---|
| Data received | 109 / 55 KB (**-50%**) | 239 / 167 KB (**-30%**) |
| Time until last layout arrived (p50) | 336 / 350 ms | 339 / 362 ms |
| Client CPU | 34 / 73 ms | 54 / 93 ms |
| Live heap (all objects watched, after GC) | 2.2 / 17.5 MB | 2.2 / 18 MB |
| Peak RSS (at startup) | 18 (7) / 130 (86) MB | 18 (7) / 149 (87) MB |

Deltas do *exactly* what they're designed for: **half the bytes** on KPIs and **30% fewer** on pivot tables. On a normal link (~145 ms round trip), saving 50–100 KB doesn't change wall-clock latency, and it costs **~2× client CPU** and **~15 MB of live heap** per session (plus engine memory to keep the last sent state per handle, not measured here).

## Where the trade-off lands

Put the two workloads together and the choice is about which constraint matters:

- **Deltas and caching pay off in the browser**—especially on slow, mobile, or metered links, or big tables with small incremental updates, where halving wire bytes matters and 15 MB of heap is noise next to the browser itself.
- **They work against you on the server**—in multi-session backends or proxies (~15 MB per session is ~1.5 GB for 100 sessions vs ~0 in Go), long-running KPI watchers (~2× CPU where data-center bandwidth is cheap), and batch jobs (exports, audits, governance) that read every object once and never benefit from a patch.

`@qlik/api`'s defaults fit the browser it was built around. What's missing is a switch to turn them off for server and batch workloads—which happen to be the exact jobs people reach for Go to run.

## What I'm taking from this

A benchmark only pays off once you can explain *why* the numbers look the way they do. Counting frames below both libraries caught a real-data type bug before any timing counted, and a CPU profile plus a heap snapshot turned what looked like a dramatic RAM gap into a concrete engineering trade-off: bandwidth saved on the wire versus CPU and memory spent on the client.

Knowing which side of that trade-off a library sits on matters a lot more. Switching languages doesn't erase constraints; it lets you decide which ones you want to live with.

---

<a id="close-caveat"></a>\* **The `close()` caveat:** `await session.close({ websocketCloseDelay: 0 })` resolves before the underlying TCP/TLS socket actually finishes closing. Because `enigma.js` only clears its session delta cache when the socket's `closed` event fires, those layouts stay live for roughly a second after `close()` returns.
