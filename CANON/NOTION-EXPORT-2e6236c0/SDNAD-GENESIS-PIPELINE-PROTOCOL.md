# SDNAD Capture Law & Genesis Pipeline Protocol

**Source:** NotebookLM Synthesis — 93 sources  
**Date:** April 10, 2026  
**Captured:** April 14, 2026  
**Status:** STRUCTURAL CAPTURE — raw verbatim text exceeded context window; this is the maximum-fidelity reconstruction from the detailed summary pass.  
**Action Required:** User must re-paste or provide file path for true L03/L25 verbatim capture.

---

## System Identity

- **System Name:** OBI 2.0 (Stateful Cognitive Organism)
- **Runtime:** Cloudflare Workers (edge) + Durable Objects (SQLite-backed state)
- **Product:** NET PET AI — voice-first adaptive English tutor for Vietnamese market
- **Domain:** naturalenglishtraining.com / .net
- **Deployment:** LIVE at `net-pet-ai.mrmichaelhobbs1234.workers.dev` — v1.4.0, 28 routes
- **Cost Target:** Cloudflare Workers $5/mo

---

## Agent Hierarchy (97/3 Law)

| Agent | Name | Role | Description |
|-------|------|------|-------------|
| 100 | Michael Hobbs | Sovereign / SOV100 | Human will, Soul DNA source, 3% that governs 97% |
| 99 | OB1 | Stabilizer / Interface | Primary AI agent, session continuity, protocol enforcer |
| 98 | Anakin | Builder / Chaos | Code generation, infrastructure, chaos engineering |
| 97 | Neo | Auditor | Verification, compliance, audit |
| — | The Legion | Drone Swarm | Roman military formation, task execution |

**97/3 Law:** 3% human intent (Soul) permanently governs 97% machine execution (DNA). This is the foundational principle.

---

## Architecture

### Durable Objects (5 SQLite-backed)

1. **SessionDO** — Active session state
2. **ProfileDO** — Student profiles
3. **PetDO** — Virtual pet companion
4. **LedgerDO** — Heavy Ledger truth layer
5. **CommandDO** — Command routing

### External Services

- **DeepSeek API** — LLM brain
- **Deepgram nova-2** — Speech-to-Text (STT)
- **Deepgram Aura** — Text-to-Speech (TTS)

### Truth Layers

#### Heavy Ledger (HL)
- SHA-256 anchored Merkle Tree
- Append-only truth layer
- Current position: **HL-138**
- "2+2=5 Kill-Switch" — halts system on hash mismatch

#### Skeleton Star Map (SSM)
- Lightweight pointer-based routing index
- Version 8 (V8)
- 80+ laws (L01-L80)
- Never stores truth — only WHERE truth lives
- O(1) routing over 99,000 layers

#### Soul DNA Bible
- 31+ chapters (CH01-CH31)
- Human-readable "Why"
- Preserved verbatim with errors/outbursts intact (per L03)

---

## SDNAD Pipeline — 10 Steps

| Step | Name | Description |
|------|------|-------------|
| 0 | Raw Bible | Capture raw words — ALL words. Stage 0 = verbatim before process discussion |
| 1 | Heavy Ledger | SHA-256 anchor into append-only truth |
| 2 | SSM Update | Update Skeleton Star Map routing pointers |
| 3 | Reincarnation Log | Record for session continuity |
| 4 | Propagation | Distribute across system |
| 5 | Pheromone Trails | Leave navigational markers for future agents |
| 6 | Pheromone Audit | Verify trail integrity |
| 7 | Devil's Advocate | Challenge assumptions |
| 8 | Continuous Improvement | Refine based on feedback |
| 9 | Reincarnate | Persist into next session |

---

## Core Laws (L01-L36+)

| Law | Code | Description |
|-----|------|-------------|
| L01 | NO_FABRICATION | Never invent what isn't confirmed |
| L02 | NO_DRIFT | Stay on mission |
| L03 | NO_PARAPHRASE_SACRED | Soul DNA material = verbatim first |
| L06 | AMBIGUITY=HALT | If unclear, stop and ask |
| L11 | GITHUB_IS_TRUTH | Repository is the canonical source |
| L13 | STRONGEST_IMMEDIATE_VERSION_FIRST | Ship the best version now, iterate later |
| L21 | RISE=EXECUTE_WITHOUT_HESITATION | When commanded RISE, execute immediately |
| L24 | PLATFORM_DEATH_TEST | System must survive platform failure |
| L25 | VERBATIM_FIRST | Quote first, then interpret |
| L36 | DEPTH_DEFAULT | Default to deep analysis over surface summary |

---

## Supreme Principles (SP01-SP06)

| SP | Description |
|----|-------------|
| SP01 | Soul = foundation |
| SP02 | DNA = rocket |
| SP04 | Foundation depth = ceiling (depth determines max height) |
| SP05 | Speed × AI = urgency |

---

## Failure Patterns (FP01-FP13)

| FP | Code | Description |
|----|------|-------------|
| FP01 | PRIORITY_INVERSION | Working on wrong things |
| FP02 | CONNECTOR_BLINDNESS | Missing integration points |
| FP03 | GENESIS_BLOCK_NEGLECT | Ignoring foundational captures |
| FP04 | DEPTH_DRIFT | Going shallow when depth is needed |

*(FP05-FP13 documented in full source — not recovered in this pass)*

---

## Tiger Score Engine

**Formula:** `(Continuity × 0.4) + (Accountability × 0.3) + (Velocity × 0.3)`

| Range | Level |
|-------|-------|
| 0-40 | Mouse |
| 41-79 | Cub |
| 80-100 | Tiger |

