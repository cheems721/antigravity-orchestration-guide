# Antigravity Orchestration Guide

A practical playbook for orchestrating **Google Antigravity** plugins, global skills, MCP servers, **Paperclip**, and **Harness² (WSL Ubuntu)** as one cohesive engineering environment.

---

## 1. Environment Architecture

Your setup spans two layers: **Windows** (where Antigravity, plugins, global skills, MCP servers, and Paperclip live) and **WSL Ubuntu** (where POSIX-only tools like Google Research's **Harness²** run).

```mermaid
flowchart TB
  User["You (Antigravity Chat / IDE)"] --> Agy["Antigravity Agent (Windows)"]

  subgraph Win["Windows Host (~/.gemini/config/)"]
    Plugins["Plugins (~/.gemini/config/plugins/)<br/>agy-fast · superpowers · ecc · egm · agent-skills · mattpocock-skills<br/>graphify · ponytail · impeccable · ui-ux-pro-max · unslop<br/>open-design · hyperframes · claude-mem · last30days-skill<br/>instagram-agent · career-ops · cli-anything · marketing-skills · humanizer"]
    Skills["Global Skills (~/.gemini/config/skills/)<br/>reverse-engineer-anything · archify · archify-pr<br/>design-taste-frontend · remotion-best-practices<br/>video-use · agent-reach"]
    MCP["MCP Servers (global + plugins)<br/>agy-fast (fast) · rea (rea-agents@6.7.0) · graphify-mcp · open-design"]
    Paperclip["Paperclip CLI (paperclipai)<br/>Multi-agent org & runtime orchestration"]
  end

  subgraph WSL["WSL Ubuntu (~/harness2)"]
    H2["Harness² (Python 3.12 .venv)<br/>Recursive Propose–Probe–Compose"]
    OC["OpenCode Executor (v1.14.18 + bun@1.3.11)"]
    JB["JobBench Dataset (566 files, 35 domains)"]
    H2 --> OC --> JB
  end

  Agy --> Plugins
  Agy --> Skills
  Agy --> MCP
  Paperclip -. "Coordinates runtimes" .-> Agy
  Agy -- "wsl -d Ubuntu" --> H2
```

### Where Customizations Live & Loading Priority

Antigravity discovers customizations in this order (highest priority first):

1. **Workspace project**: `.agents/` (or `AGENTS.md` / `GEMINI.md`) walking up from the active workspace root.
2. **Workspace declared configs**: `skills.json` / `plugins.json`.
3. **Global user config (Windows)**:
   - Plugins: `%USERPROFILE%\.gemini\config\plugins\<plugin-name>\`
   - Global skills: `%USERPROFILE%\.gemini\config\skills\<skill-name>\SKILL.md`
   - Global MCP servers: `%USERPROFILE%\.gemini\config\mcp_config.json`
4. **Built-in customizations**: Bundled with Antigravity.

> **Progressive disclosure:** Antigravity only injects skill names and short descriptions at startup. Full `SKILL.md` instructions are loaded on demand when a task matches—so having many plugins installed does not automatically fill your context window, **as long as you keep prompts scoped** and toggle off unused heavy plugins when needed.

---

## 2. Installed Stack — What to Use and When

Instead of invoking plugins at random, map each tool to a specific phase of your workflow:

### A. Discovery, Architecture & Planning
| Tool | Type | Best Used For |
|---|---|---|
| **`superpowers`** | Plugin (15 skills, 1 hook) | Brainstorming before coding, writing implementation plans, subagent-driven execution, systematic debugging, TDD, and verification before claiming completion. |
| **`mattpocock-skills`** | Plugin (27 skills) | Stress-testing ideas (`grill-me`), turning specs into tickets (`to-spec`, `to-tickets`), domain modeling, rapid prototypes, and writing agent docs. |
| **`graphify`** | Plugin + MCP (`graphify-mcp`) + Python CLI (`graphifyy`) | Turning a codebase, docs, SQL schemas, and PDFs into a deterministic AST-backed knowledge graph you can query without a vector store. |
| **`archify` + `archify-pr`** | Global skills | Generating interactive, self-contained HTML diagrams (10 types: architecture, sequence, workflow, ERD, dataflow, etc.) and visual PR/diff walkthroughs. |

### B. Engineering, Code Quality & Review
| Tool | Type | Best Used For |
|---|---|---|
| **`agent-skills`** | Plugin (26 skills, 5 subagents) | Production engineering workflows plus dedicated subagents: `code-reviewer`, `security-auditor`, `test-engineer`, `accessibility-auditor`, `web-performance-auditor`. |
| **`ecc`** | Plugin (328 skills, 23 rules) | Broad language/framework patterns (Python, Go, Rust, TypeScript, Django, Laravel, Spring Boot, Postgres, Docker, Kubernetes, Playwright E2E, security reviews). |
| **`ponytail`** | Plugin (7 skills) | Anti-overengineering mindset: reuse existing code, standard libraries, and platform features before writing new abstractions. |
| **`egm`** (`google/elephant-goldfish-model`) | Official Plugin (7 skills, 10 agents) | Multi-perspective software design and document review using Elephant/Goldfish personas. |
| **`cli-anything`** (`HKUDS/CLI-Anything`) | Plugin (5 skills) + Python CLI (`cli-hub 0.4.1`) | Turn any software into an agent-native CLI (`cli-anything`, `list`, `refine`, `test`, `validate`) and browse/install community CLI harnesses via `cli-hub install <name>`. |
| **`agy-fast`** (`INK-Q/agy-fast`) | Plugin (`0.4.0`, 1 rule, 1 hook, 1 MCP server) | Non-invasive MCP accelerator for Antigravity: batches up to 20 searches (`batch_search`), atomic multi-file edits + verify (`apply_edits`), symbol outlines/slices (`quick_outline`, `read_slices`), concurrent checks (`run_checks`), and a `SessionStart` snapshot hook to cut turns and token quota. |

### C. Frontend, UI/UX & Design Craft
| Tool | Type | Best Used For |
|---|---|---|
| **`impeccable`** | Plugin (1 skill) | Design vocabulary for steering UI quality (`polish`, `bolder`, `critique`, `audit`) and catching generic "AI slop" before shipping. |
| **`ui-ux-pro-max`** | Plugin (7 skills) | Cross-platform UI/UX design systems, brand identity, banners, and HTML/Chart.js slide decks. |
| **`design-taste-frontend`** (`taste-skill`) | Global skill | Art-directed landing pages and browser-verified frontend polish. *(Note: `skills.sh` automated scanners flagged `library/sites.json` and indirect prompt-injection risk when scraping arbitrary external URLs—review before using on untrusted sites.)* |
| **`open-design`** (`nexu-io/open-design`) | Plugin + MCP (`open-design`) | Local-first collaborative AI design workspace for motion, prototypes, websites, dashboards, presentations, images, and videos. Connects via `od mcp --daemon-url http://127.0.0.1:7456` when the OpenDesign daemon is running. |
| **`unslop`** (`heydamir/unslop`) | Plugin (1 skill) | Turns AI-looking, vibecoded React/Tailwind/HTML interfaces into cohesive, characterful designs (spacing, color, typography, icons, visuals). |

### D. Reverse Engineering & Runtime Inspection
| Tool | Type | Best Used For |
|---|---|---|
| **REA (`rea-agents@6.7.0`)** | Global MCP server (`rea`) + Global skill (`reverse-engineer-anything`) | Inspecting shipped apps/binaries without source: Electron `.asar` & JS bundles, ZIP/APK/IPA/MSIX archives, .NET assemblies, HAR/SAZ network captures, and live browser runtime. *(Native C/C++ or Android decompilation optionally connects to Ghidra/JADX if configured later.)* |

### E. Video & Media Production
| Tool | Type | Best Used For |
|---|---|---|
| **`hyperframes`** (`heygen-com/hyperframes`) | Plugin (9 skills) | HTML-to-MP4 video authoring, Remotion-to-HyperFrames conversion, frame-accurate video reverse-engineering, color grading, and interactive slideshows. |
| **`remotion-best-practices`** (`remotion-dev/remotion`) | Global skill (with 13 sub-skills) | Programmatic React video creation, captions, maps, Studio preview, and rendering best practices. |
| **`video-use`** (`browser-use/video-use`) | Global skill + Python helpers | Conversational editing of real footage (transcription, word-boundary cuts, color grading, overlay animations, and subtitle burn-in). |

### F. Research, Web Access & Cross-Session Memory
| Tool | Type | Best Used For |
|---|---|---|
| **`last30days-skill`** (`mvanhorn/last30days-skill`) | Plugin (1 skill) | Researching any topic across the last 30 days of Reddit, X, YouTube, TikTok, Hacker News, and Polymarket. |
| **`agent-reach`** (`Panniantong/Agent-Reach`) | Global skill + Python CLI (`agent-reach 1.6.2`) | Read-only extraction across YouTube transcripts, Twitter/X, Reddit, Bilibili, Xiaohongshu, GitHub, and V2EX without API fees. |
| **`claude-mem`** (`thedotmack/claude-mem`) | Plugin (`17.13.0`) | Cross-session context capture and memory compression. *(Note: installed under `plugins/claude-mem`; full hook/worker wiring is packaged in its `plugin/` subdir if you want to connect its local worker service later.)* |

### G. Writing, Growth, Social & Career Ops
| Tool | Type | Best Used For |
|---|---|---|
| **`humanizer`** | Plugin (1 skill) | Removing telltale AI phrasing from prose, docs, blog posts, and emails. |
| **`marketing-skills`** | Plugin (53 skills) | Copywriting, SEO audits, CRO, pricing, onboarding, launches, and growth loops. |
| **`instagram-agent`** (`Jakeschincariol/instagram-agent-skill`) | Plugin (13 skills) | End-to-end Instagram workflows: account audits, viral research, Reels hooks, carousels, captions, DMs, and humanizing copy. |
| **`career-ops`** (`career-ops-hq/career-ops`) | Plugin (2 hooks) + Global CLI (`@santifer/career-ops`) | Local AI job-search agent: scan job boards, score roles 1–5 against your CV, tailor ATS-friendly resumes/cover letters, prep interviews, and track applications (`career-ops init <folder>`). |

### H. Multi-Agent & Recursive Harness Orchestration
| Tool | Runtime | Best Used For |
|---|---|---|
| **`paperclipai`** (`paperclipai` / `pc`) | Windows global CLI | Self-hosted agent org chart & control plane that coordinates multiple agent runtimes (Antigravity, Claude Code, Codex, OpenCode, Cursor). |
| **`harness2`** (`google-research/harness2`) | WSL Ubuntu (`~/harness2/.venv`) | Recursive agent harnessing (**Propose–Probe–Compose**) over OpenCode or Codex executors on professional benchmarks (`JobBench`, `LAB`, `WorkBuddy-Bench`). |

### I. Standalone Apps & Local LLM Routers (Reference Only)
These repositories are standalone applications or OpenAI-compatible LLM routers rather than Antigravity skills, so they are documented here for reference without local installation:
- **[THU-MAIC/OpenMAIC](https://github.com/THU-MAIC/OpenMAIC)** — Open Multi-Agent Interactive Classroom web app for generating interactive, multi-agent learning experiences.
- **[magnitudedev/magnitude](https://github.com/magnitudedev/magnitude)** — Open-source local inference engine that spreads models across GPU, RAM, and SSD on everyday Macs and PCs.
- **[HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading)** — Standalone personal trading agent application.
- **[tashfeenahmed/freellmapi](https://github.com/tashfeenahmed/freellmapi)** — Free LLM API aggregator exposing multiple free providers behind one OpenAI-compatible `/v1` endpoint.
- **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute)** — Open-source multi-provider OpenAI-compatible router with quota-aware fallback, caching, and token compression.

---

## 3. Orchestration Playbooks

### Playbook 1: Build a New Feature End-to-End
1. **Align & design**: Ask Antigravity to use `superpowers` (`brainstorming`) or `mattpocock-skills` (`grill-me`) to pressure-test requirements before touching code.
2. **Map the codebase**: On unfamiliar repos, run `graphify` to build a knowledge graph or `archify` to diagram the target subsystem.
3. **Keep scope minimal**: Invoke `ponytail` to check whether the standard library or existing modules already solve part of the problem.
4. **Implement with guardrails**: Use `superpowers` (`writing-plans` → `test-driven-development`) plus domain patterns from `ecc` or `agent-skills`.
5. **Multi-angle review**: Delegate to `agent-skills` subagents (`code-reviewer`, `security-auditor`, `test-engineer`), and generate a visual PR walkthrough with `archify-pr`.

### Playbook 2: Frontend / Landing Page Polish
1. **Design system & layout**: Start with `ui-ux-pro-max` for tokens, typography, and layout structure.
2. **Critique & refine**: Run `impeccable` to audit hierarchy, contrast, spacing, and remove generic AI patterns.
3. **Performance & accessibility**: Run `agent-skills` subagents (`accessibility-auditor`, `web-performance-auditor`).
4. **Copy pass**: Run `marketing-skills` (`copywriting` / `cro`) followed by `humanizer` to make copy sound natural.

### Playbook 3: Reverse-Engineer a Shipped App or Capture
1. Ensure the `rea` MCP server is loaded (verify via **Additional Options (`...`) → MCP Servers**).
2. Give Antigravity a concrete local target, for example:
   > *"Use REA to inspect `C:\path\to\resources\app.asar` and trace how authentication tokens are stored and refreshed."*
3. Pair with `archify` to turn REA's findings into an interactive architecture or sequence diagram.

### Playbook 4: Collaborative Design in OpenDesign
1. Start the local OpenDesign daemon on `http://127.0.0.1:7456` (either from a local `nexu-io/open-design` clone via `corepack enable && pnpm install && pnpm tools-dev run web` with `od` on `PATH`, or via `deploy/docker-compose.yml`).
2. In Antigravity, the `open-design` plugin's MCP server (`od mcp --daemon-url http://127.0.0.1:7456`) lets you create and iterate on prototypes, decks, dashboards, and visual assets directly inside the OpenDesign workspace—paired with `impeccable` and `ui-ux-pro-max` for design review.

### Playbook 5: AI Job Search with Career-Ops
1. Create a dedicated job-search workspace:
   ```powershell
   career-ops init C:\Users\Ng Yi MIng\.gemini\antigravity\scratch\career-ops
   ```
2. Open that folder in Antigravity and chat to set up your CV, profile, and target roles.
3. Paste job postings or run scans to score roles 1–5, generate ATS-tailored resumes and cover letters (pair with `humanizer` for natural tone), and track applications locally.

### Playbook 6: Drive Harness² (WSL Ubuntu) from Antigravity
Harness² runs in **WSL Ubuntu** using its own **OpenCode** or **Codex** executor—it does not load Antigravity plugins directly, but you can pair them cleanly:
- **Drive experiments from Antigravity**: Ask Antigravity to run `harness2`, `harness2-judge`, and `harness2-report` in WSL Ubuntu, inspect `~/harness2/runs/`, and diagnose failures.
- **Reuse selected `SKILL.md` skills inside Harness²**: Your Windows plugins are readable from WSL at `/mnt/c/Users/<you>/.gemini/config/plugins/<plugin>/skills/`. Copy 2–5 domain-relevant `SKILL.md` folders into your WSL OpenCode/Codex skill path rather than loading all 400+ skills at once.

---

## 4. Managing Your Environment

### Plugin Lifecycle (`agy` CLI)
```powershell
# List all installed plugins and their enabled/disabled state
agy plugin list

# Install a plugin from a GitHub repo (auto-converts Claude Code & Gemini CLI plugins)
agy plugin install https://github.com/<owner>/<repo>

# Validate a plugin before installing
agy plugin validate https://github.com/<owner>/<repo>

# Enable, disable, or uninstall a plugin
agy plugin enable <name>
agy plugin disable <name>
agy plugin uninstall <name>
```

> **Tip:** If you have many plugins enabled and notice noisy skill selection or slower startup, disable niche plugins you aren't currently using (`agy plugin disable <name>` or via the **Customizations / Plugins** UI) and re-enable them when needed.

### When Do You Need to Restart Antigravity?
- **Enabling/disabling an existing plugin**: Takes effect live (no restart needed).
- **Adding a new skill folder**: Discovered automatically on the next turn.
- **Adding/editing an MCP server (`mcp_config.json`) or changing Windows `PATH`**: **Restart Antigravity** so the language server spawns the new MCP server with the updated environment.

### Health Checks
```powershell
# Verify REA MCP registration and bundled skill
npx rea-agents doctor --client antigravity

# Verify Archify core runtime
node "$HOME\.gemini\config\skills\archify\bin\archify.mjs" doctor

# Verify Paperclip CLI
paperclipai --version

# Verify Graphify CLI
graphify --help

# Verify Career-Ops CLI
career-ops --help

# Verify Agent-Reach CLI
agent-reach --help

# Verify CLI-Hub (CLI-Anything)
cli-hub --version

# Verify agy-fast plugin health
node "$HOME\.gemini\config\plugins\agy-fast\scripts\install.mjs" doctor
```

In **WSL Ubuntu** (Harness² + JobBench):
```bash
cd ~/harness2
source .venv/bin/activate
harness2-check --bench jb
harness2 --bench jb --k 1 --mode parallel --max-tasks 1 --dry-run
```

---

## 5. Reproducing This Setup from Scratch

### 1. Antigravity Plugins (Windows PowerShell)
```powershell
agy plugin install https://github.com/obra/superpowers
agy plugin install https://github.com/mattpocock/skills
agy plugin install https://github.com/affaan-m/ECC
agy plugin install https://github.com/addyosmani/agent-skills
agy plugin install https://github.com/blader/humanizer
agy plugin install https://github.com/coreyhaines31/marketingskills
agy plugin install https://github.com/nextlevelbuilder/ui-ux-pro-max-skill
agy plugin install https://github.com/DietrichGebert/ponytail
agy plugin install https://github.com/pbakaus/impeccable
agy plugin install https://github.com/Graphify-Labs/graphify
agy plugin install https://github.com/nexu-io/open-design
agy plugin install https://github.com/career-ops-hq/career-ops
agy plugin install https://github.com/heygen-com/hyperframes
agy plugin install https://github.com/thedotmack/claude-mem
agy plugin install https://github.com/mvanhorn/last30days-skill
agy plugin install https://github.com/Jakeschincariol/instagram-agent-skill
agy plugin install https://github.com/heydamir/unslop
agy plugin install https://github.com/HKUDS/CLI-Anything
```

### 2. Global Skills & CLIs (Windows PowerShell)
```powershell
# REA (Reverse Engineer Anything) MCP + skill
npx rea-agents setup --client antigravity

# agy-fast (non-invasive MCP accelerator plugin + SessionStart snapshot hook)
npx -y agy-fast install

# Archify + Archify PR skills
npx -y skills@latest add https://archify.si --skill archify --skill archify-pr --agent antigravity --global --copy --yes

# Taste Skill (review security report before using on untrusted URLs)
npx -y skills@latest add https://github.com/Leonxlnx/taste-skill --skill "*" --agent antigravity --global --copy --yes

# Graphify Python CLI + MCP binary (ensure Python Scripts dir is on PATH)
python -m pip install --user graphifyy

# Agent-Reach Python CLI + global skill (ensure Python Scripts dir is on PATH)
python -m pip install --user https://github.com/Panniantong/Agent-Reach/archive/main.zip

# CLI-Anything Hub package manager (installs cli-hub)
python -m pip install --user cli-anything-hub

# Remotion Best Practices skill (single skill from remotion-dev/remotion)
npx -y skills@latest add https://github.com/remotion-dev/remotion --skill remotion-best-practices --agent antigravity --global --copy --yes

# Paperclip multi-agent orchestrator
npm install -g paperclipai
# Launch when ready: paperclipai onboard --yes (or: paperclipai test-drive)

# Career-Ops global workspace initializer
npm install -g @santifer/career-ops
# Create a workspace: career-ops init ./career-ops

# OpenDesign local daemon (optional, needed for the open-design MCP server on :7456)
# git clone https://github.com/nexu-io/open-design.git
# cd open-design && corepack enable && pnpm install && pnpm tools-dev run web
```

### 3. Harness² + JobBench (WSL Ubuntu)
```bash
# Prerequisites: Python 3.12, uv, Node 20+, gcloud CLI
git clone https://github.com/google-research/harness2.git ~/harness2
cd ~/harness2
uv venv --python 3.12 .venv
source .venv/bin/activate
uv pip install -e '.[render]'

# Local offline demo (no API keys required)
harness2-demo --output runs/demo --k 2

# Benchmark setup (JobBench)
cp .env.example .env
harness2-setup jb

# Configure Vertex AI credentials & models in .env, then authenticate:
gcloud auth application-default login
harness2-check --bench jb
```

---

## 6. Best Practices & Guardrails
- **Never commit secrets**: Keep `.env`, GCP credentials, API keys, and `mcp_config.json` tokens out of Git repositories.
- **Avoid duplicate installs**: Don't install the same repo via both `agy plugin install` and `npx skills add`, or Antigravity will see duplicate skills.
- **Scope your context**: When seeding skills into Harness² or prompting Antigravity on large projects, name the exact skill or workflow you want rather than asking the agent to apply everything at once.
