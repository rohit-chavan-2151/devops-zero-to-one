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
