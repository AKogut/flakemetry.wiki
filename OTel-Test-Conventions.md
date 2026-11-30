# OTel Test Conventions

This page has moved to the documentation site:
**[OpenTelemetry test conventions](https://akogut.github.io/flakemetry/concepts/otel-conventions)**.

It is the span and attribute model every reporter emits to: the span hierarchy, run and case
attributes, status mapping, the fingerprint, and how OTLP maps onto the ingestion contract. The
machine-readable source is
[`packages/contracts/src/otel.ts`](https://github.com/AKogut/flakemetry/blob/main/packages/contracts/src/otel.ts),
and the reasons for building on OpenTelemetry are in
[ADR-0002](https://github.com/AKogut/flakemetry/blob/main/docs/adr/0002-otel-native-ingestion.md).

The July 2026 version of this page is in its [history](https://github.com/AKogut/flakemetry/wiki/OTel-Test-Conventions/_history).
