# AI Governance Guardrails (`SKILL.md`)

**Deterministic pre-flight governance gatekeeper for autonomous AI agents, coding assistants (Cursor, Claude Code, Antigravity, Windsurf), and product engineering workflows.**

Official Installer & Documentation: [https://tarekweb.com/skills/ai-governance-guardrails](https://tarekweb.com/skills/ai-governance-guardrails)  
Source Blueprint: [*The Unshakeable Product Manager* by Tarek Mostafa (Amazon)](https://www.amazon.com/dp/B0HLG63841)

---

## Why Use an Executable `SKILL.md` Instead of Long READMEs?

Long `README.md` files and sprawling system prompts degrade quickly inside extended LLM context windows. When an AI coding agent generates database migrations, billing loops, or autonomous tool handlers, soft prose guidelines get ignored.

`SKILL.md` packages production governance rules into a lightweight, on-demand specification that triggers directly when an assistant reviews a PR, PRD, or agent architecture—forcing a deterministic **PASS / BLOCK** audit table before risky changes ship.

Read the full comparison: [How to Govern Coding Agents with SKILL.md](https://tarekweb.com/blog/how-to-govern-coding-agents-with-skill-md)

---

## Quick Installation

### Option 1: Direct Download (Unix / macOS / Git Bash)
```bash
mkdir -p .agent/skills/ai-governance-guardrails
curl -fsSL https://tarekweb.com/skills/ai-governance-guardrails/SKILL.md -o .agent/skills/ai-governance-guardrails/SKILL.md
```

### Option 2: PowerShell (Windows)
```powershell
New-Item -ItemType Directory -Force -Path ".agent\skills\ai-governance-guardrails" | Out-Null
Invoke-WebRequest -Uri "https://tarekweb.com/skills/ai-governance-guardrails/SKILL.md" -OutFile ".agent\skills\ai-governance-guardrails\SKILL.md"
```

### Option 3: Clone This Repository
```bash
git clone https://github.com/tarek141177/ai-governance-guardrails.git
```
Copy `SKILL.md` into your workspace's skills directory (`.agent/skills/`, `.cursor/rules/`, or `.claude/skills/`).

---

## The 4 Non-Negotiable Production Guardrails

| Gate | Rule | Required Control | Reference Blueprint |
| :--- | :--- | :--- | :--- |
| **1. Negative Boundaries** | Never grant agents direct write/delete access to production DBs or financial ledgers | Parameterized, schema-validated APIs with deny-lists, idempotency keys & row caps | *Sheet 28 (The Second-Order Blast Radius Checklist)* |
| **2. Spend & Retry Breakers** | Never deploy unbounded token, inference, or webhook retry loops | 75% warning / 100% hard cut-off spend caps + exponential backoff (`max 3 retries`) | [4-Quadrant Blast Radius Auditor](https://tarekweb.com/tools/ai-blast-radius-and-guardrail-auditor) |
| **3. The Evidence Ladder** | Never approve migrations or claims based solely on fluent AI prose | Require reproducible logs, deterministic test outputs, or dry-run diffs | *Sheet 26 (The AI Confidence Trap)* & *Sheets 17 & 19* |
| **4. Shutdown Custody** | Never ship autonomous workflows under diffuse "team ownership" | One named human custodian with documented 1-click kill-switch revocation | *Sheets 38 & 40 (The Accountability Shield & Contract)* |

---

## Related Tools & Governance Resources

- **Interactive Risk Scorer:** [4-Quadrant AI Blast Radius & Guardrail Auditor](https://tarekweb.com/tools/ai-blast-radius-and-guardrail-auditor)
- **Full PM Governance Hub:** [AI Agent Governance for Product Managers](https://tarekweb.com/ai-agent-governance-for-product-managers)
- **Complete Book & Templates:** [*The Unshakeable Product Manager* on Amazon (`B0HLG63841`)](https://www.amazon.com/dp/B0HLG63841)
- **AI Search Governance:** [*The Unshakeable GEO Expert* on Amazon (`B0HM55692X`)](https://www.amazon.com/dp/B0HM55692X)
- **Author & Directory:** [Tarek Web Global](https://tarekweb.com/global)

---

## License

MIT License — Created by **Tarek Mostafa**. See [LICENSE](./LICENSE) for details.
