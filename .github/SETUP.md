# GitHub Profile Automation

The profile is a text-first professional introduction with a collapsed
**Outside of work** section. AniList supplies up to three currently watching
and reading titles; Spotify widgets, music fetching, and generated image banners
are no longer used.

## How it works

The `update-profile.yml` workflow runs every six hours, on pushes to `main` or
`master` that change more than generated files, or by manual dispatch. Pull
requests also run the read-only `update-profile` validation job, including
Dependabot PRs. Dependencies install from the committed root `uv.lock` with
`uv sync --locked` and Python 3.13.

After validation, `publish-profile` runs only on the default branch. It fetches
AniList data, generates `README.md`, and opens or updates one PR from
`automation/profile-update`. Only `README.md` and `data/anilist.json` are
committed. The workflow requests squash auto-merge for that PR, pinned to the
generated head commit. It refuses auto-merge if any other file is included.
Required checks and reviews still apply; there is no admin bypass or direct
push to the default branch. Generated-only merges do not trigger another refresh.

- `.github/scripts/fetch_anilist.py` queries AniList's public GraphQL API and
  writes `data/anilist.json`.
- `.github/scripts/generate_readme.py` owns the introduction and interests layout.
  Edit this template, not just the generated README, to preserve changes across
  automated updates.
- `.github/scripts/test_generate_readme.py` tests generation from cached and
  missing data.

## Configuration

- Set `ANILIST_USERNAME` to your AniList username. AniList needs no API key.
- Set `PROFILE_UPDATE_TOKEN` to a fine-grained personal access token limited to
  this repository, with **Contents: read/write** and **Pull requests: read/write**.
  Store the value in GitHub Actions secrets, not in a file or commit. The token's
  owner needs permission to create PRs and enable auto-merge. No branch-protection
  bypass permission is needed.
- Enable **Allow auto-merge** in repository settings and keep branch protection
  enabled. Configure `update-profile` as a required check if validation must block
  merging. Any required approval must still come from an eligible reviewer.

The publisher deliberately requires `PROFILE_UPDATE_TOKEN` rather than falling
back to `GITHUB_TOKEN`: workflow-created PRs using `GITHUB_TOKEN` do not run PR
checks unattended. GitHub can suppress those runs or require manual approval.
The separate token lets required PR checks start normally. PR validation never
receives this secret or AniList credentials, and its `GITHUB_TOKEN` is read-only.

Existing Spotify secrets are unused and can be removed from repository settings.

## Dependency updates

`pyproject.toml` and `uv.lock` live at the repository root. The scripts stay in
`.github/scripts`; uv discovers the root project when run from that directory.
Keeping uv manifests outside `.github/` avoids GitHub's rejection of Dependabot
PRs as `dependency_file_not_supported` / “invalid or unauthorized changes” after
successful resolution. See [the upstream report](https://github.com/dependabot/dependabot-core/issues/15721).

`.github/dependabot.yml` points uv at `/` and keeps security updates enabled
without adding routine version-update PRs. Dependabot PRs get validation but
are not automatically merged by the profile publisher.

## Local development

Run these commands from `.github/scripts`:

```bash
uv sync --locked --python 3.13
uv run --locked ruff check .
uv run --locked python -m unittest discover -v
uv run --locked python generate_readme.py
```

To refresh the AniList cache, set `ANILIST_USERNAME` and run:

```bash
uv run --locked python fetch_anilist.py
```

The fetcher excludes unreleased anime, prioritizes releasing anime, and excludes
manga tagged Ecchi. The cache keeps up to five titles per list; the profile shows
the first three. Missing credentials or fetch failures preserve the existing
cache. Missing or invalid cache files render “Nothing currently.” for both lists.

Use the Actions logs to inspect fetch failures; the AniList fetcher currently logs
errors without failing the workflow.
