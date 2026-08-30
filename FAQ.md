# FAQ

### Is this a replacement for Crashlytics or Sentry?

No, and it is not trying to be. Those aggregate crashes across a whole user base
and tell you which one matters. This shows you a **live stream of log lines from
a specific device you care about right now**, the way `logcat` does when the
phone is plugged in. They solve different problems and coexist fine.

### Can I use it for production apps?

For **reading** logs, yes — it is authenticated and self-hosted. For **shipping
a token in a public store release**, read [[Security]] first. A token in a
downloadable binary can be extracted, which is fine for internal builds and a
deliberate decision for public ones.

### Does it cost anything to run?

No. It idles at about 11 MB of RAM in a 2.5 MB container, so the free tier of
most platforms runs it comfortably. The [live demo](https://logger-server-z5w8.onrender.com)
is on Render's free tier.

### How many devices and how much traffic can it take?

Roughly 50,000 log lines per second when clients batch, and hundreds of
simultaneous dashboard viewers at about 16 KB of memory each. For a debugging
tool that is far more headroom than you will use.

### What happens if it cannot keep up?

It refuses work rather than falling over. A full write queue returns `503` and
tells batch senders exactly how many records were dropped. A dashboard client
that cannot keep up is disconnected, then reconnects and replays what it missed.
Nothing buffers without bound. See [[Architecture]].

### Do I lose logs when it restarts?

Not on a normal restart — it flushes on `SIGTERM`. You lose the last few
milliseconds if the process is killed outright.

You do lose everything if there is no persistent volume. Mount one at `/data`,
and note that some free tiers have no persistent disk at all.

### How long are logs kept?

By default 1,000,000 rows or 7 days, whichever comes first. Both are
configurable, and both can be turned off — see [[Configuration]].

### Can I export them?

Yes, and it streams, so exporting a very large table does not spike memory:

```sh
curl "$URL/api/v1/logs/export?format=ndjson" -H "x-admin-token: $ADMIN" > backup.ndjson
```

### Can several people watch at once?

Yes. Everyone with the admin token or a session sees the same live stream, and
each viewer costs about 16 KB.

### Does it work with something other than a mobile app?

Yes — anything that can make an HTTP request. [[Connect Your App|Connect-Your-App]]
has ready-made loggers for Go, Node, Python, PHP, C and C++ alongside the mobile
ones, and there are curl examples for shell scripts and CI.

### Why Rust?

The original was Spring Boot and used 250–400 MB of RAM doing nothing. This does
the same job in 11 MB and starts in 25 ms. That difference is what lets it run
on a free-tier box next to whatever else you are hosting.

### Why SQLite instead of Postgres?

The workload is append-mostly with a bounded working set. SQLite makes the whole
thing one file and one process, which is the entire operational story. A
separate database server would use more memory than the log server does.

### Can I self-host it behind my VPN?

Yes. It is one binary with no outbound calls and no CDN dependencies — the
dashboard is compiled into it — so it works on a fully isolated network.

### Can an AI assistant read my logs?

Yes — the server is an MCP endpoint. An agent can search all history, pull the
lines around any log, aggregate by level and device, and list devices, so it
answers by looking things up rather than guessing. See
[[Connect an AI Agent|Connect-An-AI-Agent]].

### Is it safe to let an agent connect?

In `read` mode, yes: it can query and nothing else. The thing to think about is
that your logs contain text your app was handed — user input, server responses —
and the agent reads that text. In `admin` mode the agent also holds a
revoke-device tool, which a log line written to look like an instruction could
try to aim. Set `LOGGER_MCP_MODE=read` unless you specifically want an agent
provisioning devices. [[Security]] covers this.

### Can I install it without Docker?

Yes, two ways:

```sh
brew install sudhi001/tap/logger-server   # macOS
cargo install logger_server               # anywhere with a Rust toolchain
```

### How fast is search?

About 10–20 ms across 100,000 rows — it is a real index, not a scan. Keeping it
costs roughly 25% of write throughput (~38k logs/second instead of ~50k), which
is a trade worth making.

### Will it tell me when something breaks?

Yes, if you add an alert rule. Rules post to Slack, Discord, PagerDuty or any
webhook when matching logs cross a threshold inside a window, then stay quiet
for a cooldown so a crash loop does not flood the channel. See [[Alerting]].

### Can a webhook URL be used to attack my network?

Not by default. The server refuses to deliver to loopback, private ranges and
link-local addresses — including 169.254.169.254, the cloud metadata endpoint —
and re-checks immediately before each delivery in case DNS changed its answer.
`LOGGER_WEBHOOK_ALLOW_PRIVATE=true` opts out for a deliberate internal relay.

### Something is broken.

[[Troubleshooting]] covers the common cases: `401`s, cookies not sticking,
`503`s under load, and logs vanishing after a restart. If none of it fits,
[open an issue](https://github.com/sudhi001/logger_server/issues).
