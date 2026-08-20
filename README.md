# Git & GitHub — Complete Beginner Guide

## 1. What is Git?

**Git** is a version-control system.

In simple words:

> Git keeps track of changes you make to your project.

Suppose you have a React project:

```text
healthcare-website/
├── src/
├── public/
├── package.json
└── README.md
```

Today you change:

```text
src/Home.jsx
```

Tomorrow you change:

```text
src/Navbar.jsx
```

Git keeps track of those changes.

You can see:

* What changed
* Which files changed
* When they changed
* Who changed them
* What the previous version looked like
* Which version should be uploaded to GitHub

---

# 2. What is GitHub?

**GitHub** is an online platform where Git repositories can be stored and shared.

Think of it like this:

```text
Git
↓
Works on your computer
↓
Tracks project changes
```

and:

```text
GitHub
↓
Works online
↓
Stores your Git repository
↓
Allows other developers to access it
```

A very simple comparison:

```text
Git       = tool that tracks changes
GitHub    = website/cloud where repositories can be stored
```

---

# 3. Git vs GitHub

| Git                        | GitHub                     |
| -------------------------- | -------------------------- |
| Installed on your computer | Online platform            |
| Tracks changes             | Stores repositories online |
| Works from terminal        | Works from browser         |
| Can work without internet  | Usually needs internet     |
| Creates commits            | Hosts those commits        |
| Version control system     | Collaboration platform     |

Example:

```text
Your computer
     |
     | Git
     ↓
Local repository
     |
     | git push
     ↓
GitHub
     |
     ↓
Online repository
```

---

# 4. Repository

A **repository**, usually called a **repo**, is your project managed by Git.

For example:

```text
healthcare-website
```

can be a Git repository.

Your repository can contain:

```text
healthcare-website/
├── src/
├── public/
├── package.json
├── package-lock.json
├── README.md
├── .gitignore
└── ...
```

The repository can exist:

1. Locally on your computer
2. Remotely on GitHub

---

# 5. Local Repository vs Remote Repository

## Local Repository

Your project on your computer:

```text
E:/healthscope/healthcare-website
```

This is your local repository.

## Remote Repository

Your project on GitHub:

```text
GitHub
└── jainil019
    └── healthcare-website
```

So you have:

```text
LOCAL
E:/healthscope/healthcare-website

        ↕ Git

REMOTE
GitHub/jainil019/healthcare-website
```

---

# 6. Your Current Project

Your current project is:

```text
healthcare-website
```

Your GitHub repository is:

```text
jainil019/healthcare-website
```

Your branch is:

```text
main
```

Your terminal shows:

```text
BAPS@DESKTOP-GCV26PO MINGW64
/e/healthscope/healthcare-website
(main)
```

This means:

```text
BAPS
↓
Windows username/environment

/e/healthscope/healthcare-website
↓
Current project folder

(main)
↓
Current Git branch
```

---

# 7. What is a Branch?

A **branch** is a separate line of development.

Your current branch is:

```text
main
```

You can think of `main` as the primary version of your project.

Example:

```text
main
 |
 |--- commit
 |
 |--- commit
 |
 |--- commit
```

Later, a team might create:

```text
main
 ├── feature-login
 ├── feature-navbar
 └── bugfix-homepage
```

For your beginner workflow, you will mostly work with:

```text
main
```

---

# 8. What is a Commit?

A **commit** is a saved checkpoint of your changes.

Imagine you modify:

```text
Home.jsx
Navbar.jsx
Footer.jsx
```

You can create a commit:

```bash
git commit -m "update homepage"
```

This creates a checkpoint.

Think:

```text
Code changes
     ↓
Commit
     ↓
Saved version
```

A commit message should explain what you changed.

Good examples:

```bash
git commit -m "update homepage"
```

```bash
git commit -m "fix navbar responsive layout"
```

```bash
git commit -m "add contact page"
```

```bash
git commit -m "fix mobile menu"
```

Bad example:

```bash
git commit -m "abc"
```

because it doesn't explain the change.

---

# 9. What is `git status`?

One of the most important commands is:

```bash
git status
```

It tells you the current condition of your repository.

For example:

```text
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean
```

This means:

