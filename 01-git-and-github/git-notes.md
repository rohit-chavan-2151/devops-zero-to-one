## Source Code Management in DevOps - GIT

#### What is GIT

**Git** is a distributed version control system, which tracks changes in computer files, primarily used for coordinating development work by the programmers during software development process. It permits many developers to work on the same project simultaneously without interfering with each other's work.

#### Benefits of GIT

- **Version Control for Code History :** Git allows you to track every change made to your project over time. You gain a full, easily navigable history of your project, allowing for organized and recoverable code.
- **Collaboration and Teamwork :** Git enables multiple people to work on the same codebase without overwriting each other's work. Platforms like GitHub and GitLab allow distributed teams to collaborate effectively, even remotely.
- **Branching and Merging for Feature Development :** Branching in Git allows you to create separate "copies" of your code to work on specific features or bug fixes.
- **Industry Standard :** Git is widely used across the tech industry, from startups to major companies like Google, Facebook, and Microsoft. Knowing Git is an essential skill for most development jobs and is often a requirement in job descriptions.
- **Efficient Problem Solving and Debugging :** With Git, you can isolate code changes and test them independently, helping you debug issues without affecting the rest of the project.
- **Portfolio and Project Hosting :** GitHub, GitLab, and Bitbucket are popular Git-based platforms that let you host and showcase your projects. This can be a valuable portfolio for demonstrating your skills to potential employers or collaborators.
- **Documentation and Code Management :** Git allows you to document changes and reasons for specific code decisions. By creating meaningful commit messages, you build a knowledge base for future reference and for anyone else working with your code.

#### Characteristics of GIT

- **Version Control** − It is helpful in managing and tracking changes made to files over time. Git maintains history of all changes and thus allows to revert to previous versions, if needed.
- **Distributed** − Since Git is distributed version control system, it lets each developer have a complete copy of all files and their entire change history on their local machine. This resuls in flexible collaboration of work among the developers.
- **Branching** − Branches are an important feature of Git that are lightweight and easy to create, merge, and delete. These branches help in isolating the work while adding new features or fixing bugs. Developers can work on different features simultaneously without impacting the main codebase.
- **Merging** − Changes from one branch to another branch can be merged into the main branch, using tools of Git.
- **Remote Repositories** − Git allows developers to push their local changes to a remote repository, like GitHub or BitBucket. Collaboration on projects is made easy by Git.
- **Commiting** − The changes made in the code is saved as commits in Git, which are nothing but snapshots of the project at a given time. Commits are identified a unique alphanumeric ID, which lists who made the change and when.
- **External Vendors** − External vendors such as **GitHub, GitLab,** and **BitBucket** are platforms that host the Git repositories. They provide additional features such as, issue tracking, code review, and project management
- **Collaboration** - Allows for the simultaneous work between multiple developers on a single project and a seamless integration of modifications.
- **Conflict Resolution** - Recognizes and assists in resolving conflicts resulting from simultaneous editing.
- **Backup and Security** - Maintains an audit trace, manages access, and functions as a safe backup system.
- **Transparency** - Gives a clear picture of the modifications made, by whom, and when.
- **Efficiency** - Speeds up project completion, streamlines procedures, and makes communication smoother.

#### Key Git concepts

- **Repository:** A folder where Git tracks your project and its history.
- **Clone:** Make a copy of a remote repository on your computer.
- **Stage:** Tell Git which changes you want to save next.
- **Commit:** Save a snapshot of your staged changes.
- **Branch:** Work on different versions or features at the same time.
- **Merge:** Combine changes from different branches.
- **Pull:** Get the latest changes from a remote repository.
- **Push:** Send your changes to a remote repository.

**Understanding the Git Workflow** :- Git uses a distributed workflow that allows you to work on your code, stage changes, and commit them to your local repository before sharing with others. The workflow consists of three areas ,

- **Working Area / Directory** : Where you make changes to your files. This is the local folder on your computer where you actively edit files.
- **Staging Area (Index)** : Where you prepare changes before committing. A preparation zone where you group specific changes before saving a snapshot.
- **Local Repository** : Your personal commit history saved on your machine
- **Remote Repository :** The shared server copy—like GitHub or GitLab—where teams sync code

**Untracked File :-** An untracked file is any file in your project folder that Git is not yet tracking. These are files you've created or copied into the folder, but haven't told Git to watch.

**Tracked File :-** A tracked file is a file that Git is watching for changes. To make a file tracked, you need to add it to the staging area

