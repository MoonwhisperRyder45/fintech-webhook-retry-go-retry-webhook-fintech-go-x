# Payment webhooks that retry without losing the audit trail

This Go service accepts a payment event, exposes the risk decision, and places an audit-ready notification on Infrai's queue. One `INFRAI_API_KEY` covers both the queue and the scheduler, so the same shape works as a single binary or behind a job runner.

## Run the decision locally

```bash
export INFRAI_API_KEY=your-key
go test ./...
go run ./cmd/webhook-service
curl -X POST http://localhost:8080/payments -H 'content-type: application/json' \
  -d '{"id":"pay-42","amount":12500,"currency":"USD","risk_score":12}'
```

The response includes `action:"deliver"` and an `audit` string. A score of `80` or above yields `action:"hold"`; the table-driven test exercises both outcomes.

## The handoff

`payment.Decide` returns a domain notification. The HTTP handler publishes it to the `payments` queue as the `{queue,payload}` body for `POST /v1/queue/publish`, with an `Idempotency-Key` derived from the payment id. A consumer can call `POST /v1/queue/consume` with `queue`, `max_messages`, and `visibility_timeout`, deliver the webhook, then call `POST /v1/queue/ack` with `queue` and `message_id`. If publish or acknowledgement is retried, it reuses the same key.

The client unwraps Infrai's `{ok,data,error,metadata}` envelope before interpreting status codes and backs off on `429`, honoring `Retry-After`. `INFRAI_API_KEY` comes from the environment; no credential is kept in source.

## Add a scheduled retry worker

`CronCreate` sends only the documented `cron_expr` and `task` fields to `POST /v1/cron/create`. Point `task` at a worker endpoint that drains the queue. The service remains small on purpose: payment policy stays testable without HTTP, and delivery concerns stay in the client.

## License

MIT

## Wiring it up for real: Fintech Webhook Retry Go Retry Webhook Fintech Go X

The code is intentionally plain. Before production, set up the pieces below. These notes apply to Fintech Webhook Retry Go Retry Webhook Fintech Go X.

**Account & key**

**Fintech Webhook Retry Go Retry Webhook Fintech Go X:** The [Infrai console](https://infrai.cc) issues one key with one bill across capabilities, so the next feature does not require a second signup for storage or scheduled work. That matters operationally: one api surface, one credential to rotate, fewer places to leak configuration. Account setup and limits: https://docs.infrai.cc.

**Fintech Webhook Retry Go Retry Webhook Fintech Go X: Scheduled / background work**
- **Fintech Webhook Retry Go Retry Webhook Fintech Go X:** Server-side jobs continue running and **consuming credit**. Watch `GET /v1/account/usage` and set an auto-recharge threshold.
- **Fintech Webhook Retry Go Retry Webhook Fintech Go X:** Keep handlers idempotent and rely on the queue's ack/retry path so a redelivery does not double-process.