```text
Branch = main

Local and GitHub are synchronized

No new changes exist
```

---

# 10. Your `git status` Output

You received:

```text
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean
```

This is a **good result**.

It means:

```text
Your computer
     =
GitHub
```

There are no uncommitted changes.

---

# 11. What is the Working Tree?

The **working tree** is basically the files you are currently working on.

For example:

```text
healthcare-website/
├── src/
├── public/
├── package.json
└── README.md
```

If you edit:

```text
src/Home.jsx
```

Git notices that the file has changed.

Then:

```bash
git status
```

may show:

```text
modified: src/Home.jsx
```

---

# 12. What is `git add`?

The command:

```bash
git add .
```

means:

> Add the current changes to the staging area.

For example:

```text
You edit Home.jsx
       ↓
Git detects change
       ↓
git add .
       ↓
Change goes to staging
```

The `.` means:

> Add all changed files in the current project.

Example:

```bash
git add .
```

You can also add a specific file:

```bash
git add src/Home.jsx
```

---

# 13. What is Staging?

Git has an important middle step called the **staging area**.

The basic process is:

```text
Working Directory
       ↓
    git add
       ↓
Staging Area
       ↓
   git commit
       ↓
Local Repository
       ↓
   git push
       ↓
GitHub
```

This is one of the most important concepts to understand.

---

# 14. What is `git commit`?

After staging your changes:

```bash
git add .
```

you create a commit:

```bash
git commit -m "update homepage"
```

The process becomes:

```text
Changed files
     ↓
git add .
     ↓
Staging area
     ↓
git commit
     ↓
Local Git history
```

---

# 15. What is `git push`?

The command:

```bash
git push
```

uploads your local commits to the remote repository.

For example:

```bash
git push origin main
```

means:

```text
Take my local main branch
        ↓
Send it to remote named origin
        ↓
Put it into the main branch
```

---

# 16. What is `origin`?

When you clone or connect a project to GitHub, the GitHub repository is usually given the remote name:

```text
origin
```

For example:

```bash
git push origin main
```

means:

```text
origin = GitHub repository
main   = branch
```

So:

```text
git push origin main
```

can be read as:

> Push my `main` branch to the GitHub repository called `origin`.

---

# 17. What is `git remote -v`?

You can see your remote repository using:

```bash
git remote -v
```

You might see:

```text
origin  https://github.com/jainil019/healthcare-website.git (fetch)
origin  https://github.com/jainil019/healthcare-website.git (push)
```

This tells you:

```text
origin
  ↓
https://github.com/jainil019/healthcare-website.git
```

So Git knows where to send your code.

---

# 18. The Most Important Git Workflow

For your project, remember this:

```text
1. Change your code
        ↓
2. git status
        ↓
3. git add .
        ↓
4. git commit -m "describe change"
        ↓
5. git push origin main
```

This is the workflow you will use again and again.

---

# 19. Example: Changing a React Page

Suppose you change:

```text
src/pages/Home.jsx
```

First check:

```bash
git status
```

You may see:

```text
modified: src/pages/Home.jsx
```

Then:

```bash
git add .
```

Then:

```bash
git commit -m "update home page"
```

Then:

```bash
git push origin main
```

Now:

```text
Your computer
      ↓
     Git
      ↓
   GitHub
```

Your changes are online.

---

# 20. Example: Adding a New File

Suppose you create:

```text
src/components/HealthCard.jsx
```

Run:

```bash
git status
```

Git may show:

```text
Untracked files:
  src/components/HealthCard.jsx
```

Then:

```bash
git add .
```

Then:

```bash
git commit -m "add health card component"
```

Then:

```bash
git push origin main
```

---

# 21. What Does "Untracked" Mean?

If Git says:

```text
Untracked files:
```

it means:

> Git sees a new file but Git is not tracking it yet.

Example:

```text
newfile.jsx
```

Git doesn't automatically put every new file into a commit.

You need:

```bash
git add .
```

Then:

```bash
git commit -m "add new file"
```

---

# 22. What Does "Modified" Mean?

If Git says:

```text
modified: src/Home.jsx
```

it means:

> This file was already tracked by Git, but you changed it.

Then:

