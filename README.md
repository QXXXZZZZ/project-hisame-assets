# project-hisame-assets

Public crowdsourced live-stream capture repository for **不怜水Hisame** (`room_id = 1907445415`, `streamer_uid = 3707022289668908`).

This repository stores ONLY normalized, sealed capture bundles uploaded automatically by collector nodes via Pull Requests — **never** raw `raw_events.jsonl`, credentials, cookies, or tokens.

## Directory Layout

```text
captures/
  YYYY-MM/
    YYYYMMDD-HHMM/
      <recorder_id>/
        laplace_events.jsonl.gz
        online_series.jsonl.gz
        session_meta.json
```

## Repository Hardening (Required on GitHub)

Before accepting public PRs from forks, enable Branch Protection / Rulesets on `main`:

1. Require a pull request before merging (`main` cannot be pushed directly).
2. Require the status check **`validate`** (from [`.github/workflows/validate-pr.yml`](.github/workflows/validate-pr.yml), which uses `pull_request_target` on the pinned `base.sha` with `permissions: contents: read` so PRs cannot modify validator rules or inject shell arguments).
3. Require Code Owner review (create `.github/CODEOWNERS` owning `/.github/` and `/scripts/`).

## Contributing via Pull Request

1. Fork this repository (`https://github.com/TheKismetDevil/project-hisame-assets`).
2. Run the collector from the separate code repository (`https://github.com/TheKismetDevil/project-hisame`) with a unique `RECORDER_ID` (matching `^[a-z0-9][a-z0-9_-]{1,31}$`) and a Fine-grained PAT scoped to your fork/PRs (keep your PAT strictly in local gitignored `.env`).
3. Each completed stream opens a PR validated by `.github/workflows/validate-pr.yml`.
4. After manual review and merge, local archive updates pull automatically with `git pull --ff-only`.
