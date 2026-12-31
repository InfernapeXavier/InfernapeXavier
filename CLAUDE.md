# CLAUDE.md

## Repository purpose

This is the GitHub profile repository for InfernapeXavier/InfernapeXavier.
`README.md` is generated: it contains a professional introduction and a collapsed
**Outside of work** section with AniList watching and reading lists.

## Architecture

- `.github/workflows/update-profile.yml` runs every six hours, on pushes to
  main/master except generated-only changes, or by manual dispatch. Pull requests
  run read-only validation. Only default-branch runs publish a generated profile
  PR and enable normal squash auto-merge; branch protection stays in force.
- `pyproject.toml` and `uv.lock` live at the root so Dependabot can update them
  outside `.github/`. Keep scripts in `.github/scripts`; uv finds the root project.
- `.github/scripts/fetch_anilist.py` queries AniList's public GraphQL API and
  saves `data/anilist.json`. It excludes unreleased anime, prioritizes releasing
  anime, and excludes manga tagged Ecchi. The cache keeps up to five titles per list.
- `.github/scripts/generate_readme.py` owns the profile copy and layout. It shows
  up to three titles per list, with fallbacks when cached data is unavailable.
- `.github/scripts/test_generate_readme.py` covers README generation.

Spotify and Carbonara integrations have been retired. Publishing uses
`ANILIST_USERNAME` and the built-in `GITHUB_TOKEN`, with no personal token.
`.github/CODEOWNERS` exempts only root `README.md` and `data/anilist.json`.
Merge it before enabling required code-owner reviews with zero blanket approvals;
see `.github/SETUP.md` for activation order and Dependabot behavior.

## Development

Run from `.github/scripts`:

```bash
uv sync --locked --python 3.13
uv run --locked ruff check .
uv run --locked ruff format .
uv run --locked python -m unittest discover -v
uv run --locked python generate_readme.py
```

To fetch current data, set `ANILIST_USERNAME` and run
`uv run --locked python fetch_anilist.py`. Fetch failures are logged and preserve the cache;
they do not currently fail the workflow.

Edit the generator rather than only the README so automated runs preserve the
layout. Generated updates use only `README.md` and `data/anilist.json` on
`automation/profile-update`. The workflow never auto-merges Dependabot or code PRs.
