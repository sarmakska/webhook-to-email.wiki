# webhook-to-email

Tiny, production-grade webhook receiver. POST anything, get an email. Optional Slack fan-out, HMAC verification, single-attempt retry.

Built by [Sarma](https://sarmalinux.com). MIT licence.

---

## What this is

A roughly 200-line Node.js service that turns webhook traffic into formatted emails and, optionally, Slack messages. Drop it next to any service that emits webhooks: Stripe, GitHub, Typeform, Calendly, Cal.com, Vercel, Linear, Sentry, Twilio, or your own cron jobs. Point the webhook at this service, it verifies the signature when a secret is configured, formats a readable email, and sends it via Resend. It is stateless, keeps no database, and logs to stdout.

## Who this is for

- Developers who want a single notification destination for all their SaaS webhooks rather than one inbox rule per service.
- Teams who need a readable email per event instead of raw JSON buried in a logging tool.
- Anyone forwarding Cal.com bookings, Stripe payments, or GitHub activity straight to an inbox.

## Architecture in depth

The service is a single Express app with one meaningful route, `POST /hooks/:source`, plus `GET /` and `GET /health` for liveness. The request lifecycle is deliberately linear so that the whole thing fits in your head:

1. **Raw body capture.** The JSON body parser is configured with a `verify` hook that stashes the exact raw bytes on `req.rawBody` before parsing. HMAC has to run against the raw bytes, because re-serialising the parsed object would change whitespace and break the signature.
2. **Signature check.** If `WEBHOOK_SECRET` is set, the service reads the first signature header it finds among `X-Signature`, `X-Hub-Signature-256`, and `X-Stripe-Signature`, strips an optional `sha256=` prefix, recomputes `hmac_sha256(rawBody, secret)` as hex, and compares with `crypto.timingSafeEqual`. A length mismatch fails fast before the constant-time compare. No secret configured means verification is skipped entirely, which is fine for trusted internal traffic but not for anything public.
3. **Formatting.** The `:source` path segment selects a template at `src/templates/<source>.js`. If that file exists and returns an object with a `subject`, that result is used. A template that throws is caught and logged, and the request falls through to the default formatter, which pretty-prints the JSON payload into a monospace HTML block. This means an unknown source never errors, it just gets the generic treatment.
4. **Delivery.** The email is sent through Resend with one automatic retry and a 500ms backoff. Send is synchronous: the endpoint returns `200` only after the email has actually gone out, so a non-2xx response is a real signal to the sender that something failed.
5. **Optional Slack fan-out.** If `SLACK_WEBHOOK_URL` is set, the same subject and a truncated body are posted to Slack. A Slack failure is logged but never fails the request, because email is the source of truth and Slack is a convenience.

State lives only in memory for the duration of a request. There is no queue, no retry store, and no replay log, which is what keeps the deployment story to a single container.

```mermaid
sequenceDiagram
    participant Src as Webhook source
    participant App as webhook-to-email
    participant R as Resend
    participant Slack
    Src->>App: POST /hooks/:source (raw body)
    App->>App: verify HMAC (if secret set)
    App->>App: format via template or JSON
    App->>R: send email (retry once on error)
    R-->>App: ok
    App-)Slack: fan-out (optional, best effort)
    App-->>Src: 200 ok
```

See [Architecture](Architecture) for the component table and design rationale.

## Real-world examples

**Stripe payment alerts.** Create a Stripe webhook pointing at `https://your-host/hooks/stripe`, set your Stripe signing secret as `WEBHOOK_SECRET`, and the bundled template turns `invoice.paid` and `customer.subscription.created` into clean emails with the amount, customer, and invoice number. Stripe sends the `sha256=` prefixed hex the service already understands.

**GitHub push and PR notifications.** Add a repository webhook to `https://your-host/hooks/github` with content type `application/json` and your secret as `WEBHOOK_SECRET`. GitHub signs with `X-Hub-Signature-256`, which the verifier reads automatically. Pushes arrive as a per-commit summary, and pull request events arrive with the action, number, and title.

**Cal.com booking forwards.** Point a Cal.com `BOOKING_CREATED` webhook at `https://your-host/hooks/cal` and the booking lands in your inbox with attendee, title, and start time, so a new booking is one glance away without opening the dashboard.

**Anything else, with zero config.** Send any JSON to `/hooks/<name>` where no template exists and you get a pretty-printed email. That is enough to wire up a Typeform response, a Vercel deploy hook, or an internal cron heartbeat in seconds, and you can promote it to a real template later.

## Troubleshooting

- **The service exits immediately on start.** `RESEND_API_KEY` and `NOTIFY_EMAIL` are mandatory. The process logs the missing variable and exits with code 1 by design. Check your `.env` is present and loaded.
- **Every request returns 401 Invalid signature.** `WEBHOOK_SECRET` is set but the signature does not match. Confirm the sender signs the exact raw body, that you are using the same secret on both ends, and that the header is one of `X-Signature`, `X-Hub-Signature-256`, or `X-Stripe-Signature`. To test without signing, unset `WEBHOOK_SECRET` and restart.
- **No email arrives but the request returns 200.** A 200 means Resend accepted the send. Check the Resend dashboard for the message, verify `NOTIFY_EMAIL` is correct, and look in spam. If you have not verified a sending domain, set `FROM_EMAIL` to a verified domain, since unverified senders are frequently filtered.
- **Request returns 500.** The send failed after one retry, or a template threw in a way that escaped. The error body and stdout log carry the message. The most common cause is an invalid `RESEND_API_KEY` or an unverified `FROM_EMAIL`.
- **My template never fires.** The filename must match the `:source` path segment exactly, for example `/hooks/stripe` needs `src/templates/stripe.js`, and the function must return an object containing a `subject`. Returning `null` is the documented way to fall through to the default formatter.
- **Large payloads are rejected.** The JSON body limit is 1mb. Raise the `limit` on the `express.json` middleware in `src/index.js` if a source sends more.

## Wiki pages

- [Architecture](Architecture): fan-out diagram, request sequence, component table, design rationale
- [Quick-Start](Quick-Start): install, env vars, first webhook, Stripe and GitHub setup, Slack fan-out
- [HMAC-Verification](HMAC-Verification): signature formats, verification logic, per-source setup
- [Per-Source-Templates](Per-Source-Templates): writing formatters, bundled examples
- [Configuration](Configuration): all environment variables
- [Deployment](Deployment): Docker, docker-compose, Fly.io, Render, Railway
- [Production-Checklist](Production-Checklist): TLS, rate limiting, domain verification, monitoring
- [Roadmap](Roadmap): what is shipped and what is next

## Repository

[github.com/sarmakska/webhook-to-email](https://github.com/sarmakska/webhook-to-email)
