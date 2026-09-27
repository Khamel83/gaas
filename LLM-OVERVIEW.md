<!-- janitor:begin:overview -->
<!-- janitor:fingerprint:overview sha256=096d207d361e6bb6cff14a7dfce5c50175fac95ba8ea1c1269ed0379d7b02788 managed=f0959f1beb1155071a19ef2ecc1426375e6ae5a0760774fff4f6a6fb25b6f525 -->
# LLM-OVERVIEW — gaas
> Current compressed briefing. Updated 2026-09-25. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
GAAS (Gami As A Service) is a sports analytics platform designed to detect and catalog statistically rare individual and game performances across multiple professional leagues (NFL, NBA, MLB, F1, Champions League, NHL). It computes rarity metrics using position-specific statistical bucketing against historical game data and publishes static web dashboards, markdown summaries, and JSON datasets. The repository also includes peripheral analytics artifacts, such as a standalone Fan Misery Index model (`absolute_fan_misery.md`).

## Machine & Host Ownership
- **Repository Location**: Checked out locally at `/Volumes/2TB_SSD/GitHub/gaas` (remote: `Khamel83/gaas`).
- **Static Hosting & Domain**: Public static site is deployed to GitHub Pages via GitHub Actions (`.github/workflows/deploy-pages.yml`) on pushes to `main`, served on custom domain `gaas.zoheri.com` (CNAME `khamel83.github.io`).
- **Target Production Architecture**: Designed for deployment on an Oracle Cloud Free Tier ARM VM (Ubuntu, 4 ARM cores, 24GB RAM) with private/secure access over Tailscale HTTPS (`gaas.{tailnet}.ts.net`), running two SystemD services: `gaas.service` (pipeline daemon) and `gaas-web.service` (FastAPI web app).

## What is actually built
- **Core Status & Implementation Reality**:
  - While legacy planning documents (`CLAUDE.md`) report the project as PRD-only, functional scripts, SQLite datasets, and static pages exist.
  - **Verified Dataset (76,597 games covering 2018–2024)**:
    - **NFL**: 37,523 player-game rows (QB, RB, WR, TE), supplemented with manual historical benchmark figures.
    - **NBA**: 13,352 games with player-level box score metrics.
    - **MLB**: 23,328 games with hitting and pitching statistics.
    - **F1**: 2,394 race and qualifying entries (2018–2024).
    - **Champions League & NHL**: SQLite databases are empty; however, precomputed mock/sample reports exist in `docs/` and root sport directories with simulated 2025–2026 fixtures.
- **Known Critical Data Gaps**:
  - The archive currently lacks the planned multi-decade historical depth (NFL 1999–2017, NBA 2010–2017, MLB 1871–2017, F1 1950–2017, historical UCL/NHL). Consequently, rarity engine scores derived purely from the local SQLite databases are constrained to the 2018–2024 sample window.
- **Web & Distribution Layer**:
  - Static front-end dashboard (`index.html`, `index.json`) and sport-specific subdirectories (`nfl/`, `nba/`, `mlb/`, `f1/`, `champions_league/`, `nhl/`) consuming pre-generated JSON outputs.
  - `.nojekyll` configuration for direct GitHub Pages asset serving.
  - FastAPI backend (`src/web/app.py`) for local interactive development.

## Canonical entry points
- **Data Generation & Analysis**:
  - `python3 scripts/generate_nba_data.py`: Analyzes NBA data and generates JSON outputs.
  - `python3 scripts/generate_mlb_data.py`: Analyzes MLB hitting/pitching data.
  - `python3 scripts/realistic_implementation.py`: Runs enhanced NFL analysis cross-referenced with researched historical benchmarks.
  - `python src/gaas.py`: Planned/primary orchestrator pipeline.
- **Web Applications**:
  - `python src/web/app.py`: Local FastAPI web server (default: `http://localhost:8000`).
  - `index.html`: Entry point for static site hosting on GitHub Pages.
- **CI/CD & Deployment**:
  - `.github/workflows/deploy-pages.yml`: Automated deployment workflow publishing static assets to GitHub Pages.
- **Utility & Research Scripts**:
  - `scripts/init_databases.py`: Schema setup for SQLite archives.
  - `absolute_fan_misery.md`: Embedded Python/pandas script evaluating the Fan Misery Index.
<!-- janitor:end:overview -->