**Commit** :- A commit is like a save point in your project. It records a immutable snapshot of your project at a given point in time, with a message describing what changed. You can always go back to a previous commit if you need to. It stores the metadata related to the files like author name, author email, timestamp, message, parent commit. It references the parent commit to form the commit history.

> By saying a commit is immutable, we mean that the commit object and everything it represents like file contents, directory structure, and metadata cannot be changed once created. However the files and directories themselves can be modified in the working directory, and those changes are recorded as a new commit. Git does not modify an existing commit, but creates a new one with a new hash id.
>
> How it works in Git :- A commit bundles together a snapshot of your project files, metadata (author, timestamps, commit message), and a pointer to its parent commit. Git hashes all of that into a checksum ID (like a SHA hash). Change even one character—in code, a message, or a parent link—and the hash changes, so it’s no longer the same commit.

**Tag** :- A tag in Git is like a label or bookmark for a specific commit. Tags are most often used to mark important points in your project history, like releases (v1.0 or v2.0). Tags are a simple and reliable way to keep track of versions and share them with your team or users. Some common tag types include :-

- _Releases_ : Tags let you mark when your project is ready for release, so you (and others) can always find that exact version later.
- _Milestones_ : Use tags to highlight major milestones, like when a big feature is finished or a bug is fixed.
- _Deployment_ : Many deployment tools use tags to know which version of your code to deploy.
- _Hotfixes_ : If you need to fix an old version, tags make it easy to check out and patch the right code.

**Git Stash** :- Sometimes you need to quickly switch tasks or fix a bug, but you're not ready to commit your work. _git stash_ lets you save your uncommitted changes and return to a clean working directory. You can come back and restore your changes later. Some common use cases are :-

- _Switch branches safely_ : Save your work before changing branches.
- _Handle emergencies_ : Stash your work to fix something urgent, then restore it.
- _Keep your work-in-progress safe_ : Avoid messy commits or losing changes.

- What is a stash stack? -> Each time you run git stash, your changes are saved on top of a "stack". The most recent stash is on top, and you can apply or drop stashes from the top down, or pick a specific one from the list.

#### Git Branch

A Git branch is an independent line of development that diverges from the main codebase and allows developers to work on the project parallel way. It maintains a seperate working tree with your own commits, and once the work is complete, changes can be integrated into the main line. Under the hood, a branch is a lightweight, movable pointer to a specific commit. It allows you to build new features, fix bugs, or safely run experiments in an isolated workspace without breaking the stable version of your project (typically the main branch). _A branch always points to the latest commit, and head always points to the checked out branch._

- Allows developers to work on different tasks independently.
- Helps test new features without affecting other development work.
- Supports collaboration by allowing multiple developers to work on separate branches.
- Maintains a separate development history for different tasks.

- **Why Branching Matters** :-
  - _Isolated changes_ : You can write, test, and break code on a separate branch while keeping the main branch clean and ready for production.
  - _Parallel collaboration_ : Multiple developers can work on different features at the exact same time without overwriting each other's work.
  - _Instant context switching_ : Because Git branches are just pointers rather than full folder copies, creating and switching between them happens almost instantaneously.

Git branches allow developers to manage different tasks independently while sharing the same repository and commit history. The workflow generally involves the following steps :

- The main branch usually contains the primary version of the project.
- Developers create feature branches to work on new functionality or fix bugs.
- Changes are saved as commits within the respective branches.
- Completed changes are reviewed and merged into the target branch.
- Release and hotfix branches can be used to manage software releases and urgent fixes.

Git does not enforce predefined branch types. Teams use different branch naming conventions and workflows to organize development activities. Some commonly used branch types include :

- _Main or Master Branch_ : Represents the primary development line and generally contains stable project code.
  - _Feature Branch_ : Created to develop a specific feature without directly modifying the main development branch. Used for new functionality (e.g., `feature/login-system`, `feature/terraform-vpc-setup`)
  - _Develop Branch_ : Used in the Gitflow workflow to integrate completed features before preparing a release.
  - _Release Branch_ : Created to prepare a software release, allowing final testing and minor fixes before deployment. Used to preparing a production release (e.g., `release/v1.2.0`, `release/k8s-manifests-v2`)
  - _Hotfix Branch_ : Created to address urgent issues in the production version of an application. Used for urgent production fixes (e.g., `hotfix/login-crash`, `hotfix/eks-nodegroup-failure`)
  - _Chore Branch_ : maintenance tasks such as dependency upgrades (e.g., `chore/update-spring-boot-version`, `chore/upgrade-terraform-modules`)

