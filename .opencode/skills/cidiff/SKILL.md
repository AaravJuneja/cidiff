---
name: cidiff
description: Compare base and PR CI job logs with CiDiff to find new or changed failures despite timestamps, timing changes, and reordered output. Use for CI failure triage, including when both runs fail.
---

# Triage CI logs with CiDiff

1. Identify the base and PR runs and select the same workflow job and matrix cell in each. Verify the run attempts and commit SHAs. Prefer structured test reports such as JUnit XML for per-test verdicts. If you are given local logs, use those files directly.
2. Save one raw log per side. For GitHub Actions, `gh api "repos/$REPO/actions/jobs/$BASE_JOB_ID/logs" > "$BASE_LOG"` downloads the base job log. Use the corresponding PR job ID and output path for the other side. Check that both downloads succeeded. The IDs are job IDs from the selected run attempts, not workflow run IDs. Keep those files intact because the report refers to their physical lines.
3. Put the base file first. Use `GITHUB` for raw GitHub Actions log files with leading timestamps, and `TRIMMING` for ordinary text logs. Run the fork's `JSON_V1` client and save the output:

   ```sh
   timeout 15s cidiff "$BASE_LOG" "$PR_LOG" -o parser GITHUB -o client JSON_V1 > "$REPORT"
   ```

   Use a comparison deadline that fits the task. The example uses GNU `timeout`. If `cidiff` is unavailable or lacks `JSON_V1`, see the [fork's installation instructions](https://github.com/AaravJuneja/cidiff#installation).
4. Use the report only if the command succeeds and it is valid JSON with `schema_version: 1` and a `changes` array. Inspect `ADDED`, `UPDATED`, and `MOVED_UPDATED` for failure evidence and open the referenced source lines with context. `old_line` and `new_line` are 1-based in the saved base and PR files; `null` means that side is absent. `MOVED_UNCHANGED` is reordered output. `DELETED` can explain missing coverage or a vanished failure. Unchanged lines are omitted, so check the base log if the PR repeats a failure. A zero comparison exit status says nothing about either job's result.
5. Summarize newly introduced or changed failures first, then shared failures that affect the verdict. Cite the saved file and line for each finding. Check whether a nearby error explains the failure or is a consequence of it. If the comparison times out or fails, discard partial output and run `diff -a -U0` on copies normalized for timestamps and ANSI colors without adding or removing lines. GNU diff uses status 1 to indicate differences. Inspect suspected failures in the original logs and say when the fallback was used.
