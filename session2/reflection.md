# Session 2 Reflection

1. **Why do merge conflicts happen, and how can teams minimize them?**
   Merge conflicts happen when two branches modify the same lines of a file (or one deletes a file another edits) from a common ancestor commit, preventing Git from automatically deciding which version to keep. Teams minimize conflicts by keeping feature branches short-lived, pulling `main` frequently, and dividing tasks so developers avoid editing the same files simultaneously.

2. **How does the Issue → Branch → Pull Request → Review → Merge workflow enforce change control?**
   Starting with an Issue records why a change is needed before any code is written, while isolating work on a dedicated branch protects the `main` baseline. Requiring a Pull Request with peer review comments and linking `Closes #<issue>` ensures every merged change is inspected, approved, and traceable back to an authorized request.
