# scripts

## Overview
`scripts` holds repository-level CI maintenance automation. Its sole non-test script, `ci-clear-rolling-cache.py`, coordinates GitHub Actions cache eviction for nightly cold builds (`cold-build` in `ci.yml`): it polls the active workflow run's jobs until the `gate / cache warm (...)` leg enters its `Post Setup` save step, deletes any rolling `-gate-crates-` cache entries on `refs/heads/main` created before the current run started (preventing two ~4.6 GB rolling caches from pushing total repository cache usage past GitHub's 10 GB eviction limit), and waits for the save step to complete.

## Interface
- [ci-clear-rolling-cache.py:main] CLI entry point reading `GITHUB_REPOSITORY`, `GITHUB_RUN_ID`, and `GITHUB_RUN_ATTEMPT`, polling GitHub Actions job/cache APIs via `gh api`, deleting prior `-gate-crates-` caches, and returning exit status `0`, `1`, or the failing `gh` return code
- [ci-clear-rolling-cache.py:REF] Constant `'refs/heads/main'` branch ref queried for Actions caches
- [ci-clear-rolling-cache.py:WARM_JOB] / [ci-clear-rolling-cache.py:SPLIT_WARM_JOB] / [ci-clear-rolling-cache.py:NEEDED_JOBS] / [ci-clear-rolling-cache.py:SELECT_JOB] Regexes and job name matching `gate / cache warm (...)`, `gate / cache warm <k>/<N> (...)`, `gate / select legs` / `gate / build (...)`, and `gate / select legs`
- [ci-clear-rolling-cache.py:ROLLING] / [ci-clear-rolling-cache.py:SAVE_STEP] Cache key substring `'-gate-crates-'` and step name `'Post Setup'`
- [ci-clear-rolling-cache.py:POLL_SECONDS] / [ci-clear-rolling-cache.py:PAGE_SIZE] / [ci-clear-rolling-cache.py:RERUN_GRACE_SECONDS] / [ci-clear-rolling-cache.py:START_SECONDS] / [ci-clear-rolling-cache.py:GIVE_UP_SECONDS] Polling (`20`s), API pagination (`100`), rerun grace (`300`s), start deadline (`10800`s), and save timeout (`9600`s) constants
- [ci-clear-rolling-cache.py:TOLERATED_FAILURES] / [ci-clear-rolling-cache.py:STOPPED] Tuple of `continue-on-error` step names (`'Trim the cache entry to this build'`) and terminal failure conclusions (`'failure'`, `'cancelled'`, `'timed_out'`)
- [ci-clear-rolling-cache.py:save_step] / [ci-clear-rolling-cache.py:saving] / [ci-clear-rolling-cache.py:failed] / [ci-clear-rolling-cache.py:saves_nothing] / [ci-clear-rolling-cache.py:save_finished] Job and `Post Setup` step state predicates
- [ci-clear-rolling-cache.py:started_at] / [ci-clear-rolling-cache.py:start_wait_began] / [ci-clear-rolling-cache.py:start_overdue] / [ci-clear-rolling-cache.py:started_late] / [ci-clear-rolling-cache.py:gave_up] Deadline and timing predicates over split and saving warm legs
- [ci-clear-rolling-cache.py:all_caches] / [ci-clear-rolling-cache.py:warm_job] / [ci-clear-rolling-cache.py:legs_stopped] / [ci-clear-rolling-cache.py:not_in_attempt] / [ci-clear-rolling-cache.py:rolling_entries] / [ci-clear-rolling-cache.py:created_before] / [ci-clear-rolling-cache.py:parse_time] / [ci-clear-rolling-cache.py:gh] Cache pagination, rerun detection, timestamp filtering, and `gh api` subprocess helpers

## Invariants
- [ci-clear-rolling-cache.py:created_before] Deletes only `-gate-crates-` cache entries on `refs/heads/main` whose `created_at` timestamp is strictly earlier than the current run's `run_started_at`, ensuring caches written by the cold run itself or concurrent push/PR runs are never deleted
- [ci-clear-rolling-cache.py:saving] Never deletes rolling cache entries before `gate / cache warm (...)` reaches `SAVE_STEP` (`'Post Setup'` in `in_progress` or `completed` state) and `saves_nothing(job)` is `False`
- [ci-clear-rolling-cache.py:failed] Excludes `Post *` steps and `TOLERATED_FAILURES` when determining whether the warm leg failed before saving
- [ci-clear-rolling-cache.py:start_wait_began] Suspends the `START_SECONDS` deadline (returning `None`) while any `SPLIT_WARM_JOB` is not `completed`, and measures `START_SECONDS` from the maximum `completed_at` across split warm legs (or script start time when none exist)
- [ci-clear-rolling-cache.py:not_in_attempt] Treats an absent warm leg as already succeeded in an earlier attempt only after `RERUN_GRACE_SECONDS` (5 minutes) with no `SELECT_JOB` in the current attempt and a `'success'` conclusion in the most recent earlier attempt listing it
- [ci-clear-rolling-cache.py:main] Exits `1` with a `::error::` workflow command on deadline expiration (`START_SECONDS` or `GIVE_UP_SECONDS`), stopped prerequisite legs, failed/canceled pre-save steps, or incomplete save after deletion, and tolerates `HTTP 404` on `DELETE` as already deleted

## Side Effects
- [ci-clear-rolling-cache.py:main] Reads `GITHUB_REPOSITORY`, `GITHUB_RUN_ID`, and `GITHUB_RUN_ATTEMPT` from `os.environ` (requiring `GH_TOKEN` for `gh`)
- [ci-clear-rolling-cache.py:gh] Spawns `gh api` subprocesses (`check=True`) to query workflow run metadata, job attempts, and paginated Actions caches
- [ci-clear-rolling-cache.py:main] Spawns `gh api -X DELETE` subprocesses to delete matching Actions cache entries, sleeps for `POLL_SECONDS` (`20`s) between polls, and writes progress, `::error::` annotations, and `gh` stderr to stdout/stderr

## Verification
- Run: `python3 scripts/ci-clear-rolling-cache-tests.py`
