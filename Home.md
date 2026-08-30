<img src="https://raw.githubusercontent.com/sudhi001/logger_server/main/docs/images/icon.svg" width="72" height="72">

# Remote Logger

**See what your mobile app is doing on someone else's phone — live, in your browser.**

[Live demo](https://logger-server-z5w8.onrender.com) ·
[Source](https://github.com/sudhi001/logger_server) ·
[Docker Hub](https://hub.docker.com/r/sudhis/logger_server) ·
[crates.io](https://crates.io/crates/logger_server)

```sh
brew install sudhi001/tap/logger-server   # macOS
cargo install logger_server               # any Rust toolchain
docker pull sudhis/logger_server:latest   # anywhere
```

![The dashboard](https://raw.githubusercontent.com/sudhi001/logger_server/main/docs/images/dashboard.jpg)

## The problem this solves

Your app works on your machine. Then a tester on the other side of the country
opens it, taps three things, and it crashes. You ask what happened; they say
*"it just closed"*.

The log line that would have told you exactly what went wrong was printed — for
a fraction of a second, on a phone you cannot reach — and then it was gone.
`adb logcat` needs a cable. Xcode needs the device on your desk.

![Without a remote logger the line dies on the device; with one it reaches you](https://raw.githubusercontent.com/sudhi001/logger_server/main/docs/images/why.svg)

This is a small server **you** run. Your app posts its log lines to it, and you
watch them arrive live in a browser tab.

## How it works

![Three steps](https://raw.githubusercontent.com/sudhi001/logger_server/main/docs/images/how-it-works.svg)

1. **Your app sends** — a few lines of code post log lines to your server. Each
   build carries its own token, so you know which phone a line came from.
2. **The server stores and fans out** — it writes to a database file and, at the
   same moment, pushes to anyone watching. Neither waits for the other.
3. **You watch** — lines appear as they happen. No refresh, no polling.

## Get told when something breaks

Alert rules watch the stream and post to Slack, Discord, PagerDuty or any
webhook. Firing is threshold + window + cooldown — "3 errors in 5 minutes, then
quiet for 15" — so a crash loop sends one message, not a thousand.

See [[Alerting]].

## Ask an AI agent about your logs

It speaks the Model Context Protocol, so an assistant can search, correlate and
summarise your logs instead of you scrolling through them.

```sh
claude mcp add --transport http logger https://your-logger.example.com/mcp \
  --header "Authorization: Bearer $LOGGER_ADMIN_TOKEN"
```

See [[Connect an AI Agent|Connect-An-AI-Agent]] — including the access levels,
and why `read` is the safer default.

## Start here

| If you want to… | Read |
|---|---|
| Get it running in two minutes | **[[Quick Start\|Quick-Start]]** |
| Send logs from your app | **[[Connect Your App\|Connect-Your-App]]** |
| Understand who can see what | **[[Security\|Security]]** |
| Call the API directly | [[API Reference\|API-Reference]] |
| Change a setting | [[Configuration\|Configuration]] |
| Deploy it properly | [[Deployment\|Deployment]] |
| Know how it works inside | [[Architecture\|Architecture]] |
| Upgrade from an older version | [[Migrating to v3\|Migrating-to-v3]] |
| Fix an error | [[Troubleshooting\|Troubleshooting]] · [[FAQ\|FAQ]] |

## Why it is this small

Rewritten from Spring Boot on the JVM to Rust. The whole thing — web server,
database, live streaming, dashboard — fits in about 11 MB, which means it runs
on the free tier of anything.

| | Before (JVM) | Now (Rust) |
|---|---|---|
| Memory, idle | ~250–400 MB | **15.1 MB** |
| Memory, 400 watching | — | **~21 MB** |
| Startup | 2–5 s | **~25 ms** |
| Download size | 271 MB | **~5 MB** compressed |
| Logs per second | ~2–5 k | **~38 k** (with search indexing) |

Measured from `/proc` on the real image, not estimated. The reasoning is in
[[Architecture]].