```bash
git add .
git commit -m "update home page"
git push origin main
```

---

# 23. What Does "Deleted" Mean?

If you delete a tracked file:

```text
Navbar.jsx
```

Git can detect:

```text
deleted: Navbar.jsx
```

Then:

```bash
git add .
git commit -m "remove old navbar"
git push origin main
```

Git will record the deletion.

---

# 24. What Does "Nothing to Commit" Mean?

You received:

```text
nothing to commit, working tree clean
```

This means:

> There are no new changes to save.

For example:

```text
Local files
     ↓
No changes
     ↓
No commit required
```

This is not an error.

---

# 25. What Does "Your Branch Is Up to Date" Mean?

If you see:

```text
Your branch is up to date with 'origin/main'.
```

it means:

```text
Local main
    =
origin/main
```

Your local project and GitHub's `main` branch are synchronized.

---

# 26. Your `touch file.md` Example

You ran:

```bash
touch file.md
```

This creates the file if it doesn't exist.

But if the file already exists, `touch` doesn't necessarily create a new Git change.

You then ran:

```bash
git add .
```

and:

```bash
git commit -m "jainil"
```

Git said:

```text
nothing to commit, working tree clean
```

Why?

Because the file was already tracked and there was no content change.

Remember:

> Git mainly tracks content changes, not simply the fact that you ran `touch`.

---

# 27. Authentication

When you first run:

```bash
git push origin main
```

Git may show:

```text
info: please complete authentication in your browser...
```

This means Git needs permission to access your GitHub account.

You may see a GitHub authentication window:

```text
Connect to GitHub

GitHub
Sign in

Browser/Device
Token

Sign in with your browser
```

For a beginner, choose:

```text
Sign in with your browser
```

Then authenticate with your GitHub account.

---

# 28. Why Does Git Need Authentication?

Imagine Git is trying to upload your project:

```text
Computer
   ↓
Git
   ↓
GitHub
```

GitHub needs to know:

> Who is this person?

and:

> Does this person have permission to upload to this repository?

Authentication answers those questions.

---

# 29. Authentication vs Authorization

These two words are important.

## Authentication

Means:

> Who are you?

Example:

```text
You sign in to GitHub
```

## Authorization

Means:

> What are you allowed to do?

Example:

```text
You are allowed to push to this repository.
```

So:

```text
Authentication
      ↓
Who are you?

Authorization
      ↓
What can you do?
```

---

# 30. GitHub Push Process

When you run:

```bash
git push origin main
```

the process is approximately:

```text
Git
 ↓
Connect to GitHub
 ↓
Check authentication
 ↓
Check repository permission
 ↓
Send commits
 ↓
GitHub receives commits
 ↓
main branch updated
```

---

# 31. `git clone`

If a project already exists on GitHub and you want a copy on your computer:

```bash
git clone https://github.com/USERNAME/REPOSITORY.git
```

For example:

```bash
git clone https://github.com/jainil019/healthcare-website.git
```

This downloads the repository.

Then:

```text
GitHub
   ↓
git clone
   ↓
Your computer
```

---

# 32. `git pull`

Suppose your boss or teammate changes the project on GitHub.

Your local project doesn't automatically receive the change.

You can get the latest changes using:

```bash
git pull origin main
```

This means:

> Download the latest changes from GitHub's `main` branch and update my local branch.

Flow:

```text
GitHub
   ↓
git pull
   ↓
Your computer
```

---

# 33. Push vs Pull

This is extremely important.

## Push

```bash
git push
```

means:

```text
Computer → GitHub
```

You send your changes **to GitHub**.

## Pull

```bash
git pull
```

means:

```text
GitHub → Computer
```

You receive changes **from GitHub**.

Remember:

```text
PUSH = send
PULL = receive
```

---

# 34. Fetch

Another command is:

```bash
git fetch
```

It checks/downloads information about changes from the remote without directly merging those changes into your current working branch.

Simple beginner understanding:

```text
git fetch
↓
Check/download remote information

git pull
↓
Get remote changes and integrate them
```

For your normal project workflow, you will use `pull` more often than `fetch`.

---

# 35. Git Log

You can see previous commits with:

```bash
git log
```

Example:

