# Engineering context

## About this repository

This repository implements the IBM MQ transport for NServiceBus.

- `src/` — implementation and tests
- `.github/workflows/` — CI pipelines

## Start here

- [Component documentation](https://docs.particular.net/transports/ibmmq/) — what IBM MQ versions and transport settings are supported
- [Repository README](../README.md) — package overview and support links
- [Contributing](https://docs.particular.net/platform/contributing) — contribution process

## Upstream contracts

- [NServiceBus: message dispatchers](https://github.com/Particular/NServiceBus/blob/master/docs/message-dispatchers.md) — dispatch consistency, batching, and delivery properties
- [NServiceBus: message receivers](https://github.com/Particular/NServiceBus/blob/master/docs/message-receivers.md) — concurrency, cancellation, and shutdown
- [NServiceBus: for downstream components](https://github.com/Particular/NServiceBus/blob/master/docs/README.md#for-downstream-components) — the Core contracts relevant to this component

## Decisions and rationale

- [Architecture and design decisions](decisions/)

Keep this index current when a canonical source is added, replaced, or retired; link, do not copy.
