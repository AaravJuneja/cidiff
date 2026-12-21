---
name: cidiff
description: Compare two CI job logs with CiDiff to find new or changed failures and cite the source lines, including when both runs fail.
---

# Triage CI logs with CiDiff

1. Use local logs if available. Otherwise, verify the commits and run attempts and get the same job and matrix cell on both sides. For raw GitHub Actions logs, use `gh api "repos/$REPO/actions/jobs/$JOB_ID/logs"` with a job ID from each run and check that both downloads succeed. Prefer structured reports such as JUnit XML for per-test verdicts.
2. Put the base file first and save the report. Keep a time limit for large comparisons.

   ```sh
   cidiff "$BASE_LOG" "$PR_LOG" -o client JSON_V1 > "$REPORT"
   ```

   Add `-o parser GITHUB` to remove GitHub timestamps and ANSI colors. For other timestamp formats, normalize copies without changing line counts. If a log has bare carriage returns from progress output, convert them to newlines in a copy before comparing and cite that copy. See the [installation instructions](https://github.com/AaravJuneja/cidiff#installation) if `JSON_V1` is unavailable.
3. On success, inspect `ADDED`, `UPDATED`, and `MOVED_UPDATED` with source context. Filter large reports before reading them. `old_line` and `new_line` are 1-based in the compared files; `null` means that side is absent. `MOVED_UNCHANGED` is reordered output, and `DELETED` can explain missing coverage. The report omits unchanged lines, so check the base log for failures that recur. A successful comparison says nothing about either job's result.
4. Lead with new or changed failures, then note shared failures that matter. Cite the file and line for each finding. If CiDiff fails or times out, discard its output, use `diff -a -U0` on line-preserving normalized copies, and say the fallback was used. GNU diff exits 1 when it finds differences.