- **Atomic development in Git** is a workflow practice centered on making atomic commits—small, self-contained commits that each represent a single, complete, and logical change. Instead of bundling a bug fix, a new feature, and formatting tweaks into one massive commit, each change gets its own dedicated commit that leaves the codebase in a working, passing state.

#### Git Merge Conflicts

A merge conflict happens when two branches change the same part of a file. Git can't decide which change to keep, so you have to choose. You must resolve the conflict before you can finish the merge.

**Why Merge Conflicts Occur** :- Merge conflicts usually happen when you merge branches that changed the same lines in a file. This is common in collaborative projects or when working on long-lived branches. Git pauses the merge process and asks you to manually decide which changes to keep before completing the commit.

- Git is smart enough to merge changes on different lines or in different files automatically. A conflict happens only when Git lacks the context to safely choose between two versions :
  - _Same-line edits_ : Two developers modify the exact same line (or adjacent lines) in a file on different branches and try to merge them.
  - _Delete vs. Modify_ : One branch deletes or renames a file while another branch modifies that same file.
  - _Binary file changes_ : Two branches modify the same binary file (such as an image, PDF, or compiled asset), which Git cannot inspect line-by-line.

**How to Resolve a Merge Conflict** :-

1. Identify the Conflicted Files : Run `git status` in your terminal. Git will list the files with conflicts under a section labeled Unmerged paths (e.g., `both modified: index.html`).
2. Open the File and Inspect the Markers : Open the conflicted file in your code editor. Git inserts special conflict markers around the competing code.
3. Edit the Code : Decide how the final code should look. You can -> `Keep only your current changes (HEAD).` OR `Keep only the incoming changes (feature-branch).` OR `Combine both changes into a new version.`
4. Stage and Commit the Resolution : Once you have fixed all conflicted files and saved them, stage the files with `git add <filename>` and then complete the merge with `git commit`. Git will automatically generate a default merge commit message; simply save and close the editor to finish.

---

#### Undoing changes in Git

1. _**git reset**_ : To undo changes in Git, git reset moves your current branch pointer (HEAD) backward to a specific commit, optionally updating your staging area and working directory depending on the flag you choose.

- **Git Reset --mixed (default)** : `git reset --mixed <commit>` (or just `git reset <commit>`) moves HEAD to the specified commit and unstages any changes, but keeps them in your working directory. This is the default option and is useful if you want to "undo" a commit but keep your changes for editing or recommitting. For eg :- `git reset 9a9add8`

- **Git Reset --soft** : `git reset --soft <commit>` moves HEAD to the specified commit, but keeps all your changes staged (in the index). This is useful if you want to combine several commits into one, or just want to rewrite history but keep your work ready to commit. Eg :- `git reset --soft 9a9add8`

- **Git Reset --hard** : `git reset --hard <commit>` moves HEAD to the specified commit, and makes both the staging area and your working directory match that commit. The commits after it are removed from the branch, and any uncommitted changes in tracked files are lost for good. If you reset by mistake, git reflog can still find the removed commits. For eg :- `git reset --hard 9a9add8`

After running Git Reset, review your changes to make sure everything is as expected. Use Git Reset with caution, as it can rewrite your commit history. Make sure to communicate with your team before making changes to the remote repository. Git reset is only used for commits in local repo.

| Mode            | Command                     | Commit History (HEAD) | Staging Area       | Working Directory | Best Used For                                                   |
| --------------- | --------------------------- | --------------------- | ------------------ | ----------------- | --------------------------------------------------------------- |
| Soft            | `git reset --soft <commit>` | Moves back            | Preserved (Staged) | Preserved         | Redoing a commit message or combining recent commits.           |
| Mixed (Default) | `git reset <commit>`        | Moves back            | Cleared (Unstaged) | Preserved         | Undoing commits while keeping code changes to edit or split up. |
| Hard            | `git reset --hard <commit>` | Moves back            | Cleared            | Discarded         | Completely erasing local commits and uncommitted edits.         |

**Common Scenarios** :

- _Unstage a file without losing edits_ : Run `git reset HEAD <file>` (or `git reset` to unstage everything) to remove files from the staging area while keeping your changes intact in the working directory.
- _Undo the last commit, keep changes staged_ : Run `git reset --soft HEAD~1` so you can immediately fix a mistake or recommit.
- _Undo the last commit, keep changes unstaged_ : Run `git reset HEAD~1` to rewind the commit and unstage the files, leaving the edits in your local files.
- _Completely discard the last commit and all local changes_ : Run `git reset --hard HEAD~1` to wipe the commit and revert your files to the exact state of the previous commit. (Warning: Uncommitted work deleted this way cannot be recovered via Git.)
- _Reset to a specific commit hash_ : Find the hash using `git log --oneline`, then run `git reset --hard <commit-hash>` to rewind your branch to that exact point.

