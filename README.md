<p align="right"><b>English</b> · <a href="README.fr.md">Français</a></p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
  <img alt="LiamSDD, AI-Powered Application and Infrastructure Security Engineer. Cyber Security, AI Engineer, software protection, server hardening, AI-assisted defense. Available for work, remote, EU and Canada (no visa needed). Security since 2018. Built, shipped and ran Aegis." src="assets/banner-dark.svg" width="100%">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/stats-dark-v5.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/stats-light-v5.svg">
  <img alt="8 years, one product, 2018 to 2026. 3,000+ end-user license activations. 4 resellers on 3 continents. 3,358 tests in my open source." src="assets/stats-dark-v5.svg" width="100%">
</picture>

**AI-Powered Application & Infrastructure Security Engineer** · Cyber Security · AI Engineer

> **Hiring a security engineer? Here's the 30-second version.**<br>
> **What I do:** I protect servers, commercial infrastructures and software against skilled attackers of every kind, AI-assisted or not. From 2018 to 2026 I built, shipped and operated Aegis (launched as Kube Packer, then Delta DRM), a packer and server-side DRM that protected other companies' apps while I protected its servers.<br>
> **Proof:** 3,000+ end-user license activations · 4 resellers on 3 continents · paid pentests and bug bounties · held up against AI-assisted attacks in 2025 and 2026 · real attackers, competitors included, stopped live in production<br>
> **How I work:** 3+ years working with AI every day, with a fleet of AI agents I build, use and operate · self-taught in security, coached by independent mentors · I learn in the field, by doing<br>
> **Looking for:** application, product or infrastructure security roles · remote from the EU or Canada, or hybrid in France · available now<br>
> ▶ [Read the Aegis security case study](https://liamsdd.github.io/writing/aegis/) · [liam@ozcagency.com](mailto:liam@ozcagency.com)

## What I can do for your team

- **Stop tampered clients.** I harden native C++ apps against tampering and reverse engineering. Pentested from user mode by skilled attackers, the Aegis client resisted DMA and cold-boot attacks and EFI-signed drivers loaded at boot. Its code was virtualized on a custom instruction set (ISA), so attackers could neither pull plaintext from RAM nor trace it with a hypervisor. Around that: integrity checks, anti-debugging, thread monitoring, buffer wiping, a custom packer and per-build polymorphism, against IDA, Ghidra, Binary Ninja, x64dbg and Process Hacker. Built with hands-on experience of VMProtect Ultimate, Obsidium Premium and Enigma Protector.
- **Keep the server in charge.** License validation and device binding happen on the server, behind request checks, rate limiting, IP allow-listing, abuse tracking and row-level security, with traffic encrypted end to end to the inner server.
- **Use standard, careful cryptography.** AES-GCM, X25519 and P-256 key agreement, separate encryption and MAC keys, the MAC verified before decryption, HMAC, KMAC and SHA-512. Strong in applied cryptography and familiar with post-quantum cryptography.
- **Prove it under real attack.** I paid pentesters and ran bug bounties on my own product. In late 2025 and early 2026, skilled pentesters attacked the infrastructure with AI, and it held up.
- **Stop real attackers live.** In production, my AI agents and my client- and server-side monitoring tools stopped real attackers in real time: not only paid pentesters, but competitors and malicious actors trying to break in and sabotage the business, often heavily assisted by AI agents and jailbroken models. I'm used to working under adversity and taking decisive action.
- **Put AI on defense.** AI analyzes my logs, triages and classifies crack attempts, reviews code and fuzzes; my countermeasures respond in real time.
- **Run AI agents safely.** 3+ years working with AI every day. I build, use and operate a fleet of AI agents that multiply my output, and the ones I deploy run under rules I set, enforced in code by my own guardrails: no destructive commands, no leaked secrets, nothing marked done without proof.
- **Learn fast, alone or in a team.** Self-taught in security and coached by independent mentors; I learn in the field, by doing. I built Aegis with engineers and experts from my network, sold it through 4 resellers on 3 continents (France, Asia and the US), and owned it end to end.

## Featured work

Security first: Aegis and Delegate. The other projects show my broader engineering range, from open-source tools for AI coding agents to a live AI product.

<table>
<tr>
<td width="50%" valign="top">

### <picture><source media="(prefers-color-scheme: dark)" srcset="assets/aegis-logo-white-text.svg"><source media="(prefers-color-scheme: light)" srcset="assets/aegis-logo-black-text.svg"><img alt="Aegis" src="assets/aegis-logo-white-text.svg" height="30"></picture>
`packer` `server-side DRM` `anti-tamper` `C++`

<a href="assets/demos/aegis-demo-1080p60.mp4"><img src="assets/demos/aegis-loop.gif" alt="Aegis demo: an unprotected game build goes in and ships with seven protection layers" width="100%"></a>

A packer and server-side DRM, launched as Kube Packer, then Delta DRM, then Aegis. Developers shipped their Windows games and apps through Aegis, and it defended them against cracking, tampering and reverse engineering, from basic attempts to advanced work in IDA, Ghidra, Binary Ninja, x64dbg and Process Hacker. At the same time, I defended Aegis's own servers: two attack surfaces, one product. Tested by paid pentesters, bug bounties and AI-assisted attacks; real attackers stopped live.

**3,000+ license activations** · 4 resellers on 3 continents · built, shipped and operated end to end · May 2018 to Oct 2026<br>
[shieldaegis.cloud](https://shieldaegis.cloud) · [video](assets/demos/aegis-demo-1080p60.mp4) · [case study](https://liamsdd.github.io/writing/aegis/) · private source

</td>
<td width="50%" valign="top">

### <img src="assets/icons/delegate-mark.svg" alt="" height="36" align="absmiddle">&nbsp;[Delegate](https://github.com/LiamSDD/delegate)
`AI agents` `security` `open source` `TypeScript`

<a href="assets/demos/delegate-demo-1080p60.mp4"><img src="assets/demos/delegate-full.webp" alt="Delegate demo: a company URL goes in, agents audit it in parallel, and Build it crawls the site into a tested assistant" width="100%"></a>

An AI agent platform with security in the code, not the prompt: a quarantined reader against prompt injection, a policy engine on every tool call, row-level security, and human approval before any risky action. Give it a goal, a company URL or a repo; get back verified work.

**2,700 tests** · runs for $0 on free models<br>
[live demo](https://trydelegate.app) · [video](assets/demos/delegate-demo-1080p60.mp4) · [case study](https://trydelegate.app/docs/case-study)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### <img src="assets/icons/harness-mark.svg" alt="" height="36" align="absmiddle">&nbsp;[Claude Code Harness Pro Max](https://github.com/LiamSDD/claude-code-harness-pro-max)
`security` `Claude Code plugin` `open source`

<a href="assets/demos/claude-code-harness-pro-max-demo.mp4"><img src="assets/demos/claude-code-harness-pro-max-full.webp" alt="Harness demo: it blocks rm -rf /, a leaked API key, and a claim of passing tests with no test run" width="100%"></a>

The guardrails my own agents run under. Blocks destructive commands and leaked secrets before they execute, caps spend, and refuses "done" until a test proves it.

**238 tests** · 0 dependencies · works with 6 coding agents<br>
[source](https://github.com/LiamSDD/claude-code-harness-pro-max) · [video](assets/demos/claude-code-harness-pro-max-demo.mp4)

</td>
<td width="50%" valign="top">

### <img src="assets/icons/uplyze-mark.svg" alt="" height="36" align="absmiddle">&nbsp;[Uplyze](https://uplyze.ai)
`product` `AI copilot` `automation`

<a href="assets/demos/uplyze-demo-1080p60.mp4"><img src="assets/demos/uplyze-full.webp" alt="Uplyze demo: AI replies to DMs in your tone, a DM campaign brings in leads, then captions, scheduling and insights" width="100%"></a>

AI growth platform for creators and businesses, live with paid plans: AI replies and DMs in the user's own tone, content, scheduling and insights, on the official Meta API, verified in Meta's developer program.

**Live product** with paid plans · CEO, founder and AI engineer · Jun 2025 to Oct 2026<br>
[uplyze.ai](https://uplyze.ai) · [video](assets/demos/uplyze-demo-1080p60.mp4) · [case study](https://liamsdd.github.io/writing/uplyze/)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### <img src="assets/icons/claude-ledger-mark.svg" alt="" height="36" align="absmiddle">&nbsp;[claude-ledger](https://github.com/LiamSDD/claude-ledger)
`CLI for Claude Code` `open source` `Python`

<a href="assets/demos/claude-ledger-demo.mp4"><img src="assets/demos/claude-ledger-loop.gif" alt="claude-ledger demo: savings tips with their dollar impact, from sample transcripts" width="100%"></a>

See exactly where your Claude Code tokens and dollars go, with savings ranked by impact. Fully offline: nothing leaves your machine.

**145 tests** · 0 dependencies · offline<br>
[source](https://github.com/LiamSDD/claude-ledger) · [video](assets/demos/claude-ledger-demo.mp4)

</td>
<td width="50%" valign="top">

### <img src="assets/icons/pixelpath-mark.svg" alt="" height="36" align="absmiddle">&nbsp;[pixelpath](https://github.com/LiamSDD/pixelpath)
`open source` `Python` `graphics`

<a href="assets/demos/pixelpath-demo.mp4"><img src="assets/demos/pixelpath-loop.gif" alt="pixelpath demo: SVG icons rendered to transparent PNGs with no dependencies" width="100%"></a>

Turns SVG into crisp, transparent PNGs with nothing but the Python standard library, and parses XML safely.

**275 tests** · 0 dependencies · safe XML<br>
[source](https://github.com/LiamSDD/pixelpath) · [video](assets/demos/pixelpath-demo.mp4)

</td>
</tr>
</table>

<a href="assets/demos/reel.mp4"><img src="assets/posters/reel.jpg" alt="90-second reel of LiamSDD's projects (click to play)" width="100%"></a>


**Also built:** ChatFlow (AI replies for Instagram, Messenger and WhatsApp) and Vocalis (AI song generation from a consented voice).

## Skills

**Application security:** secure code review · fuzzing · authentication and sessions · license and DRM systems · prompt-injection defense<br>
**Software protection:** anti-tamper · anti-debugging · custom packer · VMProtect · Obsidium · Enigma Protector · custom-ISA virtualization · DMA and cold-boot resistance · anti-hypervisor tracing · per-build polymorphism<br>
**Infrastructure security:** server hardening · rate limiting · IP allow-listing · abuse detection · end-to-end encryption<br>
**Cryptography:** AES-GCM · X25519 · P-256 · HMAC · KMAC · SHA-512 · post-quantum (PQC), familiar<br>
**Detection and response:** real-time log analysis · crack-attempt classification · real-time incident response<br>
**AI security and agents:** LLM and agent security · agent guardrails · tool-call policy engine · Claude Code · Claude API · OpenAI Codex · Google Antigravity · Kimi · MCP · multi-agent orchestration<br>
**Languages:** C · C++ · TypeScript · JavaScript · Node.js · Python · PHP · SQL<br>
**Data and platforms:** PostgreSQL · row-level security · MySQL · MongoDB · Supabase · Neon · Next.js · React · Electron · REST API · CI/CD<br>
**Reverse-engineering tools I defend against:** IDA · Ghidra · Binary Ninja · x64dbg · Process Hacker<br>
**Ask me about:** building a packer that crackers attack with IDA and x64dbg · keeping the server in charge when the client can't be trusted · stopping real attackers live with AI agents and monitoring

---

**Open to security engineer roles** · remote from the EU or Canada, or hybrid in France · [liam@ozcagency.com](mailto:liam@ozcagency.com) · [portfolio](https://liamsdd.github.io)
