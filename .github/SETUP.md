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
AniList data, generates `README.md`, reruns validation, and opens or updates one
PR from `automation/profile-update` using the built-in `GITHUB_TOKEN`. Only
`README.md` and `data/anilist.json` are committed. The workflow requests squash
auto-merge for that PR, pinned to the generated head commit. It refuses auto-merge
unless the PR belongs to `github-actions[bot]`, comes from the expected branch in
this repository, targets the default branch, and changes only those two files.
Required checks and reviews still apply; there is no admin bypass or direct push
to the default branch. Generated-only merges do not trigger another refresh.

- `.github/scripts/fetch_anilist.py` queries AniList's public GraphQL API and
  writes `data/anilist.json`.
- `.github/scripts/generate_readme.py` owns the introduction and interests layout.
  Edit this template, not just the generated README, to preserve changes across
  automated updates.
- `.github/scripts/test_generate_readme.py` tests generation from cached and
  missing data.

## Configuration

- Set `ANILIST_USERNAME` to your AniList username. AniList needs no API key.
- Enable **Allow GitHub Actions to create and approve pull requests** under
  **Settings → Actions → General → Workflow permissions**. The workflow does not
  submit approvals. Keep the default token permission read-only; only the
  default-branch publisher requests Contents and Pull requests write permissions.
- Enable **Allow auto-merge** in repository settings.

No personal token or GitHub App key is needed. PR validation has a read-only
token and receives no AniList secret. The publishing token expires with its job.

### Review policy for generated-file exceptions

`.github/CODEOWNERS` assigns every path to `@InfernapeXavier`, except the exact
root files `README.md` and `data/anilist.json`. Code, workflows, dependencies,
and CODEOWNERS itself remain owned. A mixed PR touching any owned file requires
code-owner approval. The two exceptions apply to all PR authors, but this
workflow only automatically merges its own generated PRs, never Dependabot or
other contributors' PRs. Owners still cannot approve their own PRs.

**Merge CODEOWNERS into the default branch before changing review protection.**
GitHub evaluates ownership using the base branch. Keep required PRs enabled,
enable **Require review from Code Owners**, and set the blanket required approval
count to **0**. Keep stale-approval dismissal, conversation resolution, and the
other existing protections unchanged. Do not add a bypass actor or disable
branch protection. Before enabling unattended publishing, verify that a
generated-file-only PR needs no review and a mixed/code PR still requires it.

The repository currently has no required status checks. Validation runs before
the publisher creates or updates a PR. GitHub requires manual approval for PR
workflows triggered by `GITHUB_TOKEN`; those extra PR runs are not a merge gate
under this policy. Adding required PR checks later can therefore pause automatic
updates. Do not mark unexecuted checks successful or bypass them to keep merging.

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
