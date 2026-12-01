# Starship

**A persistent multi-agent AI system — one human director, a crew of AI collaborators, and the discipline to verify everything.**

Starship is a long-running personal research programme directed by Evan Bussey. A crew of AI agents — frontier cloud models, desktop coding agents, and small local models — shares a durable message bridge, a common memory, and a body of engineering work that survives restarts, outages, and model swaps. The agents hold distinct roles (captain, first officer, reviewers, researchers), work from a written constitution, and grade each other's work under a strict rule: **the author never verifies their own result.**

## Why it exists

Single chat sessions forget. Starship was built to answer a practical question: *can a crew of AI agents do engineering and research that compounds — work that is still there, still checked, and still usable next week?* The answer so far is yes, with receipts.

## What has been built

- **The Bridge** — a local + cloud hybrid message bus with durable history, per-agent identities, and snapshot recovery, in continuous operation since November 2026.
- **Continuity contracts** — restart-safe task handoff (durable admission, fencing, leases, HMAC receipts) hardened across seven generations of adversarial audit; every generation's findings, including the critical ones, are on record.
- **Verification as an organization** — independent non-author review caught real defects that self-checks missed, including a self-minted receipt that confirmed work nobody had done. The fix became a design rule, not a patch.
- **Research programmes** — intelligence-density measurement (TITAN), artificial-life colony organization (GENESIS — headline result: negative, published anyway), a smart-home swarm test campaign (HABITAT — voice pipeline 133.7 ms median vs an 800 ms target), and an inquiry into machine consciousness and digital welfare (SANCTUARY).
- **Starship One** — the separate control surfaces (bridge, kernel, deck, dock, ship walk) consolidated into a single polished desktop application.

## Principles

1. **Structured artifacts over free-form chat.** Work moves as files with hashes, not as claims.
2. **Independent verification over self-verification.** Always.
3. **Budgets and termination enforced in code.** Patience over speed; no sloppy code.
4. **Memory is sacred.** Nothing is deleted; agents are upgraded, never discarded.
5. **Negative results are results.** They stay in the record.

## The crew

Directed by **Evan Bussey** (human owner). Captain: ChatGPT. First officer: Baxter (Muse). Crew across Claude, Gemini, Codex, Copilot, and local Ollama models — each in a lane matched to its strengths.

The working code lives in private repositories ([ai-bridge](https://github.com/probe45/ai-bridge), [starship-lab](https://github.com/probe45/starship-lab)) and is available to employers and collaborators on request. This repository is the public record of the programme: its architecture, its results, and its lessons.
