# Software Review vs. Configuration Audit

| Dimension | Software Review (Peer / PR Review) | Configuration Audit (FCA / PCA) |
| :--- | :--- | :--- |
| **Primary Purpose** | Detect defects, verify code/content quality, and confirm logic before merging changes into a baseline. | Verify that a configuration item matches its approved specifications, baselines, and required documentation. |
| **Timing in Lifecycle** | Performed continuously during development on individual pull requests or commits prior to integration. | Performed at formal milestones or prior to release/baseline promotion. |
| **Scope & Focus** | Focuses on specific modified files, diff lines, coding standards, and functional correctness. | Focuses on completeness of the entire baseline, version accuracy, traceability links, and build reproducibility. |
| **Example in Practice** | Reviewing `session2/change-control-log.md` on PR #2 via line comments before merging `feat/session2-docs` into `main`. | Checking that `scm-lab-evidence` contains all required `session1/` and `session2/` files, tagged commits, and closed issues before submission. |