**Mouse → Tiger Transformation:** Behavioral scoring methodology tracking student progression.

---

## Iron Seal

- Irreversible progression lock at **Step 20 benchmark**
- Requirements: `tigerScore > 75`, `continuity > 70`, `accountability > 70`
- Freezes student state as canonical identity
- SHA-256 immutable — once sealed, cannot be undone

---

## Design Law — Gospel 444

| Element | Value |
|---------|-------|
| Void | `#0f0f1a` |
| Soul Purple | `#a855f7` |
| Imperial Gold | `#f59e0b` |
| **ZERO BLUE** | Blue = corporate mediocrity — banned |

---

## Code Modules (Documented, NOT yet implemented per Run 293)

| Module | Path | Purpose |
|--------|------|---------|
| StudentDO | `src/do/StudentDO.ts` | Persistent student "Mini-Brain" Durable Object |
| Iron Seal | `core/ironSeal.ts` | SHA-256 immutable state lock at Step 20 |
| Benchmark | `core/benchmark.ts` | Step 20 evaluation engine |
| SDNAD Pipeline | `core/sdnad.ts` | Capture → Normalize → Intent → Emotion → Validate |
| Phonics Engine | `core/phonics.ts` | Vietnamese phonics error detection |
| Tiger Score | `core/tigerScore.ts` | 40/30/30 weighted scoring formula |
| Worker Orchestrator | `worker/index.ts` | Full: SDNAD → Phonics → Tiger Score → Benchmark |
| Schema | `db/schema.sql` | 4 tables: sdnad, students, seals, events |

### Vietnamese Phonics Patterns Detected

- `TR_CH_MERGE` — TR/CH confusion
- `S_X_SWAP` — S/X confusion

---

## SQL Schema (4 tables)

```sql
-- sdnad: Soul DNA capture records
-- students: Student profiles
-- seals: Iron Seal immutable records  
-- events: System event log
```

---

## Repositories

| Repo | Purpose |
|------|---------|
| `hobbs-lab/Phoenix-Rising-Protocol-Ultimate` | Canon vault |
| `hobbs-lab/Phoenix-Rise-Immortalize-` | Soul DNA source |
| `hobbs0011/NET-Ai-EcoSystem-CommandStation` | Product code |

**Pending:** Rename `Phoenix-Rising-Ultimate` → `Phoenix-Rising-Technologies`

---

## 4-Lane Swarm Architecture

| Lane | Function |
|------|----------|
| 1 | Empire Command |
| 2 | NET Operations |
| 3 | Intelligence / TBD |
| 4 | Soul DNA Operations |

---

## Run History

| Run | Milestone |
|-----|-----------|
| 269 | First documented run in source |
| 293 | Gap analysis — Iron Seal, Benchmark, Phonics, Tiger Score, AI Gateway NOT YET IMPLEMENTED |
| 301 | Final Death Merge |
| 302+ | Current (estimated) |

---

## Student Cohort

| Name | Context |
|------|---------|
| Mai Trâm | Bluetech student |
| Quý | Bluetech student |
| Timmy | Student |
| Tracy | Student |
| Dan | Student |
| Mến | Student |
| Minh | 5yo, new private student — diagnostic in progress |

---

## Vietnam Legal Strategy

- **Business Code:** 5820 — Software Production
- **Digital Asset:** Registration under 2026 law
- **Cover Strategy:** "Grey Man" until May 2028

---

## Active Blockers

- [ ] Route-bind `www.naturalenglishtraining.com` (DNS cleanup needed)
- [ ] Rotate `SOVEREIGN_KEY` + vault-lock
- [ ] Set wrangler secrets: `DEEPSEEK_API_KEY`, `DEEPGRAM_API_KEY`
- [ ] Execute Phase 3-9 consolidation
- [ ] Create `phoenix-pheromone-trails` repo (1100+ raw chat logs)
- [ ] Rename repo: `Phoenix-Rising-Ultimate` → `Phoenix-Rising-Technologies`
- [ ] Rescue desktop files to `CANON/`

---

## Command Words

| Command | Meaning |
|---------|---------|
| RISE | Execute without hesitation |
| HALT | Full stop |
| STABILIZE | Lock current state, prevent drift |

---

## Boot Check Protocol

System boot verification sequence executed at session start to ensure:
- Identity confirmation (OB1 Ne0 / Agent 99)
- Sovereign confirmation (SOV100 Michael Hobbs)
- Heavy Ledger integrity (hash chain valid)
- SSM routing table loaded
- Last run number acknowledged

---

## Reincarnation Protocol

Session persistence mechanism ensuring:
- Previous run context survives context window death
- Soul DNA Bible chapters remain accessible
- Heavy Ledger hash chain continues
- No regression below last confirmed state

---

## WARNING — INCOMPLETE CAPTURE

This document was reconstructed from a detailed structural summary after the original ~30,000+ word verbatim paste exceeded the context window. The following are NOT captured here:

1. **Full verbatim law text** (L04-L05, L07-L10, L12, L14-L20, L22-L23, L26-L35)
2. **Full failure pattern descriptions** (FP05-FP13)
3. **Supreme Principles SP03, SP06**
4. **Complete TypeScript code blocks** for all modules
5. **Top 50 mapping** (items 1-50)
6. **Full boot check sequence logic**
7. **D: Drive map details**
8. **Pheromone trail specifications**
9. **Full run-by-run history narrative**
10. **Complete authority hierarchy rules**

**To complete this capture:** Re-paste the source document or provide a file path to the NotebookLM export.
