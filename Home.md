# Flakemetry

OpenTelemetry-native test intelligence: every test run is ingested as a trace, flaky tests are
scored with the reasons behind the score, and new failures get a root-cause analysis.

**The documentation site is the reference: [akogut.github.io/flakemetry](https://akogut.github.io/flakemetry/).**

This wiki was written in July 2026, while the platform was being designed. The pages the
documentation site now covers point there. Four pages are kept as the design documents of that
time, and each says so in its first line. One page, [[Branching and Git Workflow]], is kept
current here.

## Where to read

| To… | Go to |
| --- | --- |
| Understand what it does | [Introduction](https://akogut.github.io/flakemetry/guide/introduction) |
| See it running on real CI history | [Live demo](https://akogut.github.io/flakemetry/demo/) |
| Run an instance | [Self-hosting](https://akogut.github.io/flakemetry/guide/self-hosting) · [Integrating a project](https://akogut.github.io/flakemetry/guide/integrate) |
| Send test results | [Reporters](https://akogut.github.io/flakemetry/guide/reporters) · [JUnit XML](https://akogut.github.io/flakemetry/guide/junit) · [GitHub Action](https://akogut.github.io/flakemetry/guide/github-action) · [CLI](https://akogut.github.io/flakemetry/guide/cli) |
| Understand the model | [Test identity](https://akogut.github.io/flakemetry/concepts/test-identity) · [Flaky scoring](https://akogut.github.io/flakemetry/concepts/flaky-scoring) · [AI root-cause](https://akogut.github.io/flakemetry/concepts/ai-rca) · [OTel conventions](https://akogut.github.io/flakemetry/concepts/otel-conventions) · [Architecture](https://akogut.github.io/flakemetry/concepts/architecture) |
| Configure it | [Configuration](https://akogut.github.io/flakemetry/reference/configuration) · [API reference](https://akogut.github.io/flakemetry/reference/api) |
| Read the decisions and defects behind it | [Engineering notes](https://akogut.github.io/flakemetry/engineering/) · [ADRs](https://github.com/AKogut/flakemetry/tree/main/docs/adr) |
| Contribute | [CONTRIBUTING.md](https://github.com/AKogut/flakemetry/blob/main/CONTRIBUTING.md) · [Development guide](https://akogut.github.io/flakemetry/contributing/development) · [[Branching and Git Workflow]] |
| Follow the plan | [Roadmap board](https://github.com/users/AKogut/projects/14) · [Milestones](https://github.com/AKogut/flakemetry/milestones) |

## Design documents from July 2026

Written before most of the code existed. Statements that turned out plainly false are corrected
in place and say what replaced them; the rest is the thinking of that time.

- [[Product Vision]]
- [[Monetization and OSS Model]]
- [[Data Model]]
- [[Ingestion and Scaling]]

## Moved to the documentation site

[[Architecture]] · [[Test Identity Engine]] · [[Flaky Scoring]] · [[AI RCA Architecture]] ·
[[OTel Test Conventions]] · [[Roadmap]] · [[FAQ]] · [[Glossary]]
