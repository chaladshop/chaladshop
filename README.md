# Chaladshop AI Tools

[![Official MCP Registry](https://img.shields.io/badge/MCP_Registry-store.chaladshop.www%2Fai--tools-0f172a)](https://registry.modelcontextprotocol.io/v0/servers?search=chaladshop)
[![MIT Open Source](https://img.shields.io/badge/Tools-11_MIT_Repos-16a34a)](https://github.com/chaladshop?tab=repositories)
[![Storefront](https://img.shields.io/badge/Storefront-chaladshop.store-2563eb)](https://www.chaladshop.store)


## 30-Second Live Suite Demo

[![Chaladshop AI Tools 30s Demo](https://www.chaladshop.store/demos/media/demo-storefront-hero.gif)](https://www.chaladshop.store/demos/media/demo-storefront-hero.mp4)

- **20 Official Anthropic MCP Registry Servers:** https://www.chaladshop.store
- **Watch HD Demo (1280x720):** https://www.chaladshop.store/demos/media/demo-storefront-hero.mp4
- **24/7 US AI Sales & Technical Concierge (Opt-In SMS/Call):** `+1 (915) 335-7114` (Text `DEMO` or `LAUNCH20`)

**11 local-first, zero-dependency MIT CLI tools, Agent Skills (`SKILL.md`), and MCP servers** built for Claude Code, Cursor, Gemini CLI, OpenClaw, and Hermes Agent. Zero SaaS bloat.

<!-- LIVE-MCP-START -->
## Try Live MCP (Zero Install)

Test the hosted Chaladshop MCP server directly in Claude Code, Cursor, or any Streamable HTTP MCP client — **no local install required** (listed in the [Official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=chaladshop) as `store.chaladshop.www/ai-tools`):

```bash
claude mcp add --transport http chaladshop https://www.chaladshop.store/mcp
```

Or add to your Cursor / MCP client config (`https://www.chaladshop.store/mcp`, Streamable HTTP):

```json
{
  "mcpServers": {
    "chaladshop": {
      "type": "http",
      "url": "https://www.chaladshop.store/mcp"
    }
  }
}
```

Hosted tools: `estimate_context_tokens`, `audit_skill_markdown`, `calculate_storefront_fees`, `list_chaladshop_mit_tools`.
<!-- LIVE-MCP-END -->

---

## Live 30-Second Narrated HD Demos

Click any preview to watch the full **1280×720 narrated HD demo (with audio)**.

| [**zero-fee-storefront-kit**](https://github.com/chaladshop/zero-fee-storefront-kit) | [**agent-vault-kit**](https://github.com/chaladshop/agent-vault-kit) |
|---|---|
| [![zero-fee-storefront-kit 30s demo](https://www.chaladshop.store/demos/media/demo-zero-fee-storefront-kit.gif)](https://www.chaladshop.store/demos/media/demo-zero-fee-storefront-kit.mp4)<br>Self-hosted `$0/mo` Cloudflare Workers + D1 + Stripe storefront (`0%` platform fee) · [Watch HD MP4 ↗](https://www.chaladshop.store/demos/media/demo-zero-fee-storefront-kit.mp4) | [![agent-vault-kit 29s demo](https://www.chaladshop.store/demos/media/demo-agent-vault-kit.gif)](https://www.chaladshop.store/demos/media/demo-agent-vault-kit.mp4)<br>Offline RFC 6238 2FA TOTP, PBKDF2-SHA256 & multi-format cookie parser · [Watch HD MP4 ↗](https://www.chaladshop.store/demos/media/demo-agent-vault-kit.mp4) |

| [**mcp-doctor**](https://github.com/chaladshop/mcp-doctor) | [**context-diet**](https://github.com/chaladshop/context-diet) |
|---|---|
| [![mcp-doctor 29s demo](https://www.chaladshop.store/demos/media/demo-mcp-doctor.gif)](https://www.chaladshop.store/demos/media/demo-mcp-doctor.mp4)<br>Local stdio MCP latency benchmarker & 0–100 repo readiness auditor · [Watch HD MP4 ↗](https://www.chaladshop.store/demos/media/demo-mcp-doctor.mp4) | [![context-diet 29s demo](https://www.chaladshop.store/demos/media/demo-context-diet.gif)](https://www.chaladshop.store/demos/media/demo-context-diet.mp4)<br>Repo token-budget analyzer & `.claudeignore` / `.cursorignore` optimizer · [Watch HD MP4 ↗](https://www.chaladshop.store/demos/media/demo-context-diet.mp4) |

---

## All 11 MIT Open-Source Repositories

| # | Repository | What it solves | One-line Skill Install |
|---|---|---|---|
| 1 | [**zero-fee-storefront-kit**](https://github.com/chaladshop/zero-fee-storefront-kit) | Self-hosted `$0/mo` digital goods storefront (Cloudflare Workers + D1 + Stripe + Resend, 0% platform fee) + 4-tool stdio MCP | `npx skills add chaladshop/zero-fee-storefront-kit --skill zero-fee-storefront-kit` |
| 2 | [**agent-vault-kit**](https://github.com/chaladshop/agent-vault-kit) | Offline RFC 6238 TOTP 2FA, PBKDF2-SHA256, human persona generator & multi-format browser cookie parser + stdio MCP | `npx skills add chaladshop/agent-vault-kit --skill agent-vault-kit` |
| 3 | [**mcp-doctor**](https://github.com/chaladshop/mcp-doctor) | Local stdio MCP JSON-RPC latency benchmarker & Glama/Claude/Cursor readiness auditor (0–100 score) | `npx skills add chaladshop/mcp-doctor --skill mcp-doctor` |
| 4 | [**context-diet**](https://github.com/chaladshop/context-diet) | Cut Claude Code & Cursor token waste up to 60% with deterministic `.claudeignore` / `.cursorignore` optimization | `npx skills add chaladshop/context-diet --skill context-diet` |
| 5 | [**skill-lint**](https://github.com/chaladshop/skill-lint) | Validate `SKILL.md` frontmatter, prompt-injection safety & 5 multi-agent plugin manifests | `npx skills add chaladshop/skill-lint --skill skill-lint` |
| 6 | [**llm-budget-guard**](https://github.com/chaladshop/llm-budget-guard) | Fail-closed daily USD LLM spend caps, token estimator & free/local endpoint tester | `npx skills add chaladshop/llm-budget-guard --skill llm-budget-guard` |
| 7 | [**prompt-diff**](https://github.com/chaladshop/prompt-diff) | Deterministic prompt regression tester & monthly USD token-cost diff CI quality gate | `npx skills add chaladshop/prompt-diff --skill prompt-diff` |
| 8 | [**webhook-replay**](https://github.com/chaladshop/webhook-replay) | Local Stripe, GitHub & HMAC-SHA256 webhook signature signer, verifier & replayer | `npx skills add chaladshop/webhook-replay --skill webhook-replay` |
| 9 | [**llms-txt-gen**](https://github.com/chaladshop/llms-txt-gen) | Spec-compliant `llms.txt` & AEO generator, validator & live 0–100 scorer | `npx skills add chaladshop/llms-txt-gen --skill llms-txt-gen` |
| 10 | [**hookbench**](https://github.com/chaladshop/hookbench) | Local FFmpeg 0–3s short-video hook density, cut-pacing benchmarker & remix planner | `npx skills add chaladshop/hookbench --skill hookbench` |
| 11 | [**reelpack**](https://github.com/chaladshop/reelpack) | Deterministic FFmpeg short-video packager (`-16 LUFS`, 0.5s cover, 16-frame visual QA strip) | `npx skills add chaladshop/reelpack --skill reelpack` |

**Public Benchmark Directory:** [**awesome-tested-mcp-skills**](https://github.com/chaladshop/awesome-tested-mcp-skills) — 34 public MCP servers & Agent Skills audited with reproducible `mcp-doctor` & `skill-lint` scores.

---

## Storefront, Pro Packs & Contact

- **Live Storefront & SHA-256 Manifest:** [www.chaladshop.store](https://www.chaladshop.store)
- **Hosted MCP Endpoint (Official Registry `store.chaladshop.www/ai-tools`):** `https://www.chaladshop.store/mcp`
- **All-Access Pro Suite Bundle ($39 one-time — use `LAUNCH20` for 20% off → $31.20):** [Unlock All-Access Suite](https://buy.stripe.com/4gM7sK0QJ4XKbiG2q4cjS02)
- **Free AI Agent Cheat Sheet:** [Get Free Kit](https://www.chaladshop.store/#free-kit)
- **Bluesky:** [@clairekim23.bsky.social](https://bsky.app/profile/clairekim23.bsky.social) · **Support:** `support@chaladshop.store`

If any of these tools save you time or fees, a star helps other developers find them.
