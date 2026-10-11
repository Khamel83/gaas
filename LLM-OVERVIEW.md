# LLM-OVERVIEW — gaas
> Current compressed briefing. Updated 2026-10-04. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is

GAAS (Gami As A Service) is a Python-based sports analytics pipeline that identifies statistically rare player performances across six professional sports leagues: NFL, NBA, MLB, NHL, F1, and UEFA Champions League. The system ingests historical game data, computes rarity scores against historical baselines, and generates static HTML/JSON reports deployed to GitHub Pages at `gaas.zoheri.com`.

The repository is primarily a data-processing and static-site-generation system — not a live service with a running daemon. It produces artifacts (HTML pages, JSON summaries) that are committed to the repo and served via GitHub Pages.

**Key documents** (all at repo root):
- `README.md` — project overview, live demo link, coverage stats
- `GAAS_PRD.md` — product requirements
- `DATA_ACQUISITION_REALITY.md` — honest assessment of data sourcing limitations
- `DATA_ISSUES.md` — known data validity problems
- `DATA_VALIDATION_PLAN.md` — validation strategy
- `DEPLOYMENT.md` — deployment instructions
- `CONTEXT.md` — project context
- `absolute_fan_misery.md` — synthesis document (added in commit `060bd8f`)
- `homelab.yaml` — Homelab project contract (added in commit `8a75ef7`)

## Machine & Host Ownership

No multi-host information is available from the status probe (disabled) or AGENTS.md (absent). The `homelab.yaml` declares a single production host `homelab` with a systemd unit `gaas` and `sync_mode: homelab-native`, but `managed_by: unknown` and `monitoring.state: standby`. The live site is served via GitHub Pages (commit `a006087` removed custom workflow in favor of built-in GitHub Pages deployment). No evidence of active multi-host orchestration.

## What is actually built

### Source modules (`src/`)

| Module | Purpose |
|---|---|
| `gaas.py` | Core GAAS engine / rarity scoring logic |
| `gaas_unified.py` | Unified orchestrator — runs all sports in one invocation; prints `SUMMARY` to stdout (verified by `tests/test_integration.py`) |
| `gaas_nba.py` | NBA collector + processor |
| `gaas_mlb.py` | MLB collector + processor |
| `gaas_nfl.py` | NFL collector + processor |
| `gaas_nhl.py` | NHL collector + processor |
| `gaas_f1.py` | F1 collector + processor |
| `gaas_champions_league.py` | Champions League collector + processor |
| `gaas_multi_position.py` | Multi-position NFL analysis (QB/RB/WR/TE) |
| `collectors/` | Sport-specific data collectors (e.g., `collectors/nfl_collector.py` with `NFLCollector` class) |
| `processors/` | Sport-specific rarity engines (e.g., `processors/nfl_rarity.py` with `NFLRarityEngine` class) |
| `generators/` | Report/HTML generation modules |

### Data pipeline

1. **Ingestion**: Sport-specific collectors fetch or generate game data. NFL uses `nflfastR` dataset (1999–2024) downloaded via `scripts/download_complete_nfl.py`. Sample data generators exist for F1, MLB, NBA (`scripts/create_sample_*.py`).
2. **Storage**: SQLite archive at `data/archive/nfl_archive.db` with per-position tables (`qb_games`, `rb_games`, `wr_games`, `te_games`). Columns include `game_id`, `player_id`, `player_name`, `position`, `team`, `opponent`, `game_date`, `season`, `week`, plus stat columns (`pass_yards`, `pass_td`, `interceptions`, `completions`, `attempts`, etc.) and bucket columns (`pass_yards_bucket`, `pass_td_bucket`, `interceptions_bucket`).
3. **Processing**: `scripts/data_processor.py` (`GAASDataProcessor`) and `scripts/corrected_data_processor.py` (`CorrectedGAASProcessor`) read from SQLite, compute rarity, and write to `results/`.
4. **Output**: JSON summaries and HTML pages written to sport-specific directories (`nfl/`, `nba/`, `mlb/`, `nhl/`, `f1/`, `champions_league/`) and `results/`.

### Output artifacts (committed to repo)

- `index.html` / `index.json` — top-level dashboard
- `nfl/` — `qb_all_time.json`, `qb_latest.html`, `qb_latest.json`, `qb_summary.json`, `rb_all_time.json`, `rb_latest.html`, `rb_latest.json`, `rb_summary.json`, `te_all_time.json`, `te_latest.html`
- `nba/` — `nba_detailed.json`, `nba_latest.html`, `nba_latest.json`, `nba_summary.json`
- `mlb/` — `mlb_detailed.json`, `mlb_latest.html`, `mlb_latest.json`, `mlb_summary.json`
- `nhl/` — `nhl_all_time.json`, `nhl_latest.json`, `nhl_performances.md`
- `f1/` — `f1_detailed.json`, `f1_latest.html`, `f1_summary.json`
- `champions_league/` — `champions_league_all_time.json`, `champions_league_latest.json`, `champions_league_performances.md`
- `results/` — `enhanced_index.json`, `enhanced_nfl_analysis.json`, `honest_final_interface.json`, `honest_overview.json`, plus per-sport subdirs
- `docs/` — mirrors of sport data dirs plus `COMPREHENSIVE_ROADMAP_SPEC.md`

### Scripts (`scripts/`)