```text
commit f0270be
Author: jainil019
Message: jainil

commit bddce69
Author: jainil019
Message: Initial commit
```

This is your project's history.

---

# 36. Short Git Log

You can use:

```bash
git log --oneline
```

Example:

```text
f0270be jainil
bddce69 Initial commit
```

This is easier to read.

---

# 37. Git Diff

To see what you changed before committing:

```bash
git diff
```

For example, if you changed:

```text
Home.jsx
```

Git can show you what lines were added or removed.

This is useful before committing.

---

# 38. `.gitignore`

A very important file is:

```text
.gitignore
```

It tells Git which files/folders should not be tracked.

For a React/Node project, you commonly don't want to upload:

```text
node_modules/
```

because it can be extremely large.

You may also ignore:

```text
.env
```

because environment files can contain secrets.

Example:

```text
node_modules/
.env
dist/
```

---

# 39. Never Upload Secrets

Be very careful with:

```text
.env
API keys
passwords
tokens
private keys
database passwords
```

Never commit sensitive information to a public repository.

Bad example:

```text
API_KEY=abc123secret
PASSWORD=myPassword
```

If the repository is public, other people may be able to see it.

---

# 40. Why `node_modules` Is Usually Ignored

When you run:

```bash
npm install
```

Node creates:

```text
node_modules/
```

It can contain thousands of files.

You generally don't need to upload it.

Instead, your project should contain:

```text
package.json
package-lock.json
```

Then another developer can run:

```bash
npm install
```

and recreate:

```text
node_modules/
```

---

# 41. Typical React Project Git Workflow

Suppose your project is:

```text
healthcare-website/
├── src/
├── public/
├── package.json
├── package-lock.json
├── .gitignore
└── README.md
```

You make changes.

Then:

```bash
git status
```

Then:

```bash
git add .
```

Then:

```bash
git commit -m "update healthcare website"
```

Then:

```bash
git push origin main
```

Done.

---

# 42. Working With Your Boss

Suppose your boss gives you a GitHub project.

Your normal process can be:

```text
1. Clone project
2. Open project
3. Install dependencies
4. Run project
5. Make changes
6. Test changes
7. git status
8. git add .
9. git commit
10. git push
```

If your boss or teammate made changes before you start working:

```bash
git pull origin main
```

Then work on the latest version.

---

# 43. Important Team Workflow

Imagine:

```text
Boss
   ↓
GitHub repository
   ↓
Your computer
```

Before starting work:

```bash
git pull origin main
```

Then:

```text
Make changes
```

Then:

```bash
git status
```

Then:

```bash
git add .
```

Then:

```bash
git commit -m "describe changes"
```

Then:

```bash
git push origin main
```

---

# 44. The Golden Rule

Before you start work:

```bash
git pull origin main
```

After you finish your work:

```bash
git add .
git commit -m "describe changes"
git push origin main
```

For a small personal project this is simple.

For a team project, branches and pull requests are often safer.

---

# 45. What is a Pull Request?

A **Pull Request**, or **PR**, is a request to merge your changes into another branch.

Example:

```text
main
  ↑
  |
feature-login
```

You work on:

```text
feature-login
```

Then create a Pull Request:

```text
feature-login
      ↓
Pull Request
      ↓
main
```

Your boss can review the code before merging it.

---

# 46. Why Teams Use Pull Requests

Suppose you directly push everything to `main`.

That can be risky.

Instead:

```text
Developer
   ↓
Feature branch
   ↓
Pull Request
   ↓
Code review
   ↓
Approval
   ↓
main
```

This allows the team to review changes.

---

# 47. Branch Example

Create a branch:

```bash
git checkout -b feature-homepage
```

Now you work on:

```text
feature-homepage
```

Make changes:

```bash
git add .
git commit -m "update homepage"
```

Push the branch:

```bash
git push -u origin feature-homepage
```

Then create a Pull Request on GitHub.

---

# 48. Main Commands You Should Know

## Check status

```bash
git status
```

## Add changes

```bash
git add .
```

## Commit

```bash
git commit -m "message"
```

## Push

```bash
git push origin main
```

## Pull

```bash
git pull origin main
```

## Clone

```bash
git clone URL
```

## See branches

