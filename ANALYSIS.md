# ANALYSIS — claude-code-subagents

Static deep-dive of `mylee04/claude-code-subagents`, a collection of ~31 Claude Code sub-agents with an XP/level gamification layer. Authorization level: **static-only** (no install, no build, no execution).

## 1. Repos cloned

| Field | Value |
|---|---|
| URL | https://github.com/mylee04/claude-code-subagents |
| Commit | `9e1667ad54d676e66feb9dd6a075cefe84b72e8b` ("Major rebranding: Elite Squad → SubAgents", 2025-07-31) |
| License | MIT (`LICENSE` present, "Claude Code Agent Collection Contributors") |
| Size | 2.9 MB on disk (shallow clone, `--depth 1`) |

## 2. Architecture map

Not an app — a **content pack + Python tooling**. The "agents" are Markdown prompt files installed into `~/.claude/agents/`; the gamification layer is standalone Python scripts the user runs manually or via shell aliases.

```
claude-code-subagents/
├── agents/                       # 33 .md agent prompt files (README claims 31 — drift),
│   │                             #   YAML frontmatter (name/description) + role prompt
│   ├── development/ (10)         # python-pro, python-elite, backend-architect, ...
│   ├── infrastructure/ (6)       # devops-engineer, cloud-architect, incident-commander, ...
│   ├── data/ (4)                 # ml-engineer, ai-engineer, data-engineer, ...
│   ├── quality/ (4)              # code-reviewer, test-engineer, performance-engineer, ...
│   ├── product/ (4)              # api-documenter, dx-optimizer, ...
│   ├── business/ (2)             # content-marketer, business-analyst
│   ├── security/ (1)             # security-auditor
│   └── conductor/                # META-AGENTS (the "assembler"):
│       ├── agent-generator.md    #   current: prompt-only project→agent-team generator
│       └── agent-assembler-old.md#   deprecated predecessor (kept in repo)
├── gamification/
│   ├── core/
│   │   ├── agents_tracker.py     # 383 lines: XP/level/achievement tracker; persists JSON
│   │   │                         #   (.claude/agents-tracker.json); log_agent_call() API
│   │   ├── xp_system_redesign.py # 438 lines: XP rates + 300-level threshold curve +
│   │   │                         #   tier mapping (Novice→Legend); session XP calculator
│   │   ├── log_parser.py         # 539 lines: parses ~/.claude/projects conversation logs
│   │   │                         #   → AgentInvocation/SessionMetrics dataclasses
│   │   ├── agent_registry.py     # 796 lines: discovers agents from .md frontmatter,
│   │   │                         #   categorizes, tracks AgentStats, tech-stack matching
│   │   ├── agents-levels.py      # 203 lines: pretty level display mimicking /agents view
│   │   ├── agent_logs_analyzer.py# 751 lines: usage analytics over parsed logs
│   │   ├── feature_coordinator.py# 897 lines: feature→agent-team recommendation
│   │   ├── level_progression_table.py, xp_system_comparison.py  # design/analysis tools
│   │   ├── test_*.py (7 files)   # self-contained test scripts
│   │   └── .claude/squad-tracker.json   # committed sample tracker state (old branding)
│   ├── scripts/
│   │   ├── agents-query.sh       # CLI entry (aliased as `squad`/`agents`)
│   │   ├── agents-monitor.sh
│   │   └── agents-demo.py        # demo with generated sample sessions
│   └── docs/INTEGRATION.md       # admits the core truth: tracking is manual
│                                 #   ("After completing tasks, log the activity:
│                                 #     squad log data-engineer ...")
├── agents-cli                    # 15-line bash forwarder → gamification/scripts/agents-query.sh
├── arena-backend/                # Separate FastAPI app (SQLAlchemy+alembic, WebSockets):
│   │                             #   team XP tracking/leaderboards — early-stage sibling
│   └── app/ (core, models, routers, schemas, services), migrations/, requirements.txt
├── arena-frontend/               # React 18 + framer-motion component library for the
│                                 #   arena leaderboard (components/, types/; no app shell)
├── install.sh                    # cp -r agents/* ~/.claude/agents/ + chmod scripts (76 lines)
├── analyze_agent_usage.py, integration_example.py, demo_agent_registry.py,
│   test_agent_registry.py, run_demo.sh        # root-level demos/experiments
└── AGENT_REGISTRY_SYSTEM.md      # design doc; line 66: "Removed agent-assembler
                                  #   references (no longer used)"
```

### The agent-assembler (key finding)