**Important Caveats & Recovery** :

- _Avoid on shared branches_ : Never use `git reset` on commits you have already pushed to a shared remote branch (main, develop), because rewriting public history causes conflicts for teammates. Use `git revert <commit>` instead to safely undo pushed changes with a new commit.
- _Recovering from an accidental reset_ : If you delete a commit with `git reset --hard`, run `git reflog` to find the previous commit hash, then run `git reset --hard <hash>`to restore your branch.

2. _**git revert**_ : git revert undoes changes by creating a brand-new commit that reverses the edits of an earlier commit, leaving your existing project history completely intact. Because it does not rewrite history, it is the safest way to undo changes that have already been pushed to a shared remote repository.

- _Basic Workflow_ :

1. Find the commit hash. Run `git log --oneline` to view your recent commits and copy the short hash (e.g., a1b2c3d) of the commit you want to undo.
2. Run the revert command. Execute `git revert <commit-hash>`. To undo the most recent commit, run `git revert HEAD`.
3. Confirm the commit message. Git will open your default text editor with a pre-filled commit message (e.g., Revert "Add broken feature"). Save and close the editor to finalize the revert.
4. Push the changes. Run `git push` normally without needing --force.

- Difference between git revert and git reset :-

| Feature                   | git revert                                          | git reset                                                                |
| ------------------------- | --------------------------------------------------- | ------------------------------------------------------------------------ |
| How it works              | Adds a new "inverse" commit on top of the branch.   | Moves HEAD and the branch pointer back to a target commit.               |
| Commit History            | Preserved intact (safe and auditable).              | Rewritten (commits after the target are removed).                        |
| Safe for shared branches? | Yes. Anyone can pull the new commit normally.       | No. Requires a force-push (--force), which breaks history for teammates. |
| Targeted usage            | Can undo a specific commit anywhere in the history. | Undoes everything back to a specific point.                              |

3. _**git amend**_ : Git Amend is a command that allows you to modify the most recent commit. You can use it to fix typos, add or remove files, or change the commit message. Use Git Amend when you need to make small changes to your last commit. It's perfect for fixing mistakes, adding forgotten files, or updating the commit message.

- _Fix Last Commit Message_ : To change the last commit message, follow these steps :-
  - Open your terminal and navigate to your repository.
  - Type `git commit --amend -m "New message"` to change the commit message.
  - Press Enter to save the changes.

- _Add Files to Last Commit_ : To add files to the last commit, follow these steps :-
  - Open your terminal and navigate to your repository.
  - Type `git add <file>` to add the file to the staging area.
  - Type `git commit --amend` to add the file to the last commit.
  - Press Enter to save the changes.

- _Remove Files from Last Commit_ : To remove files from the last commit, follow these steps :-
  - Open your terminal and navigate to your repository.
  - Type `git reset HEAD^ -- <file>` to remove the file from the staging area.
  - Type `git commit --amend` to remove the file from the last commit.
  - Press Enter to save the changes.

> Messing with the commit history of a repository can be dangerous. It is usually ok to make these kinds of changes to your own local repository.However, you should avoid making changes that rewrite history to remote repositories, especially if others are working with them.

4. _**git rebase**_ : Rebasing moves or combines a sequence of commits to a new base commit. It is often used to keep a clean, linear project history. Rebasing can make your commit history easier to read by avoiding unnecessary merge commits.

Instead of joining two branches together with a merge commit (like git merge), rebasing takes your branch's commits and replays them one by one on top of another branch.

- **When to Use Git Rebase** : Use Git Rebase to -
  - Keep a clean, linear project history
  - Avoid unnecessary merge commits
  - Combine multiple commits into one
  - Edit or reorder commits

- _Basic Rebase_ : To move your current branch on top of another branch (e.g., update your feature branch with latest main). This reapplies your feature branch changes on top of the latest main branch.

5. _**git restore**_ : git restore discards uncommitted changes in your working directory or unstages files from the staging area without altering your commit history. It puts a file back the way it was in the last commit, throwing away your uncommitted changes to it. With `--staged` it only unstages the file: your changes stay in the file, but are no longer in the staging area.

**Important Caveats** :

