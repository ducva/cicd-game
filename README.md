# CI/CD Pipeline Game

An interactive browser-based simulation that teaches CI/CD pipeline concepts through hands-on play. No install required — just open `game.html` in a browser.

![CI/CD Pipeline Game](screenshot.png)

## What it is

A single-file HTML game that lets you experience a real-world CI/CD workflow as one of three roles:

| Role | Responsibility |
|------|---------------|
| 👨‍💻 **Developer** | Opens Pull Requests and approves PRs authored by others |
| 🧪 **Tester** | Approves PRs and signs off on the Manual Approval gate |
| ⚙️ **DevOps Engineer** | Authorizes deployments and approves pipeline stages |

## How to play

1. Open `game.html` in any modern browser (no server needed).
2. Select your active player from the top bar.
3. Click **+ Create PR** to open a Pull Request.
4. Switch players to **approve** the PR — a PR needs at least one approval from a non-author.
5. The PR enters the pipeline and runs through 7 stages automatically or with manual gates.
6. Approve manual stages when prompted, watch the Dev environment deploy live, then see the PR merge into trunk.

## Pipeline stages

```
Checkout            → AUTO   (5 s)
Build               → AUTO   (5 s)
Authorize to Deploy → MANUAL (requires approval)
Deploy to Dev       → AUTO   (5 s)  — updates Dev Environment panel
Test in Dev         → AUTO   (5 s)
Manual Approval     → MANUAL (requires approval)
Notify & Merge      → AUTO   (5 s)  — PR lands on Trunk (main)
```

**Auto** stages run on a timer with a live progress bar.
**Manual** stages block until any player approves them.

Multiple PRs can be in-flight simultaneously — each stage has a single occupancy slot, so concurrent PRs queue behind the current occupant.

## Key concepts demonstrated

- **PR approval workflow** — non-author approval required to enter the pipeline
- **Sequential stage locking** — only one PR per stage at a time, others queue
- **Manual approval gates** — human sign-off before deploy and before merge
- **Trunk-based development** — merged PRs accumulate on `main`; new PRs snapshot trunk at creation time to track what changes they include
- **Dev environment lifecycle** — deploy / live / idle state tied to pipeline progress
- **Abort & recover** — any in-flight PR can be aborted; the stage slot is released and the queue drains automatically

## Files

| File | Description |
|------|-------------|
| `game.html` | Main interactive game (self-contained) |
| `pipeline-demo.html` | Extended pipeline demo / visualization |
| `ARCHITECTURE.md` | Full CI/CD architecture with Mermaid diagrams |
| `scenario.md` | Example gameplay scenarios |
| `column1-3.md` | Design notes for each UI column |