**There is no programmatic assembler.** The "agent-assembler" is a deprecated Markdown prompt (`agents/conductor/agent-assembler-old.md`, 29 lines), explicitly retired per `AGENT_REGISTRY_SYSTEM.md:66`. Its successor, `agents/conductor/agent-generator.md` (169 lines), is also **pure prompt text**: it instructs Claude (the LLM) to read the project's `claude.md`, detect tech stack, invent 3-8 specialist agents with names/levels/specialties, and write new `.md` files into `~/.claude/agents/`. The "generation" is performed by the LLM at runtime following these instructions; no code in the repo parses projects or emits agent files. The prompt also hardcodes **fabricated-sounding metrics** ("Synergy Bonus: +40% development speed", "ETA: 2-3 days", performance forecast bars) with no computation behind them — these are narrative flavor the model is told to produce.

### The gamification engine — real logic or cosmetic? (key finding)

**Both, in layers:**

1. **Real logic** in `gamification/core/`: genuine, non-trivial Python —
   - `xp_system_redesign.py`: parameterized XP economy (token-based XP at 1 XP/100 input tokens, 1/50 output, 1/200 cache; task complexity 50/200/500 XP; tool combos ×1.2; performance multipliers ×2.0 speed / ×1.5 zero-errors / ×1.3 first-try; streak bonuses) and a computed 300-level threshold curve with increasing increments per tier band (`_calculate_realistic_thresholds`, lines 46-93).
   - `agents_tracker.py`: persistent per-agent stats (level, xp, calls, success rate, streaks, achievements) in JSON.
   - `log_parser.py` / `agent_logs_analyzer.py`: real parsers for `~/.claude/projects` conversation logs extracting invocations, tools, tokens.
   - `agent_registry.py`: real discovery of `.md` agents via YAML frontmatter, with categorization and tech-stack inference.
