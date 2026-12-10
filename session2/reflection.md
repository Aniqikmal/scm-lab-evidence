# Session 2 Reflection

1. Why do merge conflicts happen, and how can teams avoid them?
Merge conflicts happen when two branches edit the same lines of a file, or when one branch deletes a file that another branch changes, so Git cannot tell which version to keep. Teams can keep conflicts low by working on small branches, pulling changes from main often, and splitting up tasks so people are not editing the same files at the same time.

2. How does the issue -> branch -> pull request -> review -> merge flow help control changes?
Starting with an issue gives a clear reason before any work begins, and using a separate branch keeps unfinished work off main. A pull request lets you review the changes and link "Closes #<issue>", so every change merged into main is checked and easy to trace later.
