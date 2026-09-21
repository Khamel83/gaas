# LLM-OVERVIEW — gaas
> Current compressed briefing. Updated 2026-09-19. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
**GAAS (Gami As A Service)** is a multi-sport statistical rarity detection engine and static reporting platform. It ingests historical and current game records across professional sports leagues (NFL, NBA, MLB, Formula 1, NHL, and UEFA Champions League), detects statistical outlier performances ("scorigami"-style rarity scoring) through position-specific frequency bucketing, and exports analysis as static JSON feeds and dashboard HTML interfaces deployed to GitHub Pages (`https://gaas.zoheri.com`). Operational lifecycle and service definitions are tracked via the homelab contract schema (`homelab.yaml`).

## Machine & Host Ownership
According to `homelab.yaml` (`homelab.project/v1`), production runtime is assigned to host `homelab` running as a systemd service unit (`gaas`) with sync mode `homelab-native` and telemetry exported to event sink `homelab-api:/observations`. Live status probe execution is currently disabled (`JANITOR_RUN_STATUS_PROBE=0`). Client-facing presentation is hosted statically on GitHub Pages.

## What is actually built
- **Core Orchestration & Sports Modules (`src/`)**:
  - `src/gaas_unified.py`: Central orchestration runner executing multi-sport data collection, rarity computation, and static export.
  - Sport-specific runners: `src/gaas.py`, `src/gaas_multi_position.py` (NFL multi-position analysis), `src/gaas_nba.py`, `src/gaas_mlb.py`, `src/gaas_f1.py`, `src/gaas_nhl.py`, and `src/gaas_champions_league.py`.
  - Component packages:
    - `collectors/`: Data ingestion modules, including `NFLCollector` (`collectors/nfl_collector.py`) providing `fetch_new_games()` for positional rosters.
    - `processors/`: Statistical evaluation engines, including `NFLRarityEngine` (`processors/nfl_rarity.py`) performing frequency and bucket rarity computations.
    - `generators/`: Report and markup generation routines.
- **Data Ingestion, Database & Processing Pipeline (`scripts/`, `data/`)**:
  - Raw data acquisition: `scripts/download_complete_nfl.py` (downloads historical nflfastR 1999–2024 dataset into `data/raw_nfl_data/`), `scripts/download_all_nfl_positions.py`, and `scripts/download_game_stats.py`.
  - SQLite storage schema: `scripts/load_all_positions_archive.py` creates and manages position tables inside `data/archive/nfl_archive.db`:
    - `qb_games` schema: `game_id TEXT`, `player_id TEXT`, `player_name TEXT`, `position TEXT`, `team TEXT`, `opponent TEXT`, `game_date TEXT`, `season INTEGER`, `week INTEGER`, `pass_yards INTEGER`, `pass_td INTEGER`, `interceptions INTEGER`, `completions INTEGER`, `attempts INTEGER`, `pass_yards_bucket TEXT`, `pass_td_bucket TEXT`, `interceptions_bucket TEXT`.
    - `rb_games`, `wr_games`, `te_games`: Analogous position-specific metric schemas.
  - Statistical calculation scripts: `scripts/corrected_data_processor.py` (`CorrectedGAASProcessor`) and `scripts/data_processor.py` (`GAASDataProcessor`) query `nfl_archive.db` to calculate bucket frequencies and output structured JSON summaries.
  - Sample dataset generators: `scripts/create_sample_f1_data.py`, `scripts/create_sample_mlb_data.py`, and `scripts/create_sample_nba_data.py`.
  - Quality verification: `scripts/data_validation/` and output artifact `validation_results.json`.
