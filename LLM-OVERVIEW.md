# LLM-OVERVIEW — gaas
> Current compressed briefing. Updated 2026-09-27. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
GAAS (Gami As A Service) is an automated sports analytics pipeline and static distribution system that identifies statistically rare single-game performances ("scorigami"-style statistical rarity calculations) across professional sports. Historical and recent box scores are processed, bucketed, scored for rarity, and serialized to JSON and HTML files served via GitHub Pages (`gaas.zoheri.com`) and tracked under Homelab. Active data ingestion focuses on NFL (via nflfastR historical archives across QB, RB, WR, TE positions), NBA, and MLB, with scaffolding and sample pipelines present for F1, NHL, and UEFA Champions League.

## Machine & Host Ownership
Configured in `homelab.yaml`:
- **Production Host**: `homelab` (service unit: `gaas`, lifecycle: `development`, kind: `service`, owner: `homelab`).
- **Runtime Management**: Managed via `sync_mode: homelab-native` (manager designated as `unknown`), reporting health checks and observations to `homelab-api` (`homelab-api:/observations`).
- **Web Distribution**: Static frontend deployed directly from the repository root to GitHub Pages (`gaas.zoheri.com`, utilizing `.nojekyll`).
- There is no additional multi-host clustering or remote worker topology defined in the configuration files or status probes.

## What is actually built
- **Data Storage & Historical Archives**:
  - `data/archive/nfl_archive.db`: SQLite database storing historical player-game performance records. Contains position-specific tables created via `scripts/load_all_positions_archive.py` (`qb_games`, `rb_games`, `wr_games`, `te_games`) storing player IDs, names, game contexts (season, week, opponent), box score statistics (`pass_yards`, `pass_td`, `interceptions`, `completions`, `attempts`), and bucket classifications (`pass_yards_bucket`, `pass_td_bucket`, etc.).
  - `data/raw_nfl_data/`: Local storage directory targeted by `scripts/download_complete_nfl.py` for raw nflfastR zip archives spanning 1999–2024.
- **Harvesting & Processing Pipeline (`scripts/` & `src/`)**:
  - **Collectors & Processors**: `src/collectors/nfl_collector.py` (`NFLCollector`) and `processors/nfl_rarity.py` (`NFLRarityEngine`) implement position-level rarity calculation.
  - **Unified Pipeline Orchestrator**: `src/gaas_unified.py` orchestrates end-to-end data collection, calculations, and summaries across configured sports.
  - **Sport-Specific Engines**: `src/gaas.py`, `src/gaas_nba.py`, `src/gaas_mlb.py`, `src/gaas_f1.py`, `src/gaas_nhl.py`, `src/gaas_champions_league.py`, and `src/gaas_multi_position.py`.
  - **Batch Data Processors**: `scripts/data_processor.py` and `scripts/corrected_data_processor.py` connect to `nfl_archive.db`, process position stats into rarity distributions, and output structured JSON.
  - **Sample Data Generators**: `scripts/create_sample_nba_data.py`, `scripts/create_sample_mlb_data.py`, `scripts/create_sample_f1_data.py`.
- **Static Artifacts & Public Datasets**:
  - Root JSON feeds and summaries: `index.json`, `validation_results.json`.
  - Sport output directories:
    - `nfl/`: Positional summary and all-time records (`qb_all_time.json`, `qb_latest.json`, `qb_summary.json`, `rb_*`, `te_*`).
    - `nba/`: `nba_detailed.json`, `nba_latest.json`, `nba_summary.json`.
    - `mlb/`: `mlb_detailed.json`, `mlb_latest.json`, `mlb_summary.json`.
    - `f1/`: `f1_detailed.json`, `f1_summary.json`.
    - `champions_league/` & `nhl/`: All-time and latest JSON records with markdown summaries.
  - `results/`: Intermediate pipeline output directory containing `index.json`, `enhanced_index.json`, `enhanced_nfl_analysis.json`, `honest_overview.json`, and sport-specific subdirectories.
- **Frontend & Web Delivery**:
  - Web root: `index.html` (main landing page for `gaas.zoheri.com`), `test_nba.html`.
  - Position/sport web dashboards: `nfl/qb_latest.html`, `nfl/rb_latest.html`, `nfl/te_latest.html`, `nba/nba_latest.html`, `mlb/mlb_latest.html`, `f1/f1_latest.html`, and `docs/index.html`.
- **Service & Deployment**:
  - `scripts/deploy_systemd.sh`: Deployment script for hosting GAAS as a systemd service unit on the homelab host.
  - Dependencies defined in `requirements.txt` and `requirements-harvest.txt` (`pandas`, `loguru`, `requests`, `pytest`).
- **Test Suite**:
  - `tests/test_integration.py`: Validates end-to-end execution of `src/gaas_unified.py` and individual sport modules.
  - `tests/test_all_sports.py`: Tests `NFLCollector` and `NFLRarityEngine` data generation and bucket scoring workflows.

## Canonical entry points
- **Full Pipeline Run**: `python3 src/gaas_unified.py`
- **Individual Sport Pipelines**:
  - `python3 src/gaas_nba.py`
  - `python3 src/gaas_mlb.py`
  - `python3 src/gaas_f1.py`
  - `python3 src/gaas_nhl.py`
  - `python3 src/gaas_champions_league.py`
  - `python3 src/gaas_multi_position.py`
- **NFL Ingestion & Database Operations**:
  - Download historical data: `python3 scripts/download_complete_nfl.py`
  - Ingest into SQLite: `python3 scripts/load_all_positions_archive.py`
  - Calculate rarity metrics: `python3 scripts/corrected_data_processor.py` (or `python3 scripts/data_processor.py`)
- **Automated Tests**:
  - Run full test suite: `pytest`
  - Integration suite: `pytest tests/test_integration.py`
  - Sport engine tests: `pytest tests/test_all_sports.py`
- **Host Deployment**:
  - Systemd installer: `bash scripts/deploy_systemd.sh`
