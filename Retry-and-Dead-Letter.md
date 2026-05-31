# Retry and Dead-Letter

Delivery is decoupled from the request. `POST /hooks/:source` enqueues the rendered message and returns `202` immediately. A background worker drains the queue, retrying failed deliveries with exponential backoff, and writes anything that fails every attempt to a durable dead-letter inbox.

## Retry queue

The queue (`src/queue.js`) attempts each job up to `RETRY_MAX_ATTEMPTS` times. Between attempts it waits an exponentially growing delay with full jitter:

```
delay(attempt) = random(0, min(baseDelayMs * 2^attempt, maxDelayMs))
```

| Variable | Default | Meaning |
|---|---|---|
| `RETRY_MAX_ATTEMPTS` | 5 | Attempts before dead-lettering |
| `RETRY_BASE_DELAY_MS` | 500 | Base delay, doubled each attempt |
| `RETRY_MAX_DELAY_MS` | 30000 | Cap on a single backoff delay |

Full jitter spreads retries randomly within the window, so a provider recovering from an outage is not hit by a synchronised burst. Only an email send failure triggers a retry; Slack and Telegram fan-out failures are logged and ignored.

The `GET /` endpoint reports the current queue depth, and `GET /dead-letter` reports the count of recorded failures.

## Dead-letter inbox

When a job exhausts every attempt, it is recorded in the dead-letter inbox (`src/deadletter.js`):

- Appended to a JSON Lines file at `DEAD_LETTER_FILE` (default `./data/dead-letter.jsonl`) so it survives a restart.
- Held in a bounded in-memory ring (the most recent 100 by default) so the listing endpoint is fast.

Each entry looks like:

```json
{
  "id": "ltm3k9-a1b2c3",
  "ts": "2026-05-31T10:00:00.000Z",
  "source": "stripe",
  "subject": "Invoice paid: 99.00 GBP",
  "attempts": 5,
  "error": "resend rejected: invalid api key",
  "payload": { "type": "invoice.paid", "data": { "object": { "amount_paid": 9900 } } }
}
```

### Browse failures

```bash
curl http://localhost:3000/dead-letter         # most recent 50
curl 'http://localhost:3000/dead-letter?limit=200'
```

The endpoint returns failures most recent first. Because entries contain the original payload, keep this endpoint behind your platform auth or a private network if your payloads are sensitive.

### Replay failures

The stored `payload` is the original webhook body, so replay is a short script that re-POSTs each line:

```bash
while read -r line; do
  src=$(echo "$line" | jq -r .source)
  echo "$line" | jq -c .payload | \
    curl -sS -X POST "http://localhost:3000/hooks/$src" \
      -H "Content-Type: application/json" --data-binary @-
  echo
done < data/dead-letter.jsonl
```

If `WEBHOOK_SECRET` is set you will need to sign each replayed request, since the verifier runs on replays too.

## Graceful shutdown

On `SIGTERM` or `SIGINT` the service flushes any undelivered jobs still in the queue to the dead-letter inbox before exiting, so a planned restart or redeploy never silently drops queued work. A hard crash can still lose a job that is mid-retry; if you need durability across crashes, put a real broker in front.

## Persistence in containers

The Docker image creates `/app/data`, and the docker-compose file mounts a named volume there. Mount a volume at `/app/data` (or point `DEAD_LETTER_FILE` elsewhere) on any platform so the inbox survives redeploys.