2. **But weakly wired to reality**: XP accrues primarily through **manual self-logging** — `gamification/docs/INTEGRATION.md` instructs users to run `squad log <agent> "<task>"` after the fact. Automatic detection via `log_parser.py` exists but is heuristic (regex/context-based success detection) and optional. The demo (`agents-demo.py`, `demo_agent_registry.py`) runs on generated sample sessions (`xp_system_redesign.py:343-372`).
3. **Cosmetic layer**: the XP/levels/achievements/synergy bonuses embedded in agent *prompts* (e.g. `agent-generator.md`'s `agent_profile` yaml and "+40% speed" claims) are flavor text — Claude Code's sub-agent system does not read or enforce any of it. Levels shown by `agents-levels.py` are display-only; a "Lv.4 Master" agent is not actually more capable.

## 3. Core flows

**Flow A — Install [static]**: `./install.sh` → verifies `agents/` exists → `cp -r agents/* ~/.claude/agents/` (writes outside the repo, into the user's Claude config) → `chmod +x` gamification scripts and `agents-cli` → prints next steps. Benign but global-state-mutating.

**Flow B — Agent "generation" [static]**: user invokes `/agent-generator` in Claude Code → the LLM follows `agents/conductor/agent-generator.md` → reads project `claude.md` → produces "Project DNA Analysis" text → writes new agent `.md` files to `~/.claude/agents/` → prints team roster with invented synergy metrics. Entirely prompt-driven; no repo code executes.

**Flow C — XP tracking (manual) [static]**: user finishes work → runs `./agents-cli log <agent> <task>` → `agents-query.sh` → `AgentsTracker.log_agent_call()` (`agents_tracker.py`) → updates registry stats (50 XP success / 10 XP failure) → recomputes level via `XPSystemRedesign.level_thresholds` → persists `.claude/agents-tracker.json`.

**Flow D — Automatic tracking (optional, heuristic) [static]**: `ClaudeCodeLogParser` (`log_parser.py`) scans `~/.claude/projects/*.jsonl` conversation logs → builds `AgentInvocation` records (agent, tools, tokens, success heuristics) → `agent_logs_analyzer.py` aggregates → tracker/registry updated.

**Flow E — Level display [static]**: `agents-cli` → `agents-levels.py` scans personal + project agent dirs → joins with tracker JSON → prints level/tier/star table mimicking Claude Code's `/agents` view.

## 4. Run evidence

**Not run: static-only.** The authorizing request prohibits executing third-party code. `install.sh`, the Python gamification modules, and demo scripts were read but not executed. Findings are from source at commit `9e1667a`.

## 5. Risks & notable findings

- **License: MIT** with an actual `LICENSE` file — clean for reuse (quote sparingly, attribute).
- **Install-time execution**: no package-manager hooks (no package.json at root), but `install.sh` itself copies files into `~/.claude/agents/` and chmods scripts — a global side effect users should know about; README's "10 seconds" quick start is `git clone` directly into `~/.claude/agents`, mixing the whole repo (Python tooling, arena app, docs) into the agent directory.
- **Misleading marketing in prompts**: `agent-generator.md` prescribes precise-looking but unfounded metrics ("+40% development speed", "Synergy Bonus: +60% vulnerability detection", ETAs). Any product borrowing this pattern must not present invented numbers as measurements.
- **Self-reported XP**: the primary XP path is manual `squad log` — trivially inflateable and easy to forget; the "automatic" log parsing is heuristic and optional. As a game system it's honest fun; as a measurement system it is not one.
- **Deprecated artifacts left in tree**: `agent-assembler-old.md`, `xp_system_comparison.py`, committed tracker state with the old "Elite Squad" branding (`gamification/core/.claude/squad-tracker.json`), README badge count drift (31 vs 33 files). Indicates churn without cleanup.
- **Duplicated tier logic**: `_get_tier_info` vs `get_tier_info` in `xp_system_redesign.py` (lines 95-108 and 216-229) with different return shapes; tier thresholds re-implemented again in `agents-levels.py`. Copy-paste maintenance hazard.
- **Latent bug**: `display_progression_analysis()` reads `regular_user[...]["days"]` (`xp_system_redesign.py:332-336`) but `calculate_progression_timeframes()` emits `sessions_needed`, not `days` — the "comparison with old system" path would raise `KeyError` if executed. Untested code path (their own `test_performance.py` etc. exist but were not run).
- **arena-backend/frontend are separate half-integrated subprojects**: a FastAPI + SQLAlchemy backend and a React component library for a future "Claude Arena" platform; they add mass (requirements, migrations, node deps) without being wired to the agents or the local gamification scripts.
- **No secrets found**; no network calls in the core gamification scripts (pure local file I/O); arena-backend has its own requirements (not audited in depth).

## 6. Confidence & gaps

- **High confidence**: agent-assembler is prompt-only and deprecated; gamification is real Python but manual/self-reported with a cosmetic in-prompt layer. Both central questions answered from direct reads (`agent-generator.md`, `agent-assembler-old.md`, `xp_system_redesign.py`, `agents_tracker.py`, `log_parser.py`, `agent_registry.py` heads, `INTEGRATION.md`).
- **Medium confidence**: quality/coverage of the log-parser heuristics (539 lines, head + structure read, success-detection regexes not exhaustively evaluated); `feature_coordinator.py` (897 lines, not deeply read).
- **Not deeply read**: arena-backend internals (`app/services`, routers), arena-frontend components, the 31 individual agent prompt files (sampled, not all read), `analyze_agent_usage.py` (772 lines).
- **Not verified at runtime**: whether any of the Python actually runs cleanly (the `days`/`sessions_needed` mismatch suggests at least one broken path), and whether the log parser works against current Claude Code log formats (repo is from 2025-07; Claude Code formats have moved).

## 7. Borrow-worthy for CommandDeck

1. **Tiered XP economy with computed threshold curve** — `gamification/core/xp_system_redesign.py:46-93`. Generating 300 level thresholds programmatically via per-tier increment bands (with comments justifying pacing targets, e.g. "Levels 2-10: 1-2 weeks active use") is a clean, tunable approach — much better than hand-typed tables. The XP rate table (`base_rates`, lines 15-41) is a good starter economy for agent-centric XP (tokens processed, task complexity, tool combos, speed/zero-error multipliers).
2. **Frontmatter-driven agent registry** — `gamification/core/agent_registry.py`. Discovering agents by scanning `.md` files' YAML frontmatter into typed `AgentMetadata`/`AgentStats` dataclasses, with categorization and tech-stack inference, is exactly what CommandDeck needs to catalog a user's stable of agents. The discovery-plus-stats join (registry for identity, tracker for progression) is a sound separation.
3. **Meta-agent pattern for project-specific agent generation** — `agents/conductor/agent-generator.md`. The *idea* (a conductor agent that reads the project brief and spawns tailored specialists) is worth keeping even though the implementation is just a prompt. For CommandDeck: pair this prompt pattern with real code that scaffolds agent definitions, and delete the invented-metrics theater (or clearly label projections as fiction).
4. **Persistent per-agent progression store** — `agents_tracker.py`'s simple JSON schema (level, xp, calls, success rate, streaks, achievements, last_used) is a reasonable minimal shape for unit veterancy in an RTS UI.
5. **Display layer mimicking host UI** — `agents-levels.py` renders levels in the style of Claude Code's own `/agents` view; matching the host tool's visual language is a nice UX trick for CommandDeck's HUD.
6. **Anti-patterns to avoid**: manual self-logging as the primary progression input (wire XP to real events or don't bother); duplicating tier tables across files; invented quantitative claims in prompts; shipping deprecated files with `-old` suffixes; cloning an entire tooling repo into the user's live config directory.
