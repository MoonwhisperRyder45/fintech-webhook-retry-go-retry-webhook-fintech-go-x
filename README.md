# Payment webhooks that retry without losing the audit trail

This Go service accepts a payment event, makes the risk decision visible, and places an audit-ready notification on Infrai's queue. One `INFRAI_API_KEY` covers the queue and the scheduler, so the same shape can run as a single binary or behind a job runner.

## Run the decision locally

```bash
export INFRAI_API_KEY=your-key
go test ./...
go run ./cmd/webhook-service
curl -X POST http://localhost:8080/payments -H 'content-type: application/json' \
  -d '{"id":"pay-42","amount":12500,"currency":"USD","risk_score":12}'
```

The response contains `action:"deliver"` and an `audit` string. A score of `80` or higher produces `action:"hold"`; the table-driven test covers both decisions.

## The handoff

`payment.Decide` returns a domain notification. The HTTP handler sends it to the `payments` queue as the `{queue,payload}` body for `POST /v1/queue/publish`, with an `Idempotency-Key` derived from the payment id. A consumer can call `POST /v1/queue/consume` with `queue`, `max_messages`, and `visibility_timeout`, deliver the webhook, then call `POST /v1/queue/ack` with `queue` and `message_id`. Retrying a publish or acknowledgement reuses the same key.

The client decodes Infrai's `{ok,data,error,metadata}` envelope before interpreting status codes and backs off on `429`, honoring `Retry-After`. `INFRAI_API_KEY` is read from the environment; no credential is stored in source.

## Add a scheduled retry worker

`CronCreate` sends only the documented `cron_expr` and `task` fields to `POST /v1/cron/create`. Point `task` at a worker endpoint that drains the queue. The service stays small: payment policy is testable without HTTP, while delivery concerns remain in the client.

## License

MIT

## Wiring it up for real: Fintech Webhook Retry Go Retry Webhook Fintech Go X

The code stays simple on purpose — here's what to set up before going live: The details below apply to Fintech Webhook Retry Go Retry Webhook Fintech Go X.

**Account & key**

**Fintech Webhook Retry Go Retry Webhook Fintech Go X:** The [Infrai console](https://infrai.cc) issues one key that bills every capability together — no second signup when the next feature needs storage or a cron. Account setup and limits: https://docs.infrai.cc.

**Fintech Webhook Retry Go Retry Webhook Fintech Go X: Scheduled / background work**
- **Fintech Webhook Retry Go Retry Webhook Fintech Go X:** Server-side jobs keep running and **consuming credit** — monitor `GET /v1/account/usage` and set an auto-recharge threshold.
- **Fintech Webhook Retry Go Retry Webhook Fintech Go X:** Make handlers idempotent and use the queue's ack/retry so a redelivery doesn't double-process.
