# LLM-OVERVIEW — gaas
> Current compressed briefing. Updated 2026-09-13. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
GAAS (Gami As A Service) is an automated multi-sport analytics system that ingests historical and live game stat line data across professional sports leagues (NFL, NBA, MLB, F1, Champions League, NHL) to calculate statistical performance rarity scores and generate static report dashboards / site assets.

## Machine & Host Ownership
Configured for execution on host `homelab` as systemd unit `gaas` (managed in `homelab-yaml` under `homelab.project/v1`, lifecycle `development`, sync mode `homelab-native`). Deployable via `scripts/deploy_systemd.sh`. Public interface target is `gaas.zoheri.com` (hosted via root/GitHub Pages static assets).

## What is actually built
- **Core Orchestrator & Multi-Sport Engines (`src/`)**:
  - `gaas_unified.py`: Main entry point orchestrating collection and rarity scoring across leagues.
  - Sport-specific runners: `gaas.py` (NFL base), `gaas_multi_position.py` (NFL multi-position), `gaas_nba.py`, `gaas_mlb.py`, `gaas_f1.py`, `gaas_nhl.py`, `gaas_champions_league.py`.
  - Modules structured under `src/collectors/` (data acquisition wrappers) and `src/generators/` (HTML/JSON summary reporting).
- **Data Ingestion & Archives (`scripts/`, SQLite)**:
  - SQLite database storage at `data/archive/nfl_archive.db` storing positional stat tables (`qb_games`, `rb_games`, `wr_games`, `te_games`).
  - Downloads & Processors: `download_complete_nfl.py` (downloads nflfastR datasets 1999–2024), `download_all_nfl_positions.py`, `load_all_positions_archive.py`, `data_processor.py`, `corrected_data_processor.py`.
  - Data generators/samplers for missing/testing streams: `create_sample_f1_data.py`, `create_sample_mlb_data.py`, `create_sample_nba_data.py`.
- **Outputs & Web Interface (`results/`, root, `docs/`)**:
  - Static JSON outputs: `results/index.json`, `enhanced_index.json`, `enhanced_nfl_analysis.json`, `honest_final_interface.json`, `honest_overview.json`.
  - Sport summaries: Per-sport JSON and static HTML outputs in sport-specific directories (`nfl/`, `nba/`, `mlb/`, `f1/`, `champions_league/`, `nhl/`).
  - Web UI: Root `index.html` and `test_nba.html` serving client-side visualizations.
- **Testing & Infrastructure**:
  - Pytest suite in `tests/test_all_sports.py` and `tests/test_integration.py`.
  - System contract registered in `homelab.yaml`.

## Canonical entry points
- **Unified Pipeline Execution**: `python3 src/gaas_unified.py`
- **System Service Deployment**: `./scripts/deploy_systemd.sh`
- **Data Reprocessing**: `python3 scripts/corrected_data_processor.py`
- **NFL Data Harvesting**: `python3 scripts/download_complete_nfl.py`
- **Test Suite**: `pytest tests/`
