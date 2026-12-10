Q1: Commit history acts as a clear audit trail so I can trace when and why specific changes happened instead of guessing during maintenance. For example, if a validation rule or file format suddenly breaks after an update, I can check my git log across commits in scm-lab-evidence or my GitHub Skills exercise like when I added my-first-branch and committed my new file to pinpoint the exact diff that caused the bug and fix or revert it safely.

Q2: Git is the local version control tool running on my laptop that tracks file snapshots, diffs, and commit history inside my project folders, whereas GitHub is the cloud platform that hosts remote copies of those repositories and adds collaboration features like pull requests. In my GitHub Skills exercise repository, Git tracked my local branch and file commits while GitHub managed the remote branch and pull request workflow; similarly, in scm-lab-evidence, Git records my local lab edits and commits while GitHub serves as the remote backup and submission repository.

Q3: Working on my-first-branch and using a pull request instead of committing straight to main reduces the risk of pushing broken, incomplete, or unreviewed changes into the stable default branch. It isolates work-in-progress edits so main stays clean and deployable while giving a clear checkpoint to review diffs before merging.

Q4: Local commands like git clone, git checkout -b / git switch, git add, git commit, and git status only changed files and the .git history on my own computer. Only remote-sync commands and platform actions—specifically git push (along with opening and merging the pull request on the web) actually changed the repository state on GitHub.

Repository - A project directory that contain files and folders.
Working Directory - the files in the repo.
Staging Area - this is like the "RAM" in version control. it holds the change before writing it to permanent storage (history).
Commit - Set of changes made in the project (analogy: already in permanent storage)
Branch - An another version of your project(repository).
Merge - Adds all the change from branches to the main repo.
Remote - a copy of a repo in github.
Push/Pull/Clone - upload/download/copy