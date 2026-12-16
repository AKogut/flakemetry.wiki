# FAQ

The answers now live on the [documentation site](https://akogut.github.io/flakemetry/). Each
question below points at the page that answers it.

| Question | Answered in |
| --- | --- |
| What does it do that a test report does not? | [Introduction](https://akogut.github.io/flakemetry/guide/introduction). The July 2026 comparison with other tools is in [[Product Vision]]. |
| Which test runners does it support? | [Reporters](https://akogut.github.io/flakemetry/guide/reporters) for Playwright, Vitest, Jest, WebdriverIO and pytest, and [JUnit XML](https://akogut.github.io/flakemetry/guide/junit) for any other runner, along with Allure results and XCUITest summaries. |
| Will it slow down or break my CI? | [Reporters](https://akogut.github.io/flakemetry/guide/reporters): a reporter never fails a test run when delivery fails. [Architecture](https://akogut.github.io/flakemetry/concepts/architecture): ingestion answers `202` and does the work later. |
| Do I have to send my data to an AI provider? | [AI root-cause](https://akogut.github.io/flakemetry/concepts/ai-rca#budget-gated-and-provider-agnostic): analysis is off until a provider is configured, and a local Ollama model keeps failure data on your infrastructure. |
| Is the flaky score a black box? | [Flaky scoring](https://akogut.github.io/flakemetry/concepts/flaky-scoring) and [ADR-0003](https://github.com/AKogut/flakemetry/blob/main/docs/adr/0003-explainable-flaky-scoring.md). |
| What happens to a test's history when I move or rename it? | [Test identity](https://akogut.github.io/flakemetry/concepts/test-identity). |
| What does flakiness cost us? | [Cost of flakiness](https://akogut.github.io/flakemetry/guide/cost). |
| Is it free? | The code is [MIT-licensed](https://github.com/AKogut/flakemetry/blob/main/LICENSE) and self-hosted. There is no paid edition and no hosted service, and [none is planned](https://github.com/AKogut/flakemetry/issues/51). The business model sketched in July 2026 is in [[Monetization and OSS Model]]. |
| Can I extend it? | [Plugins](https://akogut.github.io/flakemetry/guide/plugins), [Webhooks](https://akogut.github.io/flakemetry/guide/webhooks) and the [API reference](https://akogut.github.io/flakemetry/reference/api). |
| How do I follow progress or contribute? | The [Roadmap board](https://github.com/users/AKogut/projects/14), [`good first issue`](https://github.com/AKogut/flakemetry/labels/good%20first%20issue) issues, [Discussions](https://github.com/AKogut/flakemetry/discussions) and [CONTRIBUTING.md](https://github.com/AKogut/flakemetry/blob/main/CONTRIBUTING.md). |

The July 2026 version of this page is in its [history](https://github.com/AKogut/flakemetry/wiki/FAQ/_history).
