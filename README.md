# Lv Ying · Systems Engineering for AI Infrastructure

**Inference systems & performance · Linux memory & RAS · Reproducible benchmarking**

I'm a systems engineer with a background in Linux, glibc, memory management, and RAS (Reliability, Availability, and Serviceability). I'm now focused on **AI infrastructure, especially inference systems and performance optimization**.

I bring experience tracing failures across application, runtime, kernel, and hardware boundaries. My recent open-source work centers on Dragonfly benchmarking and HTTP proxy behavior.

[Technical blog](https://www.justhack.fun/) · [Email](mailto:lvying.system.thoughts@gmail.com) · [中文简介](#中文简介)

## What I bring

- **Cross-layer diagnosis.** Connect workload symptoms to protocol behavior, system calls, and memory/error-handling paths.
- **Repeatable performance experiments.** Build reusable datasets and access plans so changes in load can be compared under controlled conditions.
- **Reliability engineering.** Fix failure reporting and recovery behavior, and turn regressions into executable checks.

## Selected open-source contributions

### Dragonfly · benchmarking & distributed data delivery

- **Repeatable fixed-pool benchmarks — [PR #185](https://github.com/dragonflyoss/perf-tests/pull/185), open as of December 7, 2026.** Implemented deterministic datasets and worker shards, optional Seed preparation, and k6 worker execution. The workflow separates data preparation from load settings to support controlled capacity comparisons. [Integration/E2E tests](https://github.com/system-thoughts/perf-tests-fixed-pool-tests).
- **HTTP proxy diagnosis — [issue #2140](https://github.com/dragonflyoss/client/issues/2140).** Reported how a cached `Connection: close` response header propagates one request's connection policy to later requests, preventing connection reuse. Also reported [loss of repeated header values (#2156)](https://github.com/dragonflyoss/client/issues/2156). Both are open bug reports as of December 7, 2026.
- **Upstream engineering improvements — merged.** Added [Go unit-test CI with the race detector (#177)](https://github.com/dragonflyoss/perf-tests/pull/177) and fixed [discarded table append/render errors (#176)](https://github.com/dragonflyoss/perf-tests/pull/176).

### OS foundations · memory reliability & runtime behavior

**Three authored fixes in rasdaemon upstream:**

| Problem | Contribution |
| --- | --- |
| High CPU usage with some CPUs offline | [Fixed signedness handling in the event-reading path](https://github.com/mchehab/rasdaemon/commit/b22be68453b2497e86cbd273b9cd56fadc5859e3) |
| Failed page offlining reported as successful | [Propagated write failures from the kernel interface](https://github.com/mchehab/rasdaemon/commit/e4d27840e173491ab29c2d97017da9344e2c2526) |
| A failed isolation attempt prevented a later retry | [Allowed page offlining to be retried](https://github.com/mchehab/rasdaemon/commit/c329012ce4b44af08217f2a8f2b3b9b1b4b1c0d3) |

Additional work includes [glibc dynamic-loader huge-page patches in openEuler packaging](https://eur.openeuler.openatom.cn/cgit/fundawang/test_rebuild/glibc.git/tree/0001-ld.so-support-ld.so-mmap-hugetlb-hugepage-according-.patch?h=openeuler22.03_LTS_SP3) and a [Linux ACPI/APEI RFC on synchronous memory-error handling](https://lists.openwall.net/linux-kernel/2022/12/09/385). These links identify distribution patch work and an RFC submission, respectively.

## Technical writing

I share systems knowledge through original articles and clearly attributed translations:

- [APEI hardware-error reporting](https://www.justhack.fun/posts/f776b7e3/) — original article on firmware/OS error reporting.
- [ELF internals](https://www.justhack.fun/posts/7de7c201/) — original article on executable and linking foundations.
- [Memory reordering caught in the act](https://www.justhack.fun/posts/8d2fe256/) — Chinese translation.
- [Companion code and experiments](https://github.com/system-thoughts/blog-code-collections) — memory failure, concurrency, and VM examples.

## Current direction

I'm applying my OS background to inference infrastructure: understanding bottlenecks across memory, data movement, networking, and runtime behavior, and evaluating changes through reproducible experiments.

**Relevant opportunities:** AI infrastructure / inference systems / systems performance engineering.  
**Contact:** [lvying.system.thoughts@gmail.com](mailto:lvying.system.thoughts@gmail.com)

## 中文简介

我是一名系统工程师，积累主要在 Linux、glibc、内存管理与 RAS，目前聚焦 **AI infra，尤其是推理系统与性能优化**。我的优势是跨层定位问题、设计可重复的性能实验，以及处理内存与系统可靠性问题。

近期参与 Dragonfly 压测工具建设与 HTTP 代理问题定位；早期有已进入 rasdaemon 上游的 CPU 高占用和内存页隔离修复。上方分别标注了已合入贡献、待评审 PR、问题报告及 RFC，并提供原始链接。

欢迎交流 AI 基础设施、推理系统和系统性能相关机会：[邮件联系](mailto:lvying.system.thoughts@gmail.com)。