| Script | Function |
|---|---|
| `data_processor.py` | `GAASDataProcessor` — reads SQLite archive, computes rarity, writes `results/` |
| `corrected_data_processor.py` | `CorrectedGAASProcessor` — same but with corrected column mappings for actual DB schema |
| `download_complete_nfl.py` | `CompleteNFLDownloader` — downloads full nflfastR 1999–2024 dataset |
| `download_all_nfl_positions.py` | Downloads all NFL position data |
| `download_game_stats.py` | Downloads game-level stats |
| `load_all_positions_archive.py` | Loads all NFL position data into SQLite archive using pandas |
| `create_sample_f1_data.py` | Generates sample F1 data |
| `create_sample_mlb_data.py` | Generates sample MLB data |
| `create_sample_nba_data.py` | Generates sample NBA data |
| `deploy_systemd.sh` | Deploys systemd unit for homelab |
| `data_validation/` | Data validation utilities |

### Tests (`tests/`)

- `test_integration.py` — `TestIntegration` class: runs `src/gaas_unified.py` via subprocess, asserts returncode 0 and `SUMMARY` in stdout; tests individual sport scripts
- `test_all_sports.py` — `TestAllSports` class: tests `NFLCollector.fetch_new_games('rb')` returns >0 games; tests `NFLRarityEngine('rb')` initialization; uses pytest `temp_dir` fixture

### Dependencies

- `requirements.txt` and `requirements-harvest.txt` at repo root
- Python packages: `pytest`, `requests`, `pandas`, `loguru`, `sqlite3` (stdlib), `json` (stdlib)

### Configuration

- `homelab.yaml` — Homelab project contract: `schema: homelab.project/v1`, `kind: service`, `lifecycle: development`, `owner: homelab`, production host `homelab`, systemd unit `gaas`, monitoring state `standby`, docs index `README.md`, operations doc `docs/OPERATIONS.md` (not present in tree)
- `.nojekyll` — bypasses Jekyll processing on GitHub Pages (commit `35802ff`)

### Known issues (from commit history and docs)

- Data validity issues documented in `DATA_ISSUES.md` and `DATA_ACQUISITION_REALITY.md`
- Commit `f893743` ("Honest GAAS with realistic data acquisition assessment") and `dcee585` ("Document critical data validity issues") indicate known data sourcing limitations
- `results/honest_final_interface.json` and `results/honest_overview.json` suggest a "honest" mode acknowledging data limitations
- `test_nba.html` at root — debug page for NBA data loading (commit `93c3baa`)

## Canonical entry points

| Entry point | Command | Purpose |
|---|---|---|
| Unified orchestrator | `python src/gaas_unified.py` | Runs all sports end-to-end; prints `SUMMARY` |
| NBA pipeline | `python src/gaas_nba.py` | NBA-only collection + processing |
| MLB pipeline | `python src/gaas_mlb.py` | MLB-only collection + processing |
| NFL pipeline | `python src/gaas_nfl.py` | NFL-only collection + processing |
| NHL pipeline | `python src/gaas_nhl.py` | NHL-only collection + processing |
| F1 pipeline | `python src/gaas_f1.py` | F1-only collection + processing |
| Champions League | `python src/gaas_champions_league.py` | CL-only collection + processing |
| Multi-position NFL | `python src/gaas_multi_position.py` | QB/RB/WR/TE combined analysis |
| Data processor | `python scripts/data_processor.py` | Re-process existing SQLite archive |
| Corrected processor | `python scripts/corrected_data_processor.py` | Process with corrected schema mappings |
| NFL download | `python scripts/download_complete_nfl.py` | Download full nflfastR dataset |
| Integration tests | `pytest tests/test_integration.py` | End-to-end orchestrator test |
| All-sports tests | `pytest tests/test_all_sports.py` | Per-sport collector/engine tests |
| Deployment | `bash scripts/deploy_systemd.sh` | Install systemd unit on homelab |
| Live site | `https://gaas.zoheri.com` | GitHub Pages deployment |

<!-- janitor:brief-provenance
{"body_sha256": "bdda63690d405449b2e9d183124f8490056f07a3e3eee36feb3279ed40a58284", "default_branch": "main", "generated_at": "2026-10-04T12:35:58+00:00", "input_dirty": false, "input_hashes": {"LLM-OVERVIEW.md": "f70f6d4379be7e64c702bc6a419cfb80c1e094b5c9adf1c714ff5f00b5e02012", "README.md": "0e5ac939bdbed7e161376fefc988a8fee5c3cba44909c7f94c6508a19041fdfc", "homelab.yaml": "975155882bbd432627c30d61b78795b1364d50f86861912473f530e0a1631d18", "scripts/corrected_data_processor.py": "9ab8a44df1017327beb03995a1d576dd4385169afccdf705ac90c57970d2175e", "scripts/data_processor.py": "b7595dc35265248df78e37291553c6a7f2076ee3405257c9da97b9d18a632cde", "scripts/download_complete_nfl.py": "c805d1330a12fdb2abdb7e6b33cbf775b19161a4c0275f6c0311b550a1bc99bb", "scripts/load_all_positions_archive.py": "33b9aed75f94ff484ef0c2b62b0ae6bc6995682c94d60eac4a0625d9802b83be", "tests/test_all_sports.py": "916124d85dda28d7eb94578b59700b1fae7bf006c379f641ffb0a12261168efd", "tests/test_integration.py": "8df72b0957edb327fe7bb6b3b88186576d6bd8b1bb74926e1cb73215ce0f8883"}, "lifecycle": "archived", "observed_default_branch_sha": "90e6dd47e438bf0730c3a10cfafc9c6282c683ea", "origin_repository": "Khamel83/gaas", "prompt_sha256": "8cebeec2de67cf4cdbc1312b972283ea56969aa614c296a63c8368b33120b142", "repository": "Khamel83/gaas", "repository_id": "R_kgDOQanOlg", "schema": "janitor.brief/v1", "source_observed_at": "2026-10-04T12:35:03+00:00", "source_sha": "8825b8a7e32294706a64030e3b2c9d3430cc284b", "source_status": "local_commit", "visibility": "public"}
-->
