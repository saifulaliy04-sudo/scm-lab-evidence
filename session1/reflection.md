# Session 1 Reflection

## Q1. Why is a commit history useful when maintaining software?
A commit history shows every change, who made it, when, and why. If a bug appeared in my README, I could run git log --oneline and see that commit 07cc53b ("Add student name to README") was the one that changed it. I could then look at exactly what changed with git diff, and undo it if needed. Without history I would have to guess which change broke things.

## Q2. Difference between Git and GitHub
Git is the version control program that runs on my Mac. I used it in Terminal to create scm-lab-evidence, make commits, branch and merge, all without the internet. GitHub is a website that hosts Git repositories online and adds tools like pull requests and issues. My skills-introduction-to-github repository was created and worked on entirely on GitHub in the browser, while scm-lab-evidence started on my computer with Git and was only uploaded to GitHub when I pushed it.

## Q3. What risk does using a branch and pull request reduce?
In the GitHub Skills exercise I made my change on my-first-branch and opened pull request #2 instead of editing main directly. This keeps main safe and working while changes are still in progress. The pull request lets someone review the change before it is merged, so mistakes are caught early. If the change was wrong, it could simply be closed without ever affecting main.

## Q4. Which commands changed only my computer, and which changed GitHub?
Commands that changed only my computer: git init, git add, git commit, git switch, git merge, git branch -d, git restore, and git remote add. git clone and git pull downloaded from GitHub but did not change anything on GitHub. The only command that changed GitHub was git push: once when I first uploaded my repository, and once when my "teammate" pushed teammate.md.

## Concept table

| Term | My definition |
|---|---|
| Repository | A project folder that Git tracks, including the full history of every saved change. |
| Working tree (working directory) | The actual files I can see and edit on my computer right now. |
| Staging area (index) | A holding area where I put the changes I want to include in my next commit. |
| Commit | A saved snapshot of the project at one point in time, with a message, author and date. |
| Branch | A separate line of work, like session1-notes, that lets me make changes without affecting main until I'm ready. |
| Merge | Combining the changes from one branch into another, like merging session1-notes into main. |
| Remote | A copy of the repository on another server, such as my scm-lab-evidence on GitHub, called origin. |
| Push / Pull / Clone | Push uploads my commits to the remote; pull downloads new commits and merges them in; clone copies a remote repository to my computer for the first time. 