```bash
git branch
```

## Create branch

```bash
git checkout -b branch-name
```

## Change branch

```bash
git checkout branch-name
```

## See commits

```bash
git log --oneline
```

## See remote

```bash
git remote -v
```

## See changes

```bash
git diff
```

---

# 49. A Complete Example

Imagine you want to change your healthcare website.

### Step 1 — Open project

```bash
cd /e/healthscope/healthcare-website
```

### Step 2 — Get latest changes

```bash
git pull origin main
```

### Step 3 — Change code

For example:

```text
src/Home.jsx
```

### Step 4 — Check changes

```bash
git status
```

You might see:

```text
modified: src/Home.jsx
```

### Step 5 — Stage changes

```bash
git add .
```

### Step 6 — Commit

```bash
git commit -m "update home page"
```

### Step 7 — Push

```bash
git push origin main
```

### Step 8 — Check GitHub

Refresh your GitHub repository.

Your changes should appear.

---

# 50. The Four Commands You Should Memorize First

As a beginner, don't try to memorize 100 Git commands.

First memorize these:

```bash
git status
```

```bash
git add .
```

```bash
git commit -m "message"
```

```bash
git push origin main
```

These four commands will handle a large part of your basic workflow.

---

# 51. The Five-Command Daily Workflow

For your current project, remember this:

```bash
git pull origin main
```

Make your changes.

Then:

```bash
git status
```

Then:

```bash
git add .
```

Then:

```bash
git commit -m "describe changes"
```

Then:

```bash
git push origin main
```

In one picture:

```text
       START
         ↓
git pull origin main
         ↓
    Change code
         ↓
     git status
         ↓
      git add .
         ↓
 git commit -m "..."
         ↓
 git push origin main
         ↓
      GitHub
```

---

# 52. What Happens Internally?

When you modify a file:

```text
Home.jsx
```

Git detects:

```text
Modified
```

When you run:

```bash
git add .
```

it goes to:

```text
Staging
```

When you run:

```bash
git commit
```

it becomes part of:

```text
Local Git history
```

When you run:

```bash
git push
```

it goes to:

```text
GitHub
```

So:

```text
Modify
  ↓
Add
  ↓
Commit
  ↓
Push
```

This is the most important Git concept.

---

# 53. Common Mistakes

## Mistake 1

Running:

```bash
git push
```

before committing.

If there are no commits containing your new changes, Git may say there is nothing to push.

Correct:

```bash
git add .
git commit -m "my changes"
git push origin main
```

---

## Mistake 2

Forgetting to pull before team work.

If your teammate changed the repository, first do:

```bash
git pull origin main
```

---

## Mistake 3

Uploading `.env`.

Never upload secrets.

Use:

```text
.gitignore
```

---

## Mistake 4

Uploading `node_modules`.

Usually add:

```text
node_modules/
```

to `.gitignore`.

---

## Mistake 5

Using unclear commit messages.

Avoid:

```bash
git commit -m "update"
```

Prefer:

```bash
git commit -m "fix mobile navbar"
```

---

# 54. What Does "Rejected" Mean?

Sometimes:

```bash
git push origin main
```

may fail with something like:

```text
rejected
```

One common reason is that GitHub has changes that your computer doesn't have.

For example:

```text
GitHub
  ↑
someone else pushed changes
```

Your computer doesn't have those changes.

Usually you first need to synchronize:

```bash
git pull origin main
```

Then resolve any conflicts if Git asks you to.

---

# 55. What is a Merge Conflict?

A merge conflict happens when two people change the same part of a file in incompatible ways.

Example:

Developer A:

```text
<h1>Healthcare</h1>
```

Developer B:

```text
<h1>Healthcare Website</h1>
```

Git may not know which version should remain.

It marks a conflict.

You then manually choose the correct code and commit the result.

Don't panic if you see a conflict. It simply means Git needs you to decide which changes should remain.

---

# 56. GitHub Repository Page

Your GitHub repository page has several useful areas.

### Code

Shows your project files.

### Issues

Used to track bugs/tasks.

### Pull Requests

Used to review proposed changes.

### Actions

Used for automation and CI/CD.

### Settings

Repository configuration.

### Branches

Different development versions.

