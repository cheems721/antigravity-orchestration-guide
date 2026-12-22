# Antigravity Orchestration Guide

A practical playbook for orchestrating Google Antigravity plugins, standalone skills, MCP servers, Paperclip, and Harness² (WSL Ubuntu) as one lean, bundle-managed engineering environment.

> **Core rule:** Keep only the tiny **Core** set enabled globally. Leave specialized and heavy plugins **disabled by default**, and flip them on per project as **bundles** so you stay well under Antigravity's 20,000-token customization budget.

---

## 1. Environment Architecture

Your setup spans two layers: **Windows** (where Antigravity, plugins, standalone skills, MCP servers, and Paperclip live) and **WSL Ubuntu** (where POSIX-only tools like Google Research's Harness² run).

```mermaid
flowchart TB
  User["You (Antigravity Chat / IDE)"] --> Agy["Antigravity Agent (Windows)"]

  subgraph Win["Windows Host (%USERPROFILE%\\.gemini\\config\\)"]
    Core["Core Plugins (Always On)<br/>agy-fast · context7 · gdocs · gdrive · browse · impeccable"]
    Bundles["On-Demand Plugin Bundles (56 Disabled by Default)<br/>web-ui · ui-alt · robotics · flutter · spec · superpowers<br/>mattpocock · review · media · growth · career · google-dev<br/>science · sci-pack · gcp-data · web-cloud · ops · cli-gen<br/>caveman · gstack · ecc · mem"]
    Skills["Standalone Skills (~/.gemini/config/skills/)<br/>Active: agent-reach · archify · archify-pr · mineru<br/>Paused (skills.json): design-taste-frontend · remotion-best-practices · video-use<br/>Workspace CLI pack: gws-* · persona-* · recipe-* (scope via skills.json)<br/>Project-scoped: reverse-engineer-anything"]
    MCP["MCP Servers (global + plugins)<br/>agy-fast_fast · context7 · rea (on demand) · graphify · open-design"]
    Stars["Star Organizer (agy-stars)<br/>GraphQL scan · Checkbox picker · 4 GitHub Star Lists"]
    Paperclip["Paperclip CLI (paperclipai)<br/>Multi-agent org & runtime orchestration"]
  end

  subgraph WSL["WSL Ubuntu (~/harness2)"]
    H2["Harness² (Python 3.12 .venv)<br/>Recursive Propose–Probe–Compose"]
    OC["OpenCode Executor (v1.14.18 + bun@1.3.11)"]
    JB["JobBench Dataset (566 files, 35 domains)"]
    H2 --> OC --> JB
  end

  Agy --> Core
  Agy -. "agy-bundle on/solo/use/auto" .-> Bundles
  Agy --> Skills
  Agy --> MCP
  Paperclip -. "Coordinates runtimes" .-> Agy
  Agy -- "wsl -d Ubuntu" --> H2
```

### Where Customizations Live & Loading Priority

Antigravity discovers customizations in this order (highest priority first):

1. **Workspace project:** `.agents/` (plus `AGENTS.md` / `GEMINI.md`) walking up from the active workspace root.
2. **Workspace manifests:** `.agents/skills.json`, `.agents/plugins.json`, `.agents/rules.json`, `.agents/agents.json`.
3. **Global user config (Windows):**
   - Plugins: `%USERPROFILE%\.gemini\config\plugins\<plugin-name>\`
   - Standalone skills: `%USERPROFILE%\.gemini\config\skills\<skill-name>\SKILL.md` (also scans `%USERPROFILE%\.agents\skills\`)
   - Skill exclude manifest: `%USERPROFILE%\.gemini\config\skills.json`
   - Global MCP servers: `%USERPROFILE%\.gemini\config\mcp_config.json`
4. **Built-in customizations:** Bundled with Antigravity (do not count against your token budget).

### Token Budget & Eviction Rules (Why Bundles Matter)

Antigravity uses **progressive disclosure** (only skill names, paths, and short descriptions load at startup; full `SKILL.md` bodies load on demand), **but discovery metadata still has hard caps**:

- **Rules budget:** `20,000` tokens (separate from everything else).
- **Other Customizations budget:** `20,000` tokens **shared** across active user **Skills**, **Subagents**, **Workflows**, and **MCP Tools**.
- **What happens when you exceed 20k:** Antigravity **evicts the largest items first**—not just excess skills, but also **eager-loaded MCP tools** like `agy-fast_fast` (~1,734 tokens) and `gemini-api_gemini-api-docs` (~899 tokens), even while `agy-fast`'s `AGENTS.md` rule stays loaded in the Rules bucket.
- **Standalone skill exclude caveat:** A global `"exclude"` entry in `%USERPROFILE%\.gemini\config\skills.json` hides matching skill names **everywhere**, including project `.agents/skills/` folders. For project-specific skills like `reverse-engineer-anything`, **move the folder** into `<project>\.agents\skills\` instead of excluding it globally.

---

## 2. Plugin Bundles & Quick Switcher

All **63 installed plugins** are grouped below into **zero-overlap bundles** so `on`, `off`, `solo`, `use`, and `auto` behave predictably.

### Bundle Reference Matrix

| Bundle | Plugins (Exact `agy` IDs) | Skills / Key Components | When to Enable |
| :--- | :--- | :--- | :--- |
| `core` *(Always On)* | `agy-fast`, `context7`, `gdocs`, `gdrive`, `browse`, `impeccable` | 5 skills, 2 MCP servers, 1 rule, 1 hook | Everyday default. Keep enabled across projects. *(Switch `agy-fast` to `--tool-loading lazy` or `--project` if you want it out of non-coding chats.)* |
| `web-ui` | `chrome-devtools-plugin`, `modern-web-guidance-plugin`, `unslop` | 10 skills | Web frontend builds, DOM debugging, layout polish (e.g., `bid`, `WBLE Organizer`). |
| `ui-alt` | `ui-ux-pro-max`, `open-design`, `emil` | 30 skills, 1 MCP server | Alternate design system, UI animation engineering (`emil`), and OpenDesign daemon (`:7456`). Avoid stacking with `design-taste-frontend` simultaneously. |
| `robotics` | `robotics-overview`, `robotics-hardware-design`, `robotics-planning-and-control`, `robotics-simulation`, `human-robot-interaction` | 35 skills, 3 rules | ROS 2, simulation, Robocon, sumobot, and hardware control work. |
| `flutter` | `flutter`, `android-cli-plugin` | 28 skills, 1 agent, 2 rules, 1 MCP server | Flutter / Dart / Android mobile app projects. |
| `spec` | `egm` | 7 skills, 10 agents | High-stakes design docs using Elephant/Goldfish review personas *(burns extra tokens when invoked)*. |
| `superpowers` | `superpowers`, `ponytail`, `andrej-karpathy-skills`, `i-have-adhd` | 24 skills, 1 hook | Structured brainstorm → plan → TDD → verify loop with YAGNI discipline, Karpathy coding discipline, and focus-friendly output. |
| `mattpocock` | `mattpocock-skills` | 27 skills | `grill-me`, `to-spec`, `to-tickets`, domain modeling. *(Use instead of `superpowers`, not stacked.)* |
| `review` | `agent-skills`, `graphify`, `understand-anything` | 27+ skills, 5 agents, 1 MCP server, 1 hook | Repo mapping (`graphify`, `understand-anything`) plus dedicated review/security/a11y/perf subagents. |
| `media` | `hyperframes`, `diagram-design` | 17 skills | HTML-to-MP4 authoring, video reverse-engineering, slideshows, and visual diagram design. |
| `growth` | `marketing-skills`, `instagram-agent`, `humanizer`, `last30days-skill` | 68 skills | Copywriting, SEO, CRO, Instagram workflows, recent social research, prose cleanup. |
| `career` | `career-ops` | 2 hooks (+ global CLI) | Dedicated job-search workspace (`career-ops init <folder>`). |
| `google-dev` | `gemini-api`, `google-developer-knowledge`, `google-antigravity-sdk`, `google_maps_platform` | 8 skills, 2 MCP servers | Projects calling Gemini API *(~899 eager tokens)*, Maps, or Antigravity SDK. |
| `science` | `science-overview`, `scientific-literature`, `genomics`, `structural-biology`, `chemistry` | 70 skills, 1 rule, 3 MCP servers | Literature/citation lookups or biology/chemistry work. |
| `sci-pack` *(Solo only)* | `scientific-agent-skills` | 177 skills | Large scientific skills collection (`K-Dense-AI/scientific-agent-skills`). **Enable solo only** so it does not crowd the 20k budget. |
| `caveman` | `caveman` | 23 skills, 1 agent | Ultra-concise response and workflow modes (`JuliusBrussee/caveman`). |
| `gstack` *(Solo only)* | `gstack` | 1 skill, 1 hook | Garry Tan's agent workflow pack (`garrytan/gstack`). Keep separate due to its hook. |
| `gcp-data` | `data-agent-kit-plugin` | 44 skills, 15 MCP servers, 2 hooks | Google Cloud data stacks (Firestore, BigQuery, Spark, AlloyDB, Spanner, Cloud SQL, GCS). |
| `web-cloud` | `cloudflare`, `vercel-plugin`, `netlify`, `firebase`, `supabase`, `railway` | 96 skills, 4 agents, 3 rules, 5 MCP servers | **Prefer individual `agy plugin enable <name>`** instead of turning all 6 on at once. |
| `ops` | `dynatrace`, `linear`, `stripe`, `zapier`, `atlassian-twg-cli` | 43 skills, 3 rules, 4 MCP servers | **Prefer enabling individually** for the specific SaaS/observability stack in use. |
| `cli-gen` | `cli-anything` | 5 skills (+ `cli-hub` CLI) | Turning desktop/GUI tools into agent-native CLI harnesses. |
| `notes` | `obsidian` | 7 skills | Local Obsidian vaults: Markdown, Bases, Canvas, Sync/Publish (`obsidian-headless`), web extraction (`defuddle`), and templates (`knap`). |
| `ecc` *(Solo only)* | `ecc` | 328 skills, 23 rules | **Never combine with other bundles**—328 skills alone exceed the 20k budget and trigger eviction. |
| `mem` | `claude-mem` | Hooks / worker bridge | Persistent cross-session memory *(leave off if unused to avoid hook latency)*. |

> **First-time sync:** If `egm`, `open-design`, `ui-ux-pro-max`, `chrome-devtools-plugin`, or `modern-web-guidance-plugin` are still enabled from earlier sessions, run `agy-bundle reset` once to snap back to the lean **Core** set.

### Project Presets (Auto-Switched Over `core`)

Every preset resets to **`core`** first, then layers on only what that project actually needs so **Other Customizations** stays well below `20,000` tokens.

| Preset | Matches Folder Names (`auto`) | Bundles / Extra Plugins | Estimated Total | Notes |
| :--- | :--- | :--- | :--- | :--- |
| `bid` | `*bid*` (`utar-auto-timetable-bid`) | `web-ui`, `superpowers` | ~40 skills (~7.9k) | Scraping, DOM inspection, structured debugging/TDD |
| `wble` | `*wble*` (`WBLE Organizer`) | `web-ui` | ~18 skills (~4.5k) | Web UI & browser debugging |
| `robocon` | `*robocon*`, `*sumobot*`, `*auron*` | `robotics` | ~43 skills (~8.3k) | ABU Robocon 2027, sumobot, Auron ROS 2 *(layer `on superpowers` if needed)* |
| `flutter` | `*flutter*` | `flutter` | ~36 skills (~7.3k+) | Flutter / Dart / Android apps |
| `embedded` | `*lab2*`, `*parachute*`, `*proteus*` | `core` only | ~8 skills (~3.0k) | Cleanest setup for PIC18/Pico C, Assembly & circuit sims |
| `study` | `*ueme*` | `core` only | ~8 skills (~3.0k) | `UEME4253` & PDF guides *(optional: `agy plugin enable humanizer`)* |
| `cli` | `cli[-_\s]*project` (`CLI Project`) | `cli-gen`, `superpowers` | ~35 skills (~7.1k) | `CLI-Anything` harnesses + structured build loop |
| `re` | `re`, `rea`, `reverse*`, `*-re` | `core` + `rea` MCP | ~9 skills + `rea` | Open your RE folder with `reverse-engineer-anything` in `.agents\skills\` |
| `career` | `*career-ops*` | `career` + `humanizer` | ~9 skills (~3.1k) | Run inside your `career-ops` workspace |

*(Token estimates assume ~153 tok/skill average from your audit plus `agy-fast` eager MCP and `context7` lazy MCP.)*

### PowerShell Bundle Manager (`agy-bundle`)

Add or replace this in `$PROFILE` (`notepad $PROFILE`), then reload with `. $PROFILE`:

```powershell
function agy-bundle {
  param(
    [Parameter(Position = 0)]
    [ValidateSet('status', 'list', 'projects', 'on', 'off', 'solo', 'use', 'auto', 'reset')]
    [string]$Action = 'status',

    [Parameter(Position = 1)]
    [string]$Name
  )

  $core = @('agy-fast', 'context7', 'gdocs', 'gdrive', 'browse', 'impeccable')

  $bundles = [ordered]@{
    'web-ui'      = @('chrome-devtools-plugin', 'modern-web-guidance-plugin', 'unslop')
    'ui-alt'      = @('ui-ux-pro-max', 'open-design', 'emil')
    'robotics'    = @('robotics-overview', 'robotics-hardware-design', 'robotics-planning-and-control', 'robotics-simulation', 'human-robot-interaction')
    'flutter'     = @('flutter', 'android-cli-plugin')
    'spec'        = @('egm')
    'superpowers' = @('superpowers', 'ponytail', 'andrej-karpathy-skills', 'i-have-adhd')
    'mattpocock'  = @('mattpocock-skills')
    'review'      = @('agent-skills', 'graphify', 'understand-anything')
    'media'       = @('hyperframes', 'diagram-design')
    'growth'      = @('marketing-skills', 'instagram-agent', 'humanizer', 'last30days-skill')
    'career'      = @('career-ops')
    'google-dev'  = @('gemini-api', 'google-developer-knowledge', 'google-antigravity-sdk', 'google_maps_platform')
    'science'     = @('science-overview', 'scientific-literature', 'genomics', 'structural-biology', 'chemistry')
    'sci-pack'    = @('scientific-agent-skills')
    'gcp-data'    = @('data-agent-kit-plugin')
    'web-cloud'   = @('cloudflare', 'vercel-plugin', 'netlify', 'firebase', 'supabase', 'railway')
    'ops'         = @('dynatrace', 'linear', 'stripe', 'zapier', 'atlassian-twg-cli')
    'cli-gen'     = @('cli-anything')
    'notes'       = @('obsidian')
    'caveman'     = @('caveman')
    'gstack'      = @('gstack')
    'ecc'         = @('ecc')
    'mem'         = @('claude-mem')
  }

  $projects = [ordered]@{
    'bid'      = @{ match = 'bid';                                bundles = @('web-ui', 'superpowers');  plugins = @();            mcp = @();      note = 'utar-auto-timetable-bid (DOM inspection, TDD/debugging)' }
    'wble'     = @{ match = 'wble';                               bundles = @('web-ui');                 plugins = @();            mcp = @();      note = 'WBLE Organizer (web UI & browser debugging)' }
    'robocon'  = @{ match = 'robocon|sumobot|auron';              bundles = @('robotics');               plugins = @();            mcp = @();      note = 'ABU Robocon 2027, sumobot & Auron ROS 2' }
    'flutter'  = @{ match = 'flutter';                            bundles = @('flutter');                plugins = @();            mcp = @();      note = 'Flutter / Dart / Android apps' }
    'embedded' = @{ match = 'lab2|parachute|proteus';             bundles = @();                         plugins = @();            mcp = @();      note = 'Core only — best for PIC18/Pico C, ASM & circuit sims' }
    'study'    = @{ match = 'ueme';                               bundles = @();                         plugins = @();            mcp = @();      note = 'Core only — UEME4253 & PDF study guides' }
    'cli'      = @{ match = 'cli[-_\s]*project';                  bundles = @('cli-gen', 'superpowers'); plugins = @();            mcp = @();      note = 'CLI Project (CLI-Anything + structured build loop)' }
    're'       = @{ match = '^(re|rea|reverse[-_ ]?eng)|[-_]re$'; bundles = @();                         plugins = @();            mcp = @('rea'); note = 'Open RE folder containing .agents\skills\reverse-engineer-anything' }
    'career'   = @{ match = 'career[-_ ]?ops';                    bundles = @('career');                 plugins = @('humanizer'); mcp = @();      note = 'Run inside your career-ops workspace folder' }
  }

  switch ($Action) {
    'status' {
      Write-Host "Currently enabled plugins:" -ForegroundColor Cyan
      agy plugin list | Where-Object { $_ -match '^-\s+\S+\s+\(enabled' }
    }
    'list' {
      Write-Host "core (always on): $($core -join ', ')" -ForegroundColor Green
      foreach ($k in $bundles.Keys) {
        Write-Host ("{0,-12}: {1}" -f $k, ($bundles[$k] -join ', '))
      }
    }
    'projects' {
      foreach ($k in $projects.Keys) {
        $p = $projects[$k]
        $mcpLabels = @($p.mcp | ForEach-Object { "mcp:$_" })
        $parts = @('core') + @($p.bundles) + @($p.plugins) + $mcpLabels
        Write-Host ("{0,-10}: {1}" -f $k, ($parts -join ' + ')) -ForegroundColor Cyan
        Write-Host ("            {0}" -f $p.note) -ForegroundColor DarkGray
      }
    }
    'on' {
      if (-not $Name -or -not $bundles.Contains($Name)) {
        Write-Error "Unknown bundle '$Name'. Run: agy-bundle list"
        return
      }
      foreach ($p in $bundles[$Name]) { agy plugin enable $p }
      Write-Host "Enabled bundle '$Name'." -ForegroundColor Green
    }
    'off' {
      if (-not $Name -or -not $bundles.Contains($Name)) {
        Write-Error "Unknown bundle '$Name'. Run: agy-bundle list"
        return
      }
      foreach ($p in $bundles[$Name]) { agy plugin disable $p }
      Write-Host "Disabled bundle '$Name'." -ForegroundColor Yellow
    }
    'reset' {
      $enabled = @(foreach ($line in (agy plugin list)) {
        if ($line -match '^-\s+(\S+)\s+\(enabled') { $Matches[1] }
      })
      foreach ($p in $enabled) {
        if ($core -notcontains $p) { agy plugin disable $p }
      }
      foreach ($p in $core) {
        if ($enabled -notcontains $p) { agy plugin enable $p }
      }
      $reaActive = agy mcp list 2>$null | Where-Object { $_ -match '(^|\s)rea(\s|:|$)' -and $_ -notmatch 'disabled' }
      if ($reaActive) { agy mcp disable rea }
      Write-Host "Reset to core: $($core -join ', ')" -ForegroundColor Green
    }
    'solo' {
      if (-not $Name -or -not $bundles.Contains($Name)) {
        Write-Error "Unknown bundle '$Name'. Run: agy-bundle list"
        return
      }
      agy-bundle reset
      agy-bundle on $Name
    }
    'use' {
      if (-not $Name -or -not $projects.Contains($Name)) {
        Write-Error "Unknown preset '$Name'. Run: agy-bundle projects"
        return
      }
      $proj = $projects[$Name]
      agy-bundle reset
      foreach ($b in $proj.bundles) { agy-bundle on $b }
      foreach ($p in $proj.plugins) { agy plugin enable $p }
      foreach ($m in $proj.mcp) {
        $exists = agy mcp list 2>$null | Where-Object { $_ -match "(^|\s)$([regex]::Escape($m))(\s|:|$)" }
        if ($exists) {
          agy mcp enable $m
        } else {
          Write-Host "Note: MCP server '$m' not found in 'agy mcp list' — skipping." -ForegroundColor Yellow
        }
      }
      Write-Host "Active preset '$Name' — $($proj.note)" -ForegroundColor Green
    }
    'auto' {
      $folder = (Get-Item .).Name
      $matched = $null
      foreach ($k in $projects.Keys) {
        if ($folder -match $projects[$k].match) { $matched = $k; break }
      }
      if ($matched) {
        Write-Host "Detected '$folder' -> preset '$matched'." -ForegroundColor Cyan
        agy-bundle use $matched
      } else {
        Write-Host "No preset matched '$folder' — resetting to core." -ForegroundColor Yellow
        agy-bundle reset
      }
    }
  }
}

# Optional short alias:
# Set-Alias ab agy-bundle
```

**Daily usage:**

```powershell
agy-bundle projects       # List all project presets
agy-bundle use bid        # Switch to utar-auto-timetable-bid stack
agy-bundle use robocon    # Switch to robotics stack
agy-bundle use wble       # Switch to WBLE Organizer stack
agy-bundle use embedded   # Drop to core for Lab2.X / Parachute / Proteus
agy-bundle auto           # Auto-pick preset from current folder name
agy-bundle reset          # Back to core (also disables rea MCP if active)
```

### Standalone Skills (`%USERPROFILE%\.gemini\config\skills\`)

These standalone skills aren't inside plugins, so toggle them via `skills.json` or folder scope:

| Skill | Default State | How to Manage |
| :--- | :--- | :--- |
| `agent-reach` | **Active (global)** | Read-only fetcher (YouTube, X, Reddit, Bilibili, Xiaohongshu, GitHub). Uses Chrome logins for gated sites—use caution with primary accounts. |
| `archify` | **Active (global)** | Interactive HTML architecture/sequence/ERD diagrams. |
| `archify-pr` | **Active (global)** | Visual PR/diff companion for `archify` *(exclude together with `archify` if unused)*. |
| `mineru` | **Active (global)** | PDF/document OCR, tables, formulas, and structured parsing (`opendatalab/MinerU`). |
| `googleworkspace/cli` (`gws-*`, `persona-*`, `recipe-*`) | **Active (~95 skills — watch budget)** | Google Workspace CLI skill pack. **20k token-budget note:** exclude unused `gws-*`, `persona-*`, or `recipe-*` skills in `skills.json` if **Other Customizations** climbs toward `20,000` tokens. |
| `design-taste-frontend` | **Paused (`skills.json`)** | Overlaps with `impeccable`. Remove from `"exclude"` only when you want it specifically. |
| `remotion-best-practices` | **Paused (`skills.json`)** | Remove from `"exclude"` when building Remotion React videos. |
| `video-use` | **Paused (`skills.json`)** | Remove from `"exclude"` when editing footage through the agent. |
| `reverse-engineer-anything` | **Move to RE workspace** | Move out of global into `<re-project>\.agents\skills\` so it loads only in reversing folders (paired with `agy mcp enable rea` / `agy mcp disable rea`). |

Apply the standalone exclusions without deleting any files:

```powershell
@'
{
  "exclude": [
    "design-taste-frontend",
    "remotion-best-practices",
    "video-use"
  ]
}
'@ | Set-Content -Path "$env:USERPROFILE\.gemini\config\skills.json" -Encoding UTF8
```

Move `reverse-engineer-anything` into your reversing project folder:

```powershell
$dest = "<path-to-re-folder>\.agents\skills"
New-Item -ItemType Directory -Path $dest -Force | Out-Null
Move-Item "$env:USERPROFILE\.gemini\config\skills\reverse-engineer-anything" $dest
```

---

## 3. Installed Stack — What to Use and When

Instead of invoking plugins at random, map each tool to a phase of your workflow (versions reflect `agy plugin list`).

### A. Discovery, Architecture & Planning
| Tool | Version / Components | Bundle | Best Used For |
| :--- | :--- | :--- | :--- |
| `superpowers` | `7.0.2-agy.a9b6a98c` (15 skills, 1 hook) | `superpowers` | Brainstorming before coding, implementation plans, subagent-driven execution, systematic debugging, TDD, verification before completion. |
| `mattpocock-skills` | `1.3.2` (27 skills) | `mattpocock` | Stress-testing ideas (`grill-me`), turning specs into tickets (`to-spec`, `to-tickets`), domain modeling, rapid prototypes, agent docs. |
| `graphify` | `1.0.0` (1 skill, 1 MCP, 1 hook) + `graphifyy` CLI | `review` | Turning codebases, docs, SQL schemas, and PDFs into a deterministic AST-backed knowledge graph without a vector store. |
| `understand-anything` (`KnowifyLab/Understand-Anything`) | `2.10.8` | `review` | Codebase comprehension and architectural walkthroughs for unfamiliar repos. |
| `archify` + `archify-pr` | Standalone global skills | Active | Interactive HTML diagrams (10 types) and visual PR/diff walkthroughs. |
| `diagram-design` (`cathrynlavery/diagram-design`) | `2.6.275` (8 skills) | `media` | Visual diagram creation and polished design layouts. |

### B. Engineering, Code Quality & Review
| Tool | Version / Components | Bundle | Best Used For |
| :--- | :--- | :--- | :--- |
| `agent-skills` | `0.6.19` (26 skills, 5 agents) | `review` | Production workflows + subagents: `code-reviewer`, `security-auditor`, `test-engineer`, `accessibility-auditor`, `web-performance-auditor`. |
| `ecc` | `2.2.3` (328 skills, 23 rules) | `ecc` *(solo)* | Broad language/framework patterns (Python, Go, Rust, TS, Django, Postgres, Docker, K8s, Playwright). Exceeds 20k budget alone—use selectively. |
| `ponytail` | `5.4.0` (7 skills) | `superpowers` | Anti-overengineering mindset: reuse existing code, stdlib, and platform features first. |
| `andrej-karpathy-skills` (`multica-ai/andrej-karpathy-skills`) | `1.0.0` (1 skill) | `superpowers` | Practical coding discipline and simplicity guardrails inspired by Andrej Karpathy. |
| `i-have-adhd` (`ayghri/i-have-adhd`) | `0.5.0` (1 skill) | `superpowers` | Clear, scannable, focus-friendly communication and step-by-step pacing. |
| `caveman` (`JuliusBrussee/caveman`) | `5.1.0` (23 skills, 1 agent) | `caveman` | Ultra-concise communication and token-saving response modes. |
| `gstack` (`garrytan/gstack`) | `1.0.1` (1 skill, 1 hook) | `gstack` *(solo)* | Garry Tan's engineering workflow pack. |
| `egm` (`google/elephant-goldfish-model`) | `0.1.1` (7 skills, 10 agents) | `spec` | Multi-perspective design/doc review using Elephant/Goldfish personas. |
| `cli-anything` (`HKUDS/CLI-Anything`) | 5 skills + `cli-hub 0.4.1` CLI | `cli-gen` | Turn software into agent-native CLIs (`cli-anything`, `list`, `refine`, `test`, `validate`) and install community harnesses via `cli-hub`. |
| `agy-fast` (`INK-Q/agy-fast`) | `0.4.0` (1 rule, 1 MCP, 1 hook) | `core` | Batched searches (`batch_search`), atomic multi-file edits + verify (`apply_edits`), symbol outlines/slices, concurrent checks (`run_checks`), `SessionStart` snapshot hook. |
| `context7` | `1.0.1` (1 skill, 1 MCP) | `core` | Lightweight live library documentation (~11 lazy MCP tokens). |
| `gdocs` / `gdrive` | `0.0.11` / `0.0.13` (1 skill each) | `core` | Working directly with Google Docs and Drive files. |

### C. Frontend, UI/UX & Design Craft
| Tool | Version / Components | Bundle | Best Used For |
| :--- | :--- | :--- | :--- |
| `impeccable` | `4.13.16` (1 skill) | `core` | Steering UI quality (`polish`, `bolder`, `critique`, `audit`) and catching generic "AI slop" before shipping. |
| `chrome-devtools-plugin` | `1.14.0` (7 skills) | `web-ui` | Live browser debugging, DOM inspection, accessibility/perf checks. |
| `modern-web-guidance-plugin` | `1.0.5` (2 skills) | `web-ui` | Native dialogs, popovers, View Transitions, and modern CSS/HTML primitives. |
| `unslop` (`heydamir/unslop`) | 1 skill | `web-ui` | Turning vibecoded React/Tailwind/HTML UIs into cohesive, characterful designs. |
| `ui-ux-pro-max` | `2.15.0` (7 skills) | `ui-alt` | Design systems, palettes, font pairings, banners, HTML/Chart.js slide decks. |
| `open-design` (`nexu-io/open-design`) | `1.0.0` (1 MCP) | `ui-alt` | Local-first AI design workspace via `od mcp --daemon-url http://127.0.0.1:7456` when the daemon is running. |
| `emil` (`emilkowalski/skills`) | `1.0.0` (23 skills) | `ui-alt` | UI animation craft, micro-interactions, and frontend design engineering. |
| `design-taste-frontend` (`taste-skill`) | Standalone skill | Paused (`skills.json`) | Art-directed landing pages and browser-verified polish. *(Automated scanners flagged indirect prompt-injection risk on untrusted external URLs.)* |

### D. Reverse Engineering & Runtime Inspection
| Tool | Type / Status | Best Used For |
| :--- | :--- | :--- |
| **REA** (`rea-agents@6.7.0`) | Global MCP (`rea`, toggle via `agy mcp`) + standalone skill `reverse-engineer-anything` (move to RE workspace) | Electron `.asar`/JS bundles, ZIP/APK/IPA/MSIX, .NET assemblies, HAR/SAZ captures, live browser runtime. *(Only runs native engines installed on your OS; Hopper has no Windows build, and firmware/EVM/WASM need Linux x64. Run untrusted targets in an isolated VM/container.)* |

### E. Video & Media Production
| Tool | Version / Components | Bundle / State | Best Used For |
| :--- | :--- | :--- | :--- |
| `hyperframes` (`heygen-com/hyperframes`) | `0.10.49` (9 skills) | `media` | HTML-to-MP4 authoring, Remotion conversion, frame-accurate video analysis, slideshows. |
| `remotion-best-practices` | Standalone skill (13 sub-skills) | Paused (`skills.json`) | Programmatic React video creation, captions, maps, rendering. |
| `video-use` | Standalone skill + Python helpers | Paused (`skills.json`) | Conversational editing of real footage (transcription, cuts, grading, subtitle burn-in). |

### F. Research, Web Access & Cross-Session Memory
| Tool | Version / Components | Bundle / State | Best Used For |
| :--- | :--- | :--- | :--- |
| `browse` | `0.3.0-agy.cf6ff9a7` (1 skill) | `core` | Lightweight page fetching / browsing. |
| `agent-reach` | Standalone skill + `agent-reach 1.6.2` CLI | Active | Read-only extraction across YouTube transcripts, X, Reddit, Bilibili, Xiaohongshu, GitHub, V2EX. |
| `last30days-skill` | `5.0.1` (1 skill) | `growth` | Researching topics across the last 30 days of Reddit, X, YouTube, TikTok, HN, Polymarket. |
| `claude-mem` | `17.13.0` | `mem` | Cross-session context capture / memory compression *(optional local worker wiring)*. |
| `mineru` (`opendatalab/MinerU`) | Standalone skill | Active | PDF, image, and office document OCR, formula/table extraction, and citation locators. |
| `googleworkspace/cli` (`gws-*`, `persona-*`, `recipe-*`) | Standalone skill pack (~95 skills) | Active *(watch 20k budget)* | Google Workspace CLI automation across Gmail, Drive, Docs, Sheets, Slides, Calendar, and Chat. |

### G. Writing, Growth, Social & Career Ops
| Tool | Version / Components | Bundle | Best Used For |
| :--- | :--- | :--- | :--- |
| `humanizer` | `5.0.0` (1 skill) | `growth` | Removing telltale AI phrasing from prose, docs, blogs, and emails. |
| `marketing-skills` | `2.14.63` (53 skills) | `growth` | Copywriting, SEO audits, CRO, pricing, onboarding, launches, growth loops. |
| `instagram-agent` | `1.0.0` (13 skills) | `growth` | Account audits, viral research, Reels hooks, carousels, captions, DMs. |
| `career-ops` | `1.41.0` (2 hooks) + `@santifer/career-ops` CLI | `career` | Job-board scans, 1–5 CV scoring, ATS resumes/cover letters, interview prep, tracking. |

### H. Domain & Marketplace Packs (Disabled by Default)
| Bundle | Plugins (Exact `agy` IDs & Counts) |
| :--- | :--- |
| `robotics` | `robotics-overview` (`0.2.0`, 2), `robotics-hardware-design` (`0.2.0`, 2), `robotics-planning-and-control` (`0.2.0`, 13 + 1 rule), `robotics-simulation` (`0.2.0`, 17 + 2 rules), `human-robot-interaction` (`0.2.0`, 1) |
| `flutter` | `flutter` (`1.0.9`, 25 + 1 agent + 2 rules + 1 MCP), `android-cli-plugin` (`1.0.16625370`, 3) |
| `google-dev` | `gemini-api` (`2.13.0`, 5 + 1 MCP), `google-developer-knowledge` (`1.0.5`, 1 + 1 MCP), `google-antigravity-sdk` (`0.0.9`, 1), `google_maps_platform` (`1.0.0`, 1) |
| `science` | `science-overview` (`1.0.2`, 1), `scientific-literature` (`1.1.0`, 19 + 2 MCP), `genomics` (`1.1.0`, 18), `structural-biology` (`1.3.0`, 18 + 1 rule + 1 MCP), `chemistry` (`1.0.3`, 14) |
| `sci-pack` *(Solo only)* | `scientific-agent-skills` (`2.72.0`, 177 skills — `K-Dense-AI/scientific-agent-skills`) |
| `gcp-data` | `data-agent-kit-plugin` (`1.4.0`, 44 + 15 MCP + 2 hooks) |
| `web-cloud` | `cloudflare` (`1.0.4-agy.b60dbb07`, 24 + 2 rules + 1 MCP), `vercel-plugin` (`0.57.0-agy.1246ba50`, 40 + 3 agents + 1 MCP), `netlify` (`1.9.1`, 16 + 1 MCP), `firebase` (`1.0.3-agy.d2375b50`, 13 + 1 agent + 1 rule), `supabase` (`0.1.17-agy.a224d9f1`, 2 + 1 MCP), `railway` (`1.7.0`, 1 + 1 MCP) |
| `ops` | `dynatrace` (`10.0.0-agy.98ce5be2`, 38 + 1 rule + 1 MCP), `linear` (`1.0.0-agy.4dbbe23f`, 1 MCP), `stripe` (`0.0.2`, 1 MCP), `zapier` (`1.2.0-agy.8889deaf`, 4 + 2 rules + 1 MCP), `atlassian-twg-cli` (`1.0.14`, 1) |
| `notes` | `obsidian` (`1.2.3`, 7 skills — `defuddle`, `json-canvas`, `knap`, `obsidian-bases`, `obsidian-cli`, `obsidian-headless`, `obsidian-markdown`) |

### I. Multi-Agent & Recursive Harness Orchestration
| Tool | Runtime | Best Used For |
| :--- | :--- | :--- |
| `paperclipai` (`paperclipai` / `pc`) | Windows global CLI | Self-hosted agent org chart & control plane coordinating multiple runtimes (Antigravity, Claude Code, Codex, OpenCode, Cursor). |
| `harness2` (`google-research/harness2`) | WSL Ubuntu (`~/harness2/.venv`) | Recursive agent harnessing (Propose–Probe–Compose) over OpenCode or Codex executors on `JobBench`, `LAB`, and `WorkBuddy-Bench`. |

### J. Standalone Apps & Local LLM Routers (Reference Only)
Not Antigravity skills—documented for reference without local installation:
- **[THU-MAIC/OpenMAIC](https://github.com/THU-MAIC/OpenMAIC)** — Open Multi-Agent Interactive Classroom web app.
- **[magnitudedev/magnitude](https://github.com/magnitudedev/magnitude)** — Local inference engine spreading models across GPU, RAM, and SSD.
- **[HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading)** — Standalone personal trading agent app.
- **[tashfeenahmed/freellmapi](https://github.com/tashfeenahmed/freellmapi)** — Free LLM API aggregator behind one OpenAI-compatible `/v1` endpoint.
- **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute)** — Multi-provider OpenAI-compatible router with quota-aware fallback, caching, and compression.

---

## 4. Orchestration Playbooks

### Playbook 1: Build a New Feature End-to-End
> **Bundle:** `agy-bundle on superpowers` + `agy-bundle on review` *(run `agy-bundle reset` when done)*

1. Align & design: Use `superpowers` (`brainstorming`)—or swap to `agy-bundle on mattpocock` (`grill-me`)—to pressure-test requirements before touching code.
2. Map the codebase: On unfamiliar repos, run `graphify` or `archify` to diagram the target subsystem.
3. Keep scope minimal: Invoke `ponytail` to check if the stdlib or existing modules already solve part of it.
4. Implement with guardrails: Use `superpowers` (`writing-plans` → `test-driven-development`). *(If you need `ecc` framework patterns, enable it solo for that session.)*
5. Multi-angle review: Delegate to `agent-skills` subagents (`code-reviewer`, `security-auditor`, `test-engineer`) and generate a visual PR walkthrough with `archify-pr`.

### Playbook 2: Frontend / Landing Page Polish
> **Bundle:** `agy-bundle on web-ui` *(optional: `agy-bundle on ui-alt`, or `agy plugin enable marketing-skills; agy plugin enable humanizer` for copy)*

1. Structure & layout: Build with `modern-web-guidance-plugin` (or `ui-ux-pro-max` tokens if using `ui-alt`).
2. Critique & refine: Run `impeccable` (core) and `unslop` to audit hierarchy, contrast, spacing, and eliminate generic AI styling.
3. Browser & a11y pass: Verify DOM/layout with `chrome-devtools-plugin` (or `agent-skills` `accessibility-auditor` / `web-performance-auditor`).
4. Copy pass: Optionally enable `marketing-skills` (`copywriting` / `cro`) + `humanizer`, then disable afterward.

### Playbook 3: Reverse-Engineer a Shipped App or Capture
> **Toggle:** Open your dedicated RE folder (with `reverse-engineer-anything` in `.agents\skills\`) and run `agy mcp enable rea` *(disable after with `agy mcp disable rea`)*

1. Verify `rea` appears connected under **Plugins → Installed → MCP Servers** or `/mcp` in CLI.
2. Give Antigravity a concrete local target (in a VM/container if untrusted):
   > *"Use REA to inspect `C:\path\to\resources\app.asar` and trace how authentication tokens are stored and refreshed."*
3. Pair with `archify` to turn REA's findings into an interactive architecture or sequence diagram.

### Playbook 4: Collaborative Design in OpenDesign
> **Bundle:** `agy-bundle on ui-alt` *(run `agy-bundle off ui-alt` when done)*

1. Start the local OpenDesign daemon on `http://127.0.0.1:7456` (from a local `nexu-io/open-design` clone via `corepack enable && pnpm install && pnpm tools-dev run web` with `od` on `PATH`, or via `deploy/docker-compose.yml`).
2. Use the `open-design` MCP server (`od mcp --daemon-url http://127.0.0.1:7456`) to iterate on prototypes, decks, dashboards, and visual assets, paired with `impeccable` for critique.

### Playbook 5: AI Job Search with Career-Ops
> **Bundle:** `agy-bundle on career` *(optionally `agy plugin enable humanizer`; reset when done)*

1. Create a dedicated job-search workspace:
   ```powershell
   career-ops init "$env:USERPROFILE\.gemini\antigravity\scratch\career-ops"
   ```
2. Open that folder in Antigravity and configure your CV, profile, and target roles.
3. Score roles 1–5, tailor ATS resumes/cover letters (pair with `humanizer`), and track applications locally.

### Playbook 6: Drive Harness² (WSL Ubuntu) from Antigravity
Harness² runs in WSL Ubuntu using its own OpenCode or Codex executor—it does not load Antigravity plugins directly:
- Run `harness2`, `harness2-judge`, and `harness2-report` in WSL Ubuntu from Antigravity, inspect `~/harness2/runs/`, and diagnose failures.
- Windows plugins are readable from WSL at `/mnt/c/Users/<you>/.gemini/config/plugins/<plugin>/skills/`. Copy only **2–5 domain-relevant `SKILL.md` folders** into your WSL OpenCode/Codex skill path instead of loading hundreds at once.

---

## 5. Managing Your Environment

### Plugin & MCP Lifecycle (`agy` CLI)
```powershell
# Inspect enabled plugins quickly (via agy-bundle) or view everything
agy-bundle status
agy plugin list

# Manage individual plugins
agy plugin install https://github.com/<owner>/<repo>
agy plugin validate https://github.com/<owner>/<repo>
agy plugin enable <name>
agy plugin disable <name>
agy plugin uninstall <name>

# Manage MCP servers (e.g., toggle REA on/off without uninstalling)
agy mcp list
agy mcp enable rea
agy mcp disable rea
```

### GitHub Star Organizer (`agy-stars`)
Manage starred AI skills/plugins without auto-installing random bookmarks using **[cheems721/agy-stars](https://github.com/cheems721/agy-stars)** (**v2.0.0**):

- **Desktop App (No Command Line):** Double-click `%USERPROFILE%\.gemini\config\agy-stars\AgyStars.bat` (or run `agy-stars ui`) to open the local **AgyStars** dashboard with 3 tabs:
  - **Stars & lists:** Read-only **Scan stars** loads your exact GitHub stars, existing GitHub Star Lists, star counts, language, and starred dates; filter by `All` / `Skills` / `Other`; preview `SKILL.md` / `README.md` inline; install, **Update \<N\> due**, uninstall, or run optional **Auto-group** (with dry-run preview).
  - **Plugins:** Search installed plugins, filter `Enabled only`, create/edit/delete custom bundles (**New bundle**), choose your own Core plugins (**Edit Core**), and run **Reset to Core**.
  - **Settings:** Bind an optional chat ID, set a docs repo path, toggle **Auto-reset to Core**, and manage the daily sync schedule.

```powershell
# One-time GitHub Star Lists permission (only needed to create/edit/auto-group lists)
gh auth refresh -s user

# Launch the local web dashboard (or double-click AgyStars.bat)
agy-stars ui

# CLI alternative: scan all stars, open checkbox picker for pending skills, and install picks
agy-stars inbox

# Open picker anytime (or include previously skipped skills)
agy-stars pick
agy-stars pick -IncludeSkipped

# Move skipped skills back into your inbox
agy-stars reopen

# Check counts, update approved repos, or schedule daily sync
agy-stars status
agy-stars sync -DryRun
agy-stars schedule -DailyAt "09:30"
```

### When Do You Need to Restart Antigravity?
- **Enabling/disabling an existing plugin:** Takes effect live (start a new conversation to see fresh token budgets).
- **Adding a new skill folder or editing `skills.json`:** Discovered on the next turn (or run `/skills reload` in CLI).
- **Adding/editing an MCP server (`mcp_config.json`) or changing Windows `PATH`:** Restart Antigravity so the language server spawns with the updated environment.

### Budget & Health Checks
- **Antigravity Desktop budget check:** Open **Settings → Conversations** (under **Not in Project**) and confirm:
  - **Other Customizations** is well below `20,000` tokens (target `< 30%` on `core`).
  - **0 excluded** Skills and **0 excluded** MCP Tools (especially confirm `agy-fast_fast` is not excluded).
- **Antigravity CLI budget check:** Run `/context`, `/skills`, and `/mcp`.

```powershell
# Audit skill counts per installed plugin
Get-ChildItem "$env:USERPROFILE\.gemini\config\plugins" -Directory -ErrorAction SilentlyContinue | ForEach-Object {
  $count = (Get-ChildItem "$($_.FullName)\skills" -Directory -ErrorAction SilentlyContinue).Count
  [PSCustomObject]@{ Plugin = $_.Name; Skills = $count }
} | Sort-Object Skills -Descending | Format-Table -AutoSize

# Tool health checks
npx rea-agents doctor --client antigravity
node "$env:USERPROFILE\.gemini\config\skills\archify\bin\archify.mjs" doctor
node "$env:USERPROFILE\.gemini\config\plugins\agy-fast\scripts\install.mjs" doctor
paperclipai --version
graphify --help
career-ops --help
agent-reach --help
cli-hub --version
```

In WSL Ubuntu (Harness² + JobBench):
```bash
cd ~/harness2
source .venv/bin/activate
harness2-check --bench jb
harness2 --bench jb --k 1 --mode parallel --max-tasks 1 --dry-run
```

---

## 6. Reproducing This Setup from Scratch

> After installing, run `agy-bundle reset` (Section 2) so newly installed plugins start paused except for `core`.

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
agy plugin install https://github.com/multica-ai/andrej-karpathy-skills
agy plugin install https://github.com/ayghri/i-have-adhd
agy plugin install https://github.com/K-Dense-AI/scientific-agent-skills
agy plugin install https://github.com/emilkowalski/skills
agy plugin install https://github.com/garrytan/gstack
agy plugin install https://github.com/cathrynlavery/diagram-design
agy plugin install https://github.com/JuliusBrussee/caveman
agy plugin install https://github.com/KnowifyLab/Understand-Anything
```
*(Official/partner Marketplace plugins such as `context7`, `browse`, `gdocs`, `gdrive`, `obsidian`, `egm`, `chrome-devtools-plugin`, `modern-web-guidance-plugin`, `robotics-*`, `flutter`, `android-cli-plugin`, `data-agent-kit-plugin`, `gemini-api`, `cloudflare`, `vercel-plugin`, `netlify`, `firebase`, `supabase`, `railway`, `dynatrace`, `linear`, `stripe`, `zapier`, `atlassian-twg-cli`, and the Science shelf are installed via **Plugins → Marketplace**.)*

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

# Remotion Best Practices skill
npx -y skills@latest add https://github.com/remotion-dev/remotion --skill remotion-best-practices --agent antigravity --global --copy --yes

# MinerU document/OCR parsing skill
npx -y skills@latest add https://github.com/opendatalab/MinerU --skill "*" --agent antigravity --global --copy --yes

# Google Workspace CLI skills (~95 skills — exclude unused ones in skills.json to protect the 20k budget)
npx -y skills@latest add https://github.com/googleworkspace/cli --skill "*" --agent antigravity --global --copy --yes

# agy-stars opt-in GitHub Star Organizer
git clone https://github.com/cheems721/agy-stars.git "$env:USERPROFILE\.gemini\antigravity\scratch\agy-stars"
& "$env:USERPROFILE\.gemini\antigravity\scratch\agy-stars\install.ps1"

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

## 7. Best Practices & Guardrails
- **Reset to `core` after every project:** Treat heavy plugins like tools you take out of a drawer (`agy-bundle on <bundle>` → work → `agy-bundle reset`).
- **Never commit secrets:** Keep `.env`, GCP credentials, API keys, and `mcp_config.json` tokens out of Git repositories.
- **Avoid duplicate installs:** Don't install the same repo via both `agy plugin install` and `npx skills add`.
- **Don't stack competing meta-harnesses:** Pick one planning framework (`superpowers`, `mattpocock`, or `egm`) and one UI critique pack (`impeccable` or `ui-ux-pro-max`) per session—and run `ecc` alone.
- **Scope context explicitly:** When seeding skills into Harness² or prompting Antigravity on large repos, name the exact skill or workflow you want.
- **Watch `skills.json` global excludes:** Put repo-specific standalone skills (like `reverse-engineer-anything`) in `<project>\.agents\skills\`, not in global `"exclude"`.

---

Licensed under the [MIT License](LICENSE).

Built with Google Antigravity.