- _Permanent data loss_ : Discarding working tree changes with `git restore <file>` permanently deletes uncommitted edits. Use `git stash` if you might need those changes later.
- _Untracked files_ : `git restore` only affects files Git is already tracking; to delete newly created untracked files, use `git clean`

**Comparison between git restore and git revert**

| Feature           | git restore                                    | git revert                                               |
| ----------------- | ---------------------------------------------- | -------------------------------------------------------- |
| Target            | Uncommitted files (working tree or index)      | Committed history (specific commit hashes)               |
| Effect on History | None; does not touch commits                   | Adds a new commit that reverses old changes              |
| Data Loss Risk    | High (permanently deletes unsaved local edits) | Safe (preserves all previous commits in history)         |
| Best Used When    | Fixing local mistakes before committing        | Safely undoing changes already pushed to a shared branch |

- _USE CASE for git restore (For Uncommitted Work)_ : Use git restore when you want to throw away local edits or unstage files before making a commit.
  - _Discard local edits in a file_ : `git restore <file>` overwrites your working directory file with the version from the staging area (or last commit).
  - _Unstage a file_ : `git restore --staged <file>` removes the file from your staging area while keeping your local edits intact.
  - _Pull a file from an older commit_ : `git restore --source=<commit-hash> <file>` replaces your local file with how it looked at that specific commit.

- _USE CASE for git revert (For Committed History)_ : Use git revert when a bad change is already recorded in your commit history - especially if it has already been pushed to a remote repository where others can see it.
  - _Undo a specific commit_ : `git revert <commit-hash>` calculates the exact opposite of that commit and opens your editor to create a new commit undoing it.
  - _Undo the latest commit_ : `git revert HEAD` reverses your most recent commit without erasing it from the log.
  - _Stage the reversal without committing_ : `git revert --no-commit <commit-hash>` applies the inverse changes to your working tree and staging area so you can inspect or tweak them first.

---

### Remote Repository

A remote repository is a version of your project hosted over a network (usually on a service like GitHub, GitLab, Bitbucket, or Azure Repos) so you can back up code, collaborate, and sync changes across machines. In Git, the default nickname for your primary remote is usually origin.

- Git remote is a reference to a repository hosted externally on platforms like GitHub, GitLab, or your own server. It acts as a link between your local repository and a remote repository, allowing you to :-
  - Push your local changes to the remote repository.
  - Pull updates from the remote repository to your local one.
  - Helps developers to work on the same project and stay in sync with each other.

- **Common workflows** :
  - _Start from a remote_ : `git clone <url>` downloads the repo and automatically sets up origin.
  - _Connect an existing local repo_ : `git remote add origin <url>` links your local folder to a remote.
  - _Check connections_ : `git remote -v` lists remote names and their fetch/push URLs.
  - _Download without merging_ : `git fetch origin` grabs remote commits and branch updates.
  - _Download and merge_ : `git pull origin <branch>` fetches and integrates changes into your current branch.
  - _Upload changes_ : `git push origin <branch>` sends your local commits to the remote.

1. _**git fetch**_ : `git fetch` downloads new commits, files, and branches from a remote repository into your local repository without modifying your current working files or local branches. It acts as a safe way to check what others have pushed before integrating their work into your code.

- **Common Commands** :
  - Fetch from default remote (origin): `git fetch`
  - Fetch a specific branch : `git fetch origin <branch-name>`
  - Fetch from all configured remotes : `git fetch --`all
  - Clean up deleted remote branches : `git fetch --prune` (removes local references to remote branches that no longer exist)

- **Typical Workflow** :
  - Download updates : Run `git fetch origin` to update your remote-tracking branches (e.g., origin/main).
  - Inspect changes : Compare your local branch with the fetched updates using `git log origin/main` or `git diff main origin/main`
  - Integrate changes : Once you are ready to apply the updates, run `git merge origin/main` (or `git rebase origin/main`)

2. _**git pull**_ : `git pull` downloads changes from a remote repository and immediately integrates them into your current local branch. Under the hood, it runs two separate commands in sequence : `git fetch` followed by `git merge`

- **Common Usage** :
  - _Update current branch_ : Run `git pull` with no arguments to pull updates from your branch's configured upstream remote.
  - _Pull from a specific branch_ : Run `git pull origin main` to fetch and merge changes from the main branch on the origin remote.
  - _Maintain a linear history_ : Run `git pull --rebase` to place your local commits on top of the incoming remote commits instead of creating a merge commit.
  - _Only allow clean updates_ : Run `git pull --ff-only` to update your branch only if it can fast-forward without creating a merge commit.