- **Static Feeds & Frontend Presentation Endpoints (`results/`, `docs/`, sport directories)**:
  - Positional and league JSON data files:
    - NFL: `nfl/qb_all_time.json`, `nfl/qb_latest.json`, `nfl/qb_summary.json`, `nfl/rb_all_time.json`, `nfl/rb_latest.json`, `nfl/rb_summary.json`, `nfl/te_all_time.json`.
    - NBA: `nba/nba_detailed.json`, `nba/nba_latest.json`, `nba/nba_summary.json`.
    - MLB: `mlb/mlb_detailed.json`, `mlb/mlb_latest.json`, `mlb/mlb_summary.json`.
    - Motorsport & Hockey/Soccer: `f1/f1_detailed.json`, `f1/f1_summary.json`, `nhl/nhl_all_time.json`, `nhl/nhl_latest.json`, `champions_league/champions_league_all_time.json`, `champions_league/champions_league_latest.json`.
    - Index & composite feeds: `index.json`, `results/index.json`, `results/enhanced_index.json`, `results/enhanced_nfl_analysis.json`, `results/honest_final_interface.json`, `results/honest_overview.json`.
  - Frontend interfaces: Static dashboards (`index.html`, `test_nba.html`, `.nojekyll`, `f1/f1_latest.html`, `mlb/mlb_latest.html`, `nba/nba_latest.html`, `nfl/qb_latest.html`, `nfl/rb_latest.html`, `nfl/te_latest.html`), mirrored under `docs/` for GitHub Pages delivery.
- **Analytical Syntheses & Documentation**:
  - `absolute_fan_misery.md`: Mathematical synthesis establishing the Absolute Fan Misery Index across team records and statistical outliers.
  - Architectural & validation documentation: `DATA_ACQUISITION_REALITY.md`, `DATA_ISSUES.md`, `DATA_VALIDATION_PLAN.md`, `DEPLOYMENT.md`, `GAAS_PRD.md`, and `docs/COMPREHENSIVE_ROADMAP_SPEC.md`.
- **Service Configuration & Infrastructure**:
  - `homelab.yaml`: Declares `schema: homelab.project/v1`, `id: gaas`, `kind: service`, `lifecycle: development`, `owner: homelab`, `monitoring.state: standby`, and `secrets.broker_consumer: gaas`.
  - `scripts/deploy_systemd.sh`: Automation script installing and configuring the `gaas` systemd unit on host `homelab`.
  - Python dependency declarations: `requirements.txt` and `requirements-harvest.txt`.
- **Test Infrastructure (`tests/`)**:
  - `tests/test_integration.py` (`TestIntegration`): Full-system subprocess test running `src/gaas_unified.py` and validating individual sport execution scripts.
  - `tests/test_all_sports.py` (`TestAllSports`): Unit and pipeline test suite validating collectors (`NFLCollector`) and scoring processors (`NFLRarityEngine`) using temporary workspace fixtures.

## Canonical entry points
- `src/gaas_unified.py`: Main orchestrator executing the full end-to-end harvest, rarity processing, and static export lifecycle across all sports.
- `src/gaas_nba.py`, `src/gaas_mlb.py`, `src/gaas_f1.py`, `src/gaas_nhl.py`, `src/gaas_champions_league.py`, `src/gaas.py`: Standalone CLI runners executing single-sport rarity pipelines.
- `scripts/download_complete_nfl.py`: ETL tool downloading the historical 1999–2024 nflfastR dataset into `data/raw_nfl_data/`.
- `scripts/load_all_positions_archive.py`: Database initializer constructing SQLite position tables in `data/archive/nfl_archive.db`.
- `scripts/corrected_data_processor.py`: Processing script calculating positional rarity distributions directly against `data/archive/nfl_archive.db`.
- `scripts/deploy_systemd.sh`: Host deployment utility deploying the `gaas` service unit onto production host `homelab`.
- `pytest tests/`: Primary test invocation executing integration (`tests/test_integration.py`) and unit/collector test suites (`tests/test_all_sports.py`).
- `index.html` (or `docs/index.html`): Static web interface root served via GitHub Pages at `https://gaas.zoheri.com`.
