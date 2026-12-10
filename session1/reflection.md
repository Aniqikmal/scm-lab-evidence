Mohd Aniq Ikmal Bin Hassan (97541)

### Q1: Why is version control essential in Software Configuration Management (SCM)?
Version control tracks every file change, showing who made it, when, and why. Teams can trace mistakes and roll back to a working version at any time. It also prevents teammates from overwriting each other's work.

### Q2: How does the three-state Git workflow (Working Directory, Staging Area, Repository) prevent broken commits?
Edits stay in the Working Directory until `git add` moves them to the Staging Area for review. Only staged, verified changes are saved into the Repository with `git commit`. Paired with `.gitignore`, this keeps unfinished code and secrets out of history.

### Q3: Why do teams use feature branches and Pull Requests instead of committing directly to `main`?
Feature branches isolate new changes so `main` stays stable and working. Pull Requests require teammates to review diffs and run checks before merging. This catches bugs and conflicts before code enters the main baseline.

### Q4: How did the `scm-lab-evidence-teammate` simulation demonstrate distributed collaboration (`push` and `pull`)?
Cloning into `scm-lab-evidence-teammate` simulated a second developer working on a separate local copy. After pushing `teammate.md`, running `git pull` in `scm-lab-evidence` synced commit `cfc6774`. This showed how distributed repositories stay updated through a shared remote.

## SCM Concept Mapping Table

| SCM Concept | Git / GitHub Equivalent | Practical Evidence from Session 1 |
| :--- | :--- | :--- |
| **Configuration Item (CI)** | Tracked files in the repository | `README.md`, `.gitignore`, `session1/notes.md`, `teammate.md`, `PROFILE.md` |
| **Baseline** | Tagged or stable commit on `main` | Merged state on `main` (`cfc6774`) containing all verified lab deliverables |
| **Version / Revision** | Commit SHA hash | Individual commits such as `db41b19`, `fb73058`, `b1aab91`, and `cfc6774` |
| **Workspace** | Local Working Directory | `~/OneDrive/Documents/SCM Practical/scm-lab-evidence` |
| **Change Isolation** | Feature Branch | `my-first-branch` (GitHub Skills) and `session1-notes` (local repo) |
| **Change Control / Audit Gate** | Pull Request (PR) & Review | PR `#2` (`Add my first file`) merged into `main` in `skills-introduction-to-github` |
| **Repository Synchronization** | Remote (`origin`), `git push`, `git pull` | Pushing `main` to GitHub and pulling `teammate.md` from `scm-lab-evidence-teammate` |
| **Configuration Exclusion** | `.gitignore` rules | Ignoring `.env`, `*.log`, and `node_modules/` from repository tracking |

