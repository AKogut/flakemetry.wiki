# Test Identity Engine

This page has moved to the documentation site:
**[Test identity](https://akogut.github.io/flakemetry/concepts/test-identity)**.

It covers why a naive key fails, the levels of resolution (exact, moved, renamed), parameters and
variants, how to correct a wrong match by hand, and how the resolver prefers a new identity to a wrong merge. The exact
fingerprint is specified in
[OTel conventions](https://akogut.github.io/flakemetry/concepts/otel-conventions#fingerprint-l1),
and the code is [`packages/core/src/identity.ts`](https://github.com/AKogut/flakemetry/blob/main/packages/core/src/identity.ts).

The July 2026 version of this page is in its [history](https://github.com/AKogut/flakemetry/wiki/Test-Identity-Engine/_history).