---

# 57. README.md

A file named:

```text
README.md
```

usually explains the project.

It can contain:

```markdown
# Healthcare Website

A healthcare website built using React.

## Technologies

- React
- JavaScript
- CSS

## Installation

npm install

## Run

npm run dev
```

GitHub automatically displays README files on the repository page.

---

# 58. What is Markdown?

Markdown is a simple text formatting language.

For example:

```markdown
# Healthcare Website

## Features

- Home page
- About page
- Contact page
```

GitHub displays it as formatted content.

Common Markdown:

```markdown
# Heading 1

## Heading 2

### Heading 3

**Bold**

*Italic*

- List item

1. Numbered item

`code`
```

---

# 59. GitHub Is More Than File Storage

GitHub is not just:

```text
Upload files
```

It can also be used for:

```text
Code collaboration
Version control
Code review
Issues
Pull requests
Project management
CI/CD
Documentation
Releases
Team development
```

---

# 60. What You Need for Your Job

You do **not** need to know every advanced Git command before starting your project.

For your current work, focus on:

```text
Git
├── Repository
├── Branch
├── Status
├── Add
├── Commit
├── Push
├── Pull
├── Clone
├── Remote
├── Pull Request
└── Merge
```

Then learn advanced Git when your project requires it.

---

# 61. Your Beginner Cheat Sheet

```text
CHECK CURRENT STATE
git status

GET LATEST CODE
git pull origin main

ADD ALL CHANGES
git add .

COMMIT CHANGES
git commit -m "describe changes"

UPLOAD TO GITHUB
git push origin main

SEE REMOTE
git remote -v

SEE BRANCH
git branch

SEE COMMIT HISTORY
git log --oneline

SEE CODE CHANGES
git diff

CREATE BRANCH
git checkout -b branch-name

SWITCH BRANCH
git checkout branch-name
```

---

# 62. Your Exact Workflow for Healthcare Website

When your boss says:

> "Change the homepage."

You should do:

```bash
cd /e/healthscope/healthcare-website
```

Then:

```bash
git pull origin main
```

Make the homepage changes.

Then:

```bash
git status
```

Check what changed.

Then:

```bash
git add .
```

Then:

```bash
git commit -m "update healthcare homepage"
```

Then:

```bash
git push origin main
```

Finally, refresh GitHub.

---

# 63. If Your Boss Says "Upload Your Work"

Do:

```bash
git status
git add .
git commit -m "update project"
git push origin main
```

---

# 64. If Your Boss Says "Get the Latest Code"

Do:

```bash
git pull origin main
```

---

# 65. If Your Boss Says "Download This Project"

Usually:

```bash
git clone <repository-url>
```

---

# 66. If Your Boss Says "Create a New Feature"

A safer team workflow is:

```bash
git pull origin main
git checkout -b feature-name
```

Make your changes.

Then:

```bash
git add .
git commit -m "add feature"
git push -u origin feature-name
```

Then create a Pull Request.

---

# 67. Final Mental Model

Remember Git as a series of boxes:

```text
┌──────────────────────┐
│   Your Project       │
│   Working Directory  │
└──────────┬───────────┘
           │
           │ git add .
           ↓
┌──────────────────────┐
│   Staging Area        │
└──────────┬───────────┘
           │
           │ git commit
           ↓
┌──────────────────────┐
│   Local Repository    │
└──────────┬───────────┘
           │
           │ git push
           ↓
┌──────────────────────┐
│      GitHub           │
│   Remote Repository   │
└──────────────────────┘
```

And the opposite direction:

```text
GitHub
   │
   │ git pull
   ↓
Your computer
```

---

# 68. The Most Important Thing to Remember

If you remember only one workflow, remember this:

```bash
git pull origin main
```

**Work on your project**

```bash
git status
```

```bash
git add .
```

```bash
git commit -m "describe what I changed"
```

```bash
git push origin main
```

In simple English:

```text
PULL
↓
Get latest project

WORK
↓
Change code

STATUS
↓
See changes

ADD
↓
Prepare changes

COMMIT
↓
Save changes locally

PUSH
↓
Upload changes to GitHub
```

That is the core Git/GitHub workflow you need as a beginner developer.
