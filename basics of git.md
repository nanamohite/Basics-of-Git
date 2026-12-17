# Basics of Git: Interview Questions and Answers

## 1. Git Fundamentals

### 1. What is Git?
Git is a free, distributed version control system. It records changes to files so developers can review history, work in parallel, and restore earlier versions.

### 2. What is version control?
Version control is a way to track changes to files over time. It helps teams collaborate and makes it possible to see or restore previous versions.

### 3. What is the difference between Git and GitHub?
Git is the version control software that runs locally and tracks changes. GitHub is a web-based service for hosting Git repositories and collaborating on them. Other hosting services include GitLab and Bitbucket.

### 4. What is a repository?
A repository (or repo) is a project directory whose files and change history are tracked by Git.

### 5. What does it mean that Git is distributed?
Each developer has a local copy of the repository, including its history. Developers can make commits locally and share them with a remote repository later.

## 2. Common Git Commands

### 6. How do you create a Git repository?
Run `git init` inside the project directory to initialize a new local repository.

### 7. How do you copy an existing remote repository to your computer?
Use `git clone <repository-url>`. This downloads the repository and its history into a new directory.

### 8. What does `git status` do?
It shows the current branch and the state of files, including changes that are untracked, modified, or staged.

### 9. What is the difference between `git add` and `git commit`?
`git add` stages selected changes for the next commit. `git commit` saves the staged changes as a new point in the repository history.

### 10. How do you save a commit?
Stage the changes and create a commit:

```bash
git add <file>
git commit -m "Describe the change"
```

### 11. What does `git log` do?
It displays the commit history. Options such as `git log --oneline` show a compact summary.

### 12. What is a `.gitignore` file?
It lists files and directories that Git should not track, such as generated files, local configuration, or dependencies.

## 3. The Working Tree and Staging

### 13. What are the working tree, staging area, and repository?
- **Working tree:** The files you currently edit.
- **Staging area (index):** The changes selected for the next commit.
- **Repository:** The committed project history stored by Git.

### 14. What is an untracked file?
An untracked file is present in the working directory but has not been added to Git's tracking. Use `git add <file>` to begin tracking it.

### 15. How can you see what has changed before committing?
Use `git status` to see which files changed and `git diff` to inspect unstaged changes. Use `git diff --staged` to inspect staged changes.

### 16. How do you unstage a file?
Use `git restore --staged <file>`. This removes the file from the staging area without discarding its changes from the working tree.

## 4. Branches and Merging

### 17. What is a branch in Git?
A branch is a movable reference to a line of commits. Branches let developers work on features or fixes separately before integrating them.

### 18. How do you create and switch to a branch?
Use `git switch -c <branch-name>` to create a branch and switch to it. Use `git switch <branch-name>` to switch to an existing branch.

### 19. What does merging do?
Merging integrates the changes from one branch into the branch you currently have checked out.

### 20. What is a merge conflict?
A merge conflict happens when Git cannot automatically combine changes, often because the same part of a file was changed in different branches. Edit the conflicted file to resolve it, then stage and commit the resolution.

## 5. Working with Remote Repositories

### 21. What is a remote?
A remote is a named reference to a repository hosted elsewhere. The default remote created by many clone operations is called `origin`.

### 22. What is the difference between `git fetch` and `git pull`?
`git fetch` downloads remote changes but does not integrate them into the current branch. `git pull` fetches changes and then integrates them into the current branch.

### 23. What does `git push` do?
It sends local commits to a remote repository, usually to share them with other collaborators.

### 24. What is a pull request?
A pull request is a collaboration feature on hosting platforms such as GitHub. It proposes changes from one branch to another so people can review and discuss them before integration.

### 25. What is the usual workflow for contributing a change?
1. Update your local branch with the latest changes.
2. Create a branch for your work.
3. Make and test your changes.
4. Stage and commit the changes.
5. Push the branch to the remote.
6. Open a pull request for review.

## 6. Helpful Concepts

### 26. What is a commit?
A commit is a saved snapshot of staged changes, together with a message and metadata such as its author and date.

### 27. What makes a good commit message?
A good commit message is short, clear, and describes the purpose of the change, for example: `Fix login validation`.

### 28. What is `HEAD`?
`HEAD` usually refers to the currently checked-out commit, commonly through the current branch.

### 29. How is `git restore` different from `git reset`?
`git restore` is commonly used to discard working-tree changes or unstage files. `git reset` moves the current branch reference and can also change the staging area; some forms can discard work, so use it carefully.

### 30. How can you undo a commit that has already been shared?
`git revert <commit>` creates a new commit that reverses the changes. This is generally safer for shared history than rewriting commits.

## Quick Review

| Command | Purpose |
| --- | --- |
| `git init` | Initialize a local repository |
| `git clone <url>` | Copy a remote repository locally |
| `git status` | Check the state of files |
| `git add <file>` | Stage changes |
| `git commit -m "message"` | Save staged changes |
| `git log --oneline` | View compact commit history |
| `git switch -c <name>` | Create and switch to a branch |
| `git fetch` | Download remote updates without integrating |
| `git pull` | Download and integrate remote updates |
| `git push` | Share local commits with a remote |