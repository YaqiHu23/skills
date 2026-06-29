---
name: four-project-logs
description: "Maintain project state with four canonical Markdown logs: PREPARATION_LOG.md, RUN_LOG.md, RESULTS_LOG.md, and MAINTENANCE_LOG.md. Use when Codex needs to record setup, data preparation, commands, Slurm jobs, experiment runs, failures, reruns, metrics, generated artifacts, conclusions, cleanup, transient log consolidation, or repository maintenance notes."
---

# Four Project Logs

## Overview

Maintain exactly four canonical Markdown logs at the project root. Use them as the durable memory for setup, execution, results, and maintenance so transient command and scheduler logs can be summarized instead of accumulating indefinitely.

## Canonical Files

Use these root-level files:

- `PREPARATION_LOG.md`
- `RUN_LOG.md`
- `RESULTS_LOG.md`
- `MAINTENANCE_LOG.md`

If one is missing and the task requires logging, create it with a clear H1 title and an entry for the current date.

## Destination Rules

Write each fact to the narrowest useful log:

- `PREPARATION_LOG.md`: environment setup, dependencies, data preparation, scripts created or changed, configs, Slurm wrappers, reproducibility notes, planned commands.
- `RUN_LOG.md`: commands actually run, Slurm job IDs, job states, start/end or observed times, exit codes, failed attempts, reruns, important runtime messages, paths to raw logs.
- `RESULTS_LOG.md`: generated outputs, metrics, figures, tables, checkpoints, summaries, comparisons, interpretation, conclusions.
- `MAINTENANCE_LOG.md`: canonical log policy, cleanup decisions, deleted or retained transient logs, repository hygiene, migration notes, unresolved failures preserved for follow-up.

When a fact spans multiple logs, add a short cross-reference instead of duplicating long content.

## Update Workflow

1. Read the relevant existing canonical logs before editing.
2. Append dated entries; preserve older content and local formatting.
3. Prefer concrete details: commands, paths, job IDs, parameters, metrics, and status.
4. Summarize bulky raw output instead of pasting large log blocks.
5. Record failures with the observed error, likely cause if known, and the rerun or next action.
6. Keep entries concise enough to scan, but complete enough to reconstruct what happened.

## Transient Log Policy

Treat scheduler and command-output files as transient when they are only execution evidence:

- `*.out`
- `*.err`
- `*.log`
- `run_output.txt`
- `run_error.txt`

Before deleting transient logs, summarize any unique information into the canonical logs. Keep a transient log when it contains an unresolved failure, an output path not yet represented in the canonical logs, or details needed for reproducibility.

Do not delete transient logs unless the user asked for cleanup, cleanup is clearly part of the current task, or the project already has an explicit cleanup policy authorizing it.

Never treat source code, configs, README files, result artifacts, figures, checkpoints, raw data, or `.git` internals as transient logs.

## End Checklist

Before finishing a task that touches runs, results, or cleanup, verify:

- Relevant facts were recorded in the correct canonical log.
- Raw transient logs were either retained for a reason or summarized before cleanup.
- New entries do not contradict older log entries without explaining the correction.
- The final response mentions which canonical logs were updated.
