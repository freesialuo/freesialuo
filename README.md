<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" width="100%" alt="Freesialuo">
</picture>

**English** · [简体中文](README.zh-CN.md)

I'm Freesialuo, a third-year university student in North America. I build software that has to keep working when things go wrong: self-hosted services and command-line tools in Rust and Go, and flight-assist game mods in C#.

**Open to paid work** (internship, part-time or contract) · Authorized to work locally · [freesiaxstar@gmail.com](mailto:freesiaxstar@gmail.com)

<!-- numbers:start -->
**2,195** contributions in the last 12 months · **964** commits · **254** pull requests · updated 2026-12-21
<!-- numbers:end -->

#### Projects

- **[CalRelay](https://github.com/freesialuo/CalRelay)** (Rust): a self-hosted calendar hub that delivers reminders from a durable queue. 400+ Rust tests, Kani proofs, and system tests that kill the server in the middle of a delivery.
- **[contrib-scout](https://github.com/freesialuo/contrib-scout)** (Rust): a notebook that AI coding agents share while they look for open-source issues. On npm, with seven required checks, including native tests on five targets.
- **[dwave](https://github.com/freesialuo/dwave)** (Rust): a read-only tool for finding and tracking issues in Drips Wave programs. 380+ tests that run offline, and syncs that stay within a request budget.
- **[Kairos](https://github.com/freesialuo/kairos)** (Rust, WebAssembly): a calendar app on Cloudflare Workers, with passkey verification written in-house.
- **[Mayday Landing Assist](https://github.com/freesialuo/mayday-landing-assist)** (C#, Python): a landing assistant mod for Mayday Airways. A readable guidance law plus a bounded learned correction, trained in a JAX twin of the flight physics.
- **[DCPortal](https://github.com/freesialuo/dcPortal)** (Go): a gated install portal for private Discord bots.

#### Merged upstream

- **[mcp-grafana](https://github.com/grafana/mcp-grafana)** (Grafana, Go): [#1890](https://github.com/grafana/mcp-grafana/pull/1890)
- **[MaaEnd](https://github.com/MaaEnd/MaaEnd)** (game automation): [#7558](https://github.com/MaaEnd/MaaEnd/pull/7558), [#7881](https://github.com/MaaEnd/MaaEnd/pull/7881), [#7939](https://github.com/MaaEnd/MaaEnd/pull/7939)
- **[rocketmq-rust](https://github.com/mxsm/rocketmq-rust)** (Rust): [#12981](https://github.com/mxsm/rocketmq-rust/pull/12981)
- **Stellar Wave projects:** Bimex [#489](https://github.com/David1984TK/Bimex/pull/489), [#490](https://github.com/David1984TK/Bimex/pull/490), [#491](https://github.com/David1984TK/Bimex/pull/491), [#495](https://github.com/David1984TK/Bimex/pull/495) · Quoin [#345](https://github.com/SkyyNineCrew/Quoin/pull/345) · soroban-upgrade-manager [#312](https://github.com/ogenyialice120/soroban-upgrade-manager/pull/312)

<details>
<summary><b>How I work, with evidence</b></summary>

- **Design for failure.** CalRelay's system tests [kill the server](https://github.com/freesialuo/CalRelay/pull/203), [stall a feed](https://github.com/freesialuo/CalRelay/pull/207) and [lock the database](https://github.com/freesialuo/CalRelay/pull/217), then check that delivered reminders are not resent and [interrupted ones still arrive](https://github.com/freesialuo/CalRelay/pull/211).
- **Prove what tests cannot.** [Bounded model checking with Kani](https://github.com/freesialuo/CalRelay/blob/main/docs/formal-verification.md), with code mutations to confirm each proof can fail.
- **Model a system before controlling it.** Landing Assist keeps control authority outside the learned model ([design notes](https://github.com/freesialuo/mayday-landing-assist#design-notes)).
- **Build security in.** [Passkeys with no third-party auth service](https://github.com/freesialuo/kairos/blob/main/docs/2026-11-18-rust-architecture.md), [encrypted credentials with key rotation](https://github.com/freesialuo/CalRelay/blob/main/docs/credential-security.md), [guarded outbound requests](https://github.com/freesialuo/CalRelay/blob/main/docs/remote-fetch.md).
- **Ship.** npm releases are [smoke-tested as the exact archives to be published](https://github.com/freesialuo/contrib-scout/blob/main/.github/workflows/release.yml) and go out through [npm trusted publishing](https://github.com/freesialuo/dwave/blob/main/.github/workflows/release.yml).
- **Run a process.** In CalRelay: issue, branch, pull request, required CI gate, my sign-off. AI coding agents follow the [same rules](https://github.com/freesialuo/CalRelay/blob/main/AGENTS.md).

</details>

**Next:** first-release acceptance for CalRelay · calibrating the Landing Assist flight twin · getting open pull requests in MaaEnd and Stellar projects through review.
