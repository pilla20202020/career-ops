# Setting up career-ops on a new laptop

How to clone this repo onto another Windows laptop and keep using it with Claude Code, with your CV, tracker, reports and settings exactly as they are now.

Your personal files (CV, profile, tracker, reports, tailored CVs) are committed in this repo, so cloning brings them across. Two things are **not** in the repo and must be set up again on each laptop: the `.env` file and the Windows scheduled scan.

---

## 1. Install the tools

Install these once per laptop:

| Tool | Why | Where |
|---|---|---|
| **Git** | Clone and sync the repo | https://git-scm.com/download/win |
| **Node.js 22.13 or newer** | Runs every career-ops script | https://nodejs.org (LTS or Current) |
| **Claude Code** | The AI agent that runs career-ops | See below |
| **VS Code** (optional) | Editor with the Claude Code extension | https://code.visualstudio.com |

Install Claude Code from PowerShell:

```powershell
npm install -g @anthropic-ai/claude-code
```

If you use VS Code, also install the **Claude Code** extension from the Extensions panel.

Check everything is installed:

```powershell
git --version
node -v
claude --version
```

`node -v` must print `v22.13` or higher.

---

## 2. Clone the repo

Pick a folder, then:

```powershell
git clone https://github.com/pilla20202020/career-ops.git
cd career-ops
```

Add the official career-ops repo as `upstream`, the same setup as the original laptop:

```powershell
git remote add upstream https://github.com/career-ops-hq/career-ops.git
```

career-ops updates download from the official repo directly, so updates work either way. `upstream` is just there for reference.

---

## 3. Install dependencies

```powershell
npm ci
npx playwright install chromium
```

Playwright's Chromium is used to make the CV PDFs and to check whether job postings are still live.

Optional, only if you want the web UI (`npm run ui`):

```powershell
npm --prefix web ci
```

---

## 4. Recreate the `.env` file

`.env` is not in the repo. It only records which AI tool you use:

```powershell
node remember-cli.mjs claude
```

---

## 5. Check the setup

```powershell
node doctor.mjs
```

All checks should pass. These warnings are fine to ignore:

- **Playwright MCP tools not detected.** Optional. To add it, run `/plugin install playwright@claude-plugins-official` inside Claude Code.
- **Web UI dependencies not installed.** Only matters if you want `npm run ui`.

---

## 6. Sign in to Claude Code and start

From the `career-ops` folder:

```powershell
claude
```

Sign in with your Claude account the first time. Then try:

- `/career-ops`: shows every command
- `/career-ops tracker`: your application status
- `/career-ops scan`: searches the job boards

In VS Code: open the `career-ops` folder (**File → Open Folder**), then open the Claude Code panel.

---

## 7. Set up the automatic scan again (optional)

The scheduled scan is a Windows task, not a file, so each laptop needs its own. Run this in PowerShell **from inside the `career-ops` folder**. It scans every 3 days at 9:00 AM:

```powershell
$node = (Get-Command node).Source
$wd = (Get-Location).Path
$action = New-ScheduledTaskAction -Execute "cmd.exe" -Argument "/c `"`"$node`" scan.mjs >> data\scan.log 2>&1`"" -WorkingDirectory $wd
$trigger = New-ScheduledTaskTrigger -Daily -DaysInterval 3 -At 9am
$settings = New-ScheduledTaskSettingsSet -StartWhenAvailable -DontStopIfGoingOnBatteries -AllowStartIfOnBatteries
Register-ScheduledTask -TaskName "career-ops scan" -Action $action -Trigger $trigger -Settings $settings -Description "Recurring career-ops job scan (every 3 days)"
```

Paste it **all at once**, including the `$` at the start of each line. The last line should print a table showing `career-ops scan` and `Ready`.

Test it straight away:

```powershell
Start-ScheduledTask -TaskName "career-ops scan"
```

After a minute or two, `data\scan.log` should end with a scan summary.

Only keep the scheduled scan on **one** laptop. If both scan, they add the same jobs twice and the copies conflict when you sync.

Remove it from a laptop with:

```powershell
Unregister-ScheduledTask -TaskName "career-ops scan" -Confirm:$false
```

---

## 8. Keep both laptops in sync

Your personal files are listed in `.gitignore`, so a plain `git add` skips them. Use the commands below so new reports, CVs and tracker changes are included.

**Before you start working:** get the latest from GitHub.

```powershell
git pull
```

**When you finish:** save your work to GitHub.

```powershell
git add -A
git add -f cv.md config/profile.yml portals.yml modes/_profile.md modes/_custom.md modes/_brief.md voice-dna.md data reports output jds interview-prep batch/tracker-additions
git commit -m "Update job search data"
git push
```

You can also ask Claude: *"commit and push my career-ops changes, including my personal files"*.

Work on one laptop at a time, and always `git pull` before starting. If both laptops change the tracker at once, Git asks you to merge the conflicting rows by hand.

---

## 9. What carries over, and what doesn't

| Item | Carries over? |
|---|---|
| CV, profile, job-board settings, house rules (`modes/_custom.md`) | Yes, in the repo |
| Tracker, reports, tailored CVs, saved job descriptions, interview story bank | Yes, in the repo |
| `.env` | No. Step 4 recreates it |
| Scheduled scan | No. Step 7 sets it up again |
| Claude chat history | No. Chats are stored on the laptop they happened on |
| Claude's memory notes | No, but your writing preference is also saved in `modes/_custom.md`, which is in the repo: professional tone, no figures in the CV summary or application text |

---

## Quick checklist

- [ ] Git, Node.js 22.13+ and Claude Code installed
- [ ] `git clone https://github.com/pilla20202020/career-ops.git`
- [ ] `git remote add upstream https://github.com/career-ops-hq/career-ops.git`
- [ ] `npm ci` and `npx playwright install chromium`
- [ ] `node remember-cli.mjs claude`
- [ ] `node doctor.mjs` passes
- [ ] `claude`, then sign in, then `/career-ops tracker`
- [ ] Scheduled scan set up on **one** laptop only
- [ ] `git pull` before working, commit and push after
