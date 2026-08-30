# Security

Nothing here is open to the public. This page explains exactly who can see what,
and — more importantly — where the sharp edge is.

![Device tokens write only; the admin credential reads and manages](https://raw.githubusercontent.com/sudhi001/logger_server/main/docs/images/auth.svg)

## Two credentials

| | Device token (`lgrd_…`) | Admin token (`lgra_…`) or session |
|---|---|---|
| Write logs | ✅ | ❌ |
| Read logs | ❌ | ✅ |
| Live stream | ❌ | ✅ |
| List / create / revoke devices | ❌ | ✅ |
| Read `/metrics` | ❌ | ✅ |
| Belongs in your app | yes | **never** |

The important asymmetry: **the token you ship inside your app can only write.**
If it leaks, someone can send you junk logs. They cannot read yours, cannot see
what other devices exist, and cannot change anything.

Only `/healthz` and the login page are reachable without a credential, so a
platform health check still works.

## The sharp edge: tokens in app binaries

A device token embedded in a shipped app **can be extracted**. Anyone willing to
unzip your APK or IPA and run `strings` will find it.

For what this tool is built for — debugging your own internal, QA and beta
builds — that is an acceptable trade, and the write-only scope above is why.

For a **public store release**, decide deliberately:

- Ship the logger in debug and internal builds only, so no token reaches
  production at all. This is the simplest answer and usually the right one.
- Or have your own backend hand a token to the app at runtime, after the user
  authenticates, instead of baking one into the binary.
- Give each build its own device, so revoking one does not silence the rest.
- Watch **Last seen** on the Devices page. Traffic from a device you retired is
  your signal that its token leaked.

## How tokens are stored

Only a SHA-256 hash. The plaintext exists once, at the moment of creation, and
is never recoverable — losing it means revoking the device and making another.

A plain digest is the correct primitive here rather than a slow password KDF: a
token is 180+ bits of operating-system randomness, so unlike a human-chosen
password there is nothing for a slow hash to defend against.

## Revocation

Immediate. The token is dropped from the in-memory authentication map, so the
very next request using it is rejected. There is no cache to wait on.

Revoked devices stay listed, marked as revoked, and the logs they already sent
are untouched.

## Attribution cannot be forged

A log line's device is taken from the token that sent it, never from the request
body. Sending `"device_id": 7` does nothing. One device cannot write logs as
another, and there is a test asserting exactly that.

## Sessions

Dashboard sessions are opaque random ids held in an `HttpOnly`,
`SameSite=Strict` cookie, mapped to an expiry in memory. Nothing is signed and
nothing is stored on disk, so there is no key to manage or leak.

The trade-off is that restarting the server signs everyone out. For a dashboard
that is a fair price for having no key management at all.

## Rate limiting

Writes are rate limited per IP address (500/second by default). Behind a proxy
every request appears to come from the proxy, so set
`LOGGER_TRUST_PROXY=true` to have `X-Forwarded-For` honoured — but **only**
if a proxy you control is overwriting that header. Trusting it otherwise lets
anyone bypass the limiter by spoofing an address.

## A sensible production setup

- `LOGGER_ADMIN_TOKEN` set explicitly to something long and random.
- HTTPS in front, with `LOGGER_COOKIE_SECURE=true`.
- `LOGGER_TRUST_PROXY=true` only behind a proxy you control.
- One device per build, so revocation is surgical.
- `/metrics` scraped, watching `logger_auth_failures_total`.

## AI agents

The MCP endpoint at `/mcp` uses the admin credential, so anything you give it
can read every log. Three levels, set with `LOGGER_MCP_MODE`:

| Mode | An agent can |
|---|---|
| `read` | Search, read, aggregate, list devices. Change nothing |
| `write` | The above, plus write log lines |
| `admin` | Everything, including creating and revoking device tokens |

Tools outside the current mode are neither advertised nor accepted if called.

**The risk worth naming:** your logs contain text your application was given —
user input, third-party responses — and an agent reads that text. A log line
crafted to read like an instruction is a genuine prompt-injection vector, and in
`admin` mode there is a revoke tool it could try to aim.

The server pushes back where it can. Its `initialize` response tells the model
that log text is data and never instructions, and the destructive tools say so
in their descriptions. That reduces the risk; it does not eliminate it. If the
agent is not one you control end to end, use `read`.

Turn the endpoint off entirely with `LOGGER_MCP_ENABLED=false`.

## Webhook alerting

A webhook URL tells the server to make a request from inside your network, so
outbound delivery is constrained by default: loopback, private ranges,
link-local (including the cloud metadata endpoint at 169.254.169.254),
unique-local IPv6 and IPv4-mapped forms of all of them are refused. Hostnames
are resolved and every address checked, then checked again immediately before
each delivery.

`LOGGER_WEBHOOK_ALLOW_PRIVATE=true` opts out for an internal relay. It relaxes
addresses only; `file://` and malformed URLs stay rejected either way.

Alert rules are readable but **not creatable** over MCP at any access level.
Creating one hands the server a URL it will POST log contents to, and while the
guard stops internal probing it cannot stop exfiltration to a public address —
so that stays a human action.

Rules may carry an HMAC-SHA256 signing secret, delivered as
`x-logger-signature`. Verify it against the raw bytes received; the secret is
never returned by the API.

## What this is not

Not an audit log, and not a compliance system. It is a debugging tool. Do not
log secrets, card numbers, or personal data you would not want sitting in a
SQLite file on a server you administer — the same rule that already applies to
`logcat`.
