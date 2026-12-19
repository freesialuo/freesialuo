<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" width="100%" alt="Freesialuo: software that keeps working when things go wrong">
</picture>

**English** · [简体中文](README.zh-CN.md)

Hi, I'm Freesialuo, a third-year university student in North America.

I build software that has to keep working when things go wrong: self-hosted services and command-line tools in Rust and Go, and flight-assist mods for games in C#. I also contribute to open-source projects.

Open to paid work. Authorized to work locally. Reach me at [freesiaxstar@gmail.com](mailto:freesiaxstar@gmail.com).

<!-- numbers:start -->
**2,095** contributions in the last 12 months · **922** commits · **212** pull requests · updated 2026-12-14
<!-- numbers:end -->

## What I've built

<table>
<tr>
<td width="30%" valign="top">

**[CalRelay](https://github.com/freesialuo/CalRelay)**

`Rust` `SQLite` `TypeScript` `Docker`

</td>
<td valign="top">

A self-hosted calendar hub. It takes in ICS feeds and events pushed over an API, publishes merged calendar subscriptions, and sends reminders from a durable queue.

400+ commits through 100+ merged pull requests, all behind a required CI gate. More than 400 Rust tests, bounded proofs with Kani, and system tests that kill the real server in the middle of a delivery.

</td>
</tr>
<tr>
<td width="30%" valign="top">

**[contrib-scout](https://github.com/freesialuo/contrib-scout)**

`Rust` `SQLite` `npm` `GitHub Actions`

</td>
<td valign="top">

A command-line notebook that AI coding agents share while they look for open-source issues to work on. Agents on one machine read GitHub through one local cache and leave marks on repositories and issues (skip, shortlist, or a claim that expires), so they do not repeat each other's work.

Five releases on npm with prebuilt binaries, built through 28 merged pull requests. Seven required checks guard `main`, including native tests on five operating system and CPU targets.

</td>
</tr>
<tr>
<td width="30%" valign="top">

**[dwave](https://github.com/freesialuo/dwave)**

`Rust` `SQLite` `npm` `GitHub Actions`

</td>
<td valign="top">

An unofficial, read-only command-line tool and Rust library for Drips Wave, a platform where open-source programs reward work on issues. It finds issues worth applying to, caches them in SQLite, and keeps a watchlist with history.

More than 380 Rust tests, run offline against recorded API responses. The API is undocumented, so every sync works within a request budget and a rate limit. Published on npm with binaries for five targets.

</td>
</tr>
<tr>
<td width="30%" valign="top">

**[Kairos](https://github.com/freesialuo/kairos)**

`Rust` `WebAssembly` `Cloudflare Workers` `Leptos`

</td>
<td valign="top">

A single-user calendar and reminder app on Cloudflare Workers that wakes itself before an event and sleeps when idle. The Worker, the Durable Object and the browser app are all Rust.

Passkey sign-in with WebAuthn verification written in-house. Tested natively, under WebAssembly, and end to end in real Chrome with a virtual passkey.

</td>
</tr>
<tr>
<td width="30%" valign="top">

**[Mayday Landing Assist](https://github.com/freesialuo/mayday-landing-assist)**

`C#` `Python` `JAX` `MelonLoader`

</td>
<td valign="top">

An approach and landing assistant mod for the game Mayday Airways. It shows hand-flying cues, or flies the final approach through flare, touchdown and rollout, and gives control back on any stick input.

The controller is a readable guidance law plus a bounded learned correction. It is trained in a JAX twin of the flight physics that is checked against in-game recordings.

</td>
</tr>
<tr>
<td width="30%" valign="top">

**[DCPortal](https://github.com/freesialuo/dcPortal)**

`Go` `SQLite` `OAuth2` `Docker`

</td>
<td valign="top">

A gated install portal for private Discord bots. It replaces a public OAuth2 install link with token-protected entry, install records, and a per-server blacklist.

Secrets are write-only in the admin console. 80+ Go tests cover the OAuth2 flow, the store and the pages. Ships as a public container image.

</td>
</tr>
</table>

Smaller projects:

- **[88code Reset](https://github.com/Vulpecula-Studio/88code_reset)** (Go): a command-line tool and Docker service that reset monthly subscription quotas on 88code on a schedule. 88code has since shut down, so the repository stays as a sample. It is my most starred project, with 18 stars and 10 releases.
- **[longstitch-go](https://github.com/freesialuo/longstitch-go)** (Go, Fyne): a desktop app that stitches several images into one long picture. It is tested on Linux, macOS and Windows in CI.
- **[git-signing-skills](https://github.com/freesialuo/git-signing-skills)** (Shell): skills that let an AI coding agent prepare a series of commits and [rehearse the signing](https://github.com/freesialuo/git-signing-skills/blob/main/git-signing/scripts/rehearse.sh) with a throwaway key, so that I sign the real ones myself with a hardware key.

## Where I've contributed

Merged pull requests in projects I don't own:

- **[grafana/mcp-grafana](https://github.com/grafana/mcp-grafana)** (Go, 3.8k stars): [a test that fails when the Go and npm versions of a shared contract drift apart](https://github.com/grafana/mcp-grafana/pull/1890).
- **[MaaEnd](https://github.com/MaaEnd/MaaEnd)** (4.7k stars), an automation assistant for the game Arknights: Endfield: [a feature](https://github.com/MaaEnd/MaaEnd/pull/7558), [a bug fix](https://github.com/MaaEnd/MaaEnd/pull/7881) and [a refactor](https://github.com/MaaEnd/MaaEnd/pull/7939) in its resource collection and purchasing tasks. The first two were revised after maintainers asked for changes.
- **[mxsm/rocketmq-rust](https://github.com/mxsm/rocketmq-rust)** (Rust, 1.5k stars): [a small async refactor](https://github.com/mxsm/rocketmq-rust/pull/12981).
- **Stellar and Soroban projects**, through the Stellar Wave program: four performance changes in Bimex ([#489](https://github.com/David1984TK/Bimex/pull/489), [#490](https://github.com/David1984TK/Bimex/pull/490), [#491](https://github.com/David1984TK/Bimex/pull/491), [#495](https://github.com/David1984TK/Bimex/pull/495)), [a contract validation fix in Quoin](https://github.com/SkyyNineCrew/Quoin/pull/345) and [a boundary test in soroban-upgrade-manager](https://github.com/ogenyialice120/soroban-upgrade-manager/pull/312).

## What I can do

- **Design for failure.** CalRelay's system tests [kill and restart the server](https://github.com/freesialuo/CalRelay/pull/203), [stall an upstream feed](https://github.com/freesialuo/CalRelay/pull/207) and [lock the database](https://github.com/freesialuo/CalRelay/pull/217). They check that delivered reminders are not sent twice and that [interrupted ones still arrive](https://github.com/freesialuo/CalRelay/pull/211).
- **Prove what tests cannot.** I use [bounded model checking with Kani](https://github.com/freesialuo/CalRelay/blob/main/docs/formal-verification.md) for recurrence budgets and time windows, and I mutate the code to confirm each proof can fail.
- **Model a system before controlling it.** Landing Assist keeps control authority outside the learned model, so a missing or misbehaving network falls back to a guidance law that can fly the approach alone. The [design notes](https://github.com/freesialuo/mayday-landing-assist#design-notes) explain how.
- **Build security in.** [Passkeys with no third-party auth service](https://github.com/freesialuo/kairos/blob/main/docs/2026-11-18-rust-architecture.md) in Kairos, [encrypted credentials with key rotation](https://github.com/freesialuo/CalRelay/blob/main/docs/credential-security.md) and [guarded outbound requests](https://github.com/freesialuo/CalRelay/blob/main/docs/remote-fetch.md) in CalRelay, write-only secrets in DCPortal.
- **Ship.** Container images, release binaries for several platforms, and npm packages. contrib-scout's [release pipeline](https://github.com/freesialuo/contrib-scout/blob/main/.github/workflows/release.yml) smoke-tests the exact archives it is about to publish, and dwave publishes through [npm trusted publishing](https://github.com/freesialuo/dwave/blob/main/.github/workflows/release.yml), with no long-lived token.
- **Build for agents as well as people.** contrib-scout and dwave print JSON and each ship a skill file ([contrib-scout](https://github.com/freesialuo/contrib-scout/blob/main/skills/contrib-scout/SKILL.md), [dwave](https://github.com/freesialuo/dwave/blob/main/skills/dwave/SKILL.md)) that tells a coding agent how to use them.
- **Work in other people's codebases.** I read a project's rules first, link changes to the issue they address, and revise when maintainers ask. The pull requests under [Where I've contributed](#where-ive-contributed) show the result.
- **Run a process, not only write code.** Every change I make to CalRelay goes from an issue to a branch, a pull request, a required CI gate and my explicit sign-off. I hold AI coding agents to the [same rules](https://github.com/freesialuo/CalRelay/blob/main/AGENTS.md).

## What I'm doing next

- Finishing the first-release acceptance work for CalRelay.
- Calibrating the Landing Assist flight twin with recorded in-game data.
- Getting my open pull requests through review, in MaaEnd and several Stellar projects.
- Looking for paid work: an internship, part-time or contract. Backend services, infrastructure and developer tooling are where I am strongest.

## Toolbox

- **Languages:** Rust, Go, C#, TypeScript, Python
- **Platforms and data:** Cloudflare Workers and Durable Objects, Docker, SQLite, GitHub Actions, WebAssembly, npm
- **Practices:** test-first development, system and failure testing, bounded model checking, multi-platform release pipelines, hardware-key commit signing
