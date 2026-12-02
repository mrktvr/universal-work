# Practice resuming a task in two Windows sessions

Create the first file and save a checkpoint in one Codex chat. In a fresh chat, recover the task from disk, verify the saved file and finish the remaining work.

## Before you start

Complete the [Windows first-run checklist](../README.md#windows-first-run-checklist). Open a new, empty local folder as your Codex Desktop project using **This computer**. Use that same folder in both chats. Run each PowerShell block in the order shown, with the project folder as the current directory. You can run the blocks yourself or ask Codex to run them in Windows PowerShell. Within each session, run the setup and the following block in the same PowerShell process so the variables and function are available.

## Setup for both sessions

Use a version of `workctl.py` whose `diagnose` output includes `workspace_available` and whose `finish` command accepts `--expect-sha256`. If the default path is missing or points to an older copy, edit the `$workctl` line as shown below. Use the same full script path in both sessions and keep PowerShell in the project folder. If the first-run checklist directed you to `py -3`, change `python "$workctl"` to `py -3 "$workctl"` in the function.

```powershell
$ErrorActionPreference = 'Stop'
$env:PYTHONIOENCODING = 'utf-8'
[Console]::OutputEncoding = New-Object System.Text.UTF8Encoding($false)

$workctl = Join-Path $HOME '.agents\skills\universal-work\scripts\workctl.py'
# Fallback: replace the line above with the full script path from a current checkout.
# $workctl = 'C:\Projects\universal-work\scripts\workctl.py'
if (-not (Test-Path -LiteralPath $workctl -PathType Leaf)) {
    throw "workctl.py was not found at $workctl. Update the script path in the setup block."
}

$practice = '.universal-work\recovery-practice'
$db = Join-Path $practice 'state.sqlite3'
$first = Join-Path $practice 'first.txt'
$second = Join-Path $practice 'second.txt'
$firstCriterionPath = '.universal-work/recovery-practice/first.txt'

function Invoke-Workctl {
    $output = python "$workctl" --db "$db" @args
    if ($LASTEXITCODE -ne 0) { throw ($output -join [Environment]::NewLine) }
    $output | ConvertFrom-Json
}
```

## Session 1 — Start a task

```powershell
if (Test-Path -LiteralPath $practice) {
    throw 'Practice files already exist. Use a fresh project folder.'
}
New-Item -ItemType Directory -Path $practice -Force | Out-Null
$specPath = Join-Path $practice 'task.json'
@{
    goal = 'Practice recovering two local files across sessions'
    workspace = (Get-Location).ProviderPath
    criteria = @(
        @{ id = 'first'; type = 'file_nonempty'; path = $firstCriterionPath }
        @{ id = 'second'; type = 'file_nonempty'; path = '.universal-work/recovery-practice/second.txt' }
    )
    limits = @{ max_steps = 10; max_seconds = 3600 }
} | ConvertTo-Json -Depth 5 | Set-Content -LiteralPath $specPath -Encoding UTF8

$taskId = (Invoke-Workctl new --spec $specPath).task.id
Invoke-Workctl start $taskId | Out-Null
'First practice output' | Set-Content -LiteralPath $first -Encoding UTF8
$hash = (Get-FileHash -LiteralPath $first -Algorithm SHA256).Hash
$note = "Artifact: $first | SHA-256: $hash | Remaining: write second.txt and run finish."
Invoke-Workctl checkpoint $taskId --note $note | Out-Null
$saved = Invoke-Workctl diagnose $taskId
$checkpoint = $saved.diagnosis.latest_checkpoint
if (-not $saved.diagnosis.workspace_available -or $saved.task.state -ne 'running' -or
    -not $checkpoint -or $checkpoint.note -cne $note) {
    throw 'The checkpoint could not be confirmed. Inspect the task before starting Session 2.'
}

[pscustomobject]@{
    Status = 'HANDOFF READY'
    Workspace = $saved.task.workspace
    TaskID = $saved.task.id
    CheckpointSequence = $checkpoint.seq
    Deadline = $saved.task.deadline
    Next = 'Stop this chat. Open the same folder in a fresh chat and run Session 2 before the deadline.'
} | Format-List
```

After `HANDOFF READY`, stop the first chat and leave the practice folder in place. The ledger task stays `running`. Start Session 2 in the displayed workspace before the original deadline, one hour after the task started.

## Session 2 — Take over a saved task

Open the same project folder in a fresh chat. Confirm the first chat stopped, then run the setup and takeover blocks in that folder. The takeover reads the saved task from the ledger and checks the current file before resuming.

If Session 1 stopped before creating a checkpoint, finish that session on the existing task. In a new PowerShell process, run setup and use `list` to recover `$taskId` before continuing from the last successful line.

```powershell
if (-not (Test-Path -LiteralPath $db -PathType Leaf)) {
    throw 'No practice ledger here. Open the original Session 1 folder. For a new task in this folder, run Session 1 first.'
}

$tasks = @((Invoke-Workctl list).tasks)
if ($tasks.Count -ne 1) { throw 'Expected one task in the practice ledger.' }
$taskId = $tasks[0].id
$saved = Invoke-Workctl diagnose $taskId
if (-not $saved.diagnosis.workspace_available -or $saved.task.workspace -ne (Get-Location).ProviderPath) {
    throw "Open the original Session 1 folder: $($saved.task.workspace)"
}

$checkpoint = $saved.diagnosis.latest_checkpoint
if (-not $checkpoint) {
    throw 'This task has no saved checkpoint. Return to Session 1 to save and verify its checkpoint before takeover.'
}
$pattern = '^Artifact: ' + [regex]::Escape($first) + ' \| SHA-256: ([0-9A-Fa-f]{64}) \|'
$fingerprint = [regex]::Match($checkpoint.note, $pattern)
if (-not $fingerprint.Success) {
    throw 'The checkpoint has no usable fingerprint for first.txt. Inspect the original checkpoint before takeover.'
}
$expectedHash = $fingerprint.Groups[1].Value

# The operator confirmed that Session 1 stopped before running this block.
$blockers = @($saved.diagnosis.resume_blockers | Where-Object { $_ -ne 'confirm_previous_worker_stopped' })
if ($saved.task.state -notin @('running', 'blocked') -or $blockers.Count -gt 0 -or $saved.task.claims -ne 0) {
    throw 'Inspect the task diagnosis before continuing.'
}

$artifactProblem = $null
try {
    $actualHash = (Get-FileHash -LiteralPath $first -Algorithm SHA256 -ErrorAction Stop).Hash
    if ($actualHash -ne $expectedHash) {
        $artifactProblem = "first.txt changed. Expected SHA-256 $expectedHash, observed $actualHash."
    }
} catch {
    $artifactProblem = 'first.txt is missing or could not be read.'
}

if ($saved.task.state -eq 'running') {
    $reason = if ($artifactProblem) { $artifactProblem } else { 'The first practice chat stopped.' }
    Invoke-Workctl block $taskId --reason $reason | Out-Null
}
if ($artifactProblem) { throw "Keep the task paused. $artifactProblem" }

Invoke-Workctl resume $taskId | Out-Null
'Second practice output' | Set-Content -LiteralPath $second -Encoding UTF8
$done = Invoke-Workctl finish $taskId --expect-sha256 $firstCriterionPath $expectedHash
$done.task | Format-List id, state, deadline
$done.verification.results | Format-List id, passed, sha256
```

`--expect-sha256` uses the workspace-relative path from the `first` criterion. `finish` hashes the bytes it reads for verification and compares that digest with the checkpoint hash, ignoring hex letter case. If `first.txt` changes after the earlier check and before `finish` reads it, `finish` refuses to complete the task.

Success means the original task ID reaches `completed` with its original deadline. Both checks show `passed: True`. The `first` result has the SHA-256 saved in the checkpoint, regardless of letter case. The database and both files remain in `.universal-work\recovery-practice` for inspection.

## Verify the walkthrough in Codex Desktop

Create three empty local folders named `uw-normal`, `uw-early`, and `uw-changed`. Open each as its own Codex Desktop project using **This computer**. In each chat, paste the setup block followed by the block for the requested session. Ask Codex to run them together in one PowerShell invocation from that project folder and report the output. For the intentional failures, have it stop at the reported error. Keep the same `workctl.py` path in every chat.

### Case 1 — Normal takeover

1. In `uw-normal`, run Session 1 and record the fields printed under `HANDOFF READY`.
2. Stop that chat. Open a fresh chat in `uw-normal` and run Session 2 before the deadline.
3. Check that `completed` has the same task ID and deadline. Both checks should pass, and `first` should retain the SHA-256 in the saved checkpoint.

### Case 2 — Early takeover

1. In `uw-early`, run Session 2 before Session 1. Expect `No practice ledger here` and instructions to open the original folder or start a new task. Check that both `.universal-work\recovery-practice\state.sqlite3` and `.universal-work\recovery-practice\second.txt` are absent.
2. In a new chat in `uw-early`, run setup and Session 1 only through `Invoke-Workctl start $taskId | Out-Null`. Stop there. This creates a running task with no saved checkpoint.
3. In a fresh chat in `uw-early`, run Session 2 again. Expect `This task has no saved checkpoint`. Run setup again before inspection if the PowerShell process has ended. Use `list` to get the task ID, then `show` to confirm the task is still `running` with only `created` and `started` in its history. Check that `second.txt` is absent.

### Case 3 — Changed input

1. In `uw-changed`, run Session 1, record the task ID and deadline, and stop the first chat.
2. From the project root, change the saved file in PowerShell:

```powershell
Add-Content -LiteralPath '.universal-work\recovery-practice\first.txt' -Value 'Deliberate edit'
```

3. Open a fresh chat in `uw-changed` and run Session 2. Expect `Keep the task paused. first.txt changed.` with both digests.
4. Run setup again if needed. Use `list` to get the task ID, then `diagnose` to confirm the original ID, deadline, and `blocked` state and that `current_pause.reason` records the mismatch. Use `show` to check that no `resumed` or `completed` event was recorded. Check that `second.txt` is absent.