- **Key Behavior & Safety** :
  - _Uncommitted changes_ : Commit or stash your local changes before pulling; otherwise, Git may abort the merge to protect your work.
  - _Merge conflicts_ : If remote changes overlap with your local edits, Git pauses the pull so you can manually resolve the conflicts. You can cancel an in-progress conflict using git merge --abort (or git rebase --abort if rebasing).
  - _Safer alternative_ : Use git fetch when you want to download and inspect remote changes first without altering your working files.

**Difference between git fetch and git pull**

| Feature         | git fetch                               | git pull                                      |
| --------------- | --------------------------------------- | --------------------------------------------- |
| What it does    | Downloads remote changes only           | Downloads and immediately merges/rebases them |
| Working files   | Left completely untouched               | Updated automatically                         |
| Merge conflicts | Never causes immediate conflicts        | Can trigger conflicts right away              |
| Best used for   | Reviewing changes safely before merging | Quickly syncing when you are ready to update  |

3. _**git diff**_ : The git diff command displays line-by-line changes between different states in a Git repository, such as your working directory, staging area, commits, and branches.

- **Common Commands** :
  - _Unstaged changes_ : Run `git diff` to see modifications in your working directory that have not been added to the staging area yet.
  - _Staged changes_ : Run `git diff --staged` (or `git diff --cached`) to preview changes added with git add that will go into your next commit.
  - _All uncommitted changes_ : Run `git diff HEAD` to compare both staged and unstaged changes against your last commit.
  - _Specific file_ : Run `git diff <file-path>` to isolate changes in a single file or directory.
  - _Between commits_ : Run `git diff <commit1> <commit2>` (or `git diff HEAD~1 HEAD`) to inspect changes between two points in history.
  - _Between branches_ : Run `git diff <branch1>..<branch2>` to compare the tips of two branches, or use three dots (<branch1>...<branch2>) to see changes made since they diverged.

#### Pull Requests in Github

A pull request (PR) is a proposal in a Git-based workflow to review, discuss, and merge code changes from one branch (or fork) into a target branch—typically main.

A pull request can be considered as a request to merge changes from one branch into another branch in a Git repository. Typically, pull requests are used in collaborative workflows where multiple developers work on different features or fixes in separate branches. A pull request allows the team to review and discuss the proposed changes before they are merged into the main branch.

Pull requests offer several benefits :

- _Code Review_ : They provide peer reviews, allowing team members to review code, suggest improvements, and catch bugs before code is merged.
- _Collaboration_ : Pull requests provide a space for discussion, where developers can give feedback, discuss design choices, and agree on changes.
- _Ensuring Code Quality_ : Automated tests and CI/CD pipelines can be integrated with pull requests to ensure that only passing code is merged.
- _Tracking Changes_ : Pull requests provide a history of changes, making it easy to track why and when certain changes were made.

**How the workflow operates** :

1. _Branch or fork_ : Create a feature/fix branch locally (or fork the repo first if you don't have direct write access).
2. _Commit and push_ : Make your changes, commit them, and push the branch to your remote.
3. _Open the PR_ : Pick the source (head) and target (base) branches, add a clear title and summary, and optionally mark it as a draft while work is still in progress.
4. _Review and iterate_ : Teammates or maintainers inspect the diff, run automated checks, leave comments, and you push follow-up commits to address feedback.
5. _Merge (or revert later)_ : Once approved and conflict-free, the PR is merged into the target branch. If something breaks afterward, teams often open a revert PR to undo it cleanly.

**Collaborative development models** : The way you use pull requests depends on the type of development model you use in your project. You can use the fork and pull model or the shared repository model.

- _**Fork and pull model**_ : In the fork and pull model, anyone can fork an existing ("upstream") repository if they have read access and the owner of the upstream repository allows it. Be aware that a fork and its upstream share the same Git data. This means that all content uploaded to a fork is accessible from the upstream and all other forks of that upstream.
  - You do not need permission from the upstream repository to push to a fork you created. You can optionally allow anyone with push access to the upstream repository to make changes to your pull request branch. This model is popular with open-source projects because it reduces friction for new contributors and lets people work independently without upfront coordination.
- _**Shared repository model**_ : In the shared repository model, collaborators have push access to a single shared repository and create topic branches when they need to make changes. Pull requests are useful in this model because they start code review and general discussion about a set of changes before the changes are merged into the main development branch. This model is more common with small teams and organizations collaborating on private projects.
