# Session 2 Reflection

## Q1. How do Issues and pull requests together support change control?
The Issue records why a change is needed and how we will know it is done, through its acceptance criteria. The pull request carries the actual change from a branch and holds the review discussion. By writing "Closes #1" in pull request #2, the change was linked to its reason, and the issue closed automatically when the PR was merged. This means anyone can follow the chain from the reason, to the code, to the review, to the merge.

## Q2. Why did the conflict in Part 4 happen, and how could a team reduce such conflicts?
branch-a and branch-b both started from the same commit (03172f7) and both changed the same line of session2/conflict-demo.md, one to staging and one to production. After branch-b was merged into main, Git could not decide which version of that line was correct when merging branch-a, so a human had to choose. A team can reduce conflicts by pulling main often, keeping branches small and short-lived, and agreeing who is working on which file. Merging main into a feature branch regularly also brings conflicts up early, while they are still small.

## Q3. What would be lost if people merged straight into main without a pull request?
There would be no review step, so mistakes and secrets could go straight into main without anyone checking them. There would also be no record linking the change to its Issue, so later it would be hard to know why a change was made. The discussion and suggestions that happen on a pull request would be lost, and main could break more easily because untested work goes in directly.
