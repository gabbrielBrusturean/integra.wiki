This project uses GitHub for version control and collaboration.

Each student should work on a separate branch, push their changes to GitHub, and open a Pull Request when the task is ready for review.

---

## 1. Clone the Repository

Clone the repository on your computer:

```bash
git clone <repository-url>
```

Enter the project folder:

```bash
cd <repository-folder>
```

---

## 2. Get the Latest Version of the Project

Before starting work, always update your local `main` branch:

```bash
git checkout main
git pull origin main
```

This makes sure you start from the latest version of the project.

---

## 3. Create a Branch for Your Work

Create a new branch before making changes:

```bash
git checkout -b <branch-name>
```

Do not make changes directly on `main`.

---

## 4. Make Your Changes

Edit the files needed for your task.

After making changes, check the current status:

```bash
git status
```

To see the actual changes inside the files:

```bash
git diff
```

---

## 5. Add the Changed Files

Add all changed files:

```bash
git add .
```

Or add only a specific file:

```bash
git add path/to/file
```

---

## 6. Commit Your Changes

Create a commit with a clear message:

```bash
git commit -m "Describe what you changed"
```

Example:

```bash
git commit -m "Add event service"
```

---

## 7. Push Your Branch to GitHub

Initially to push your branch to GitHub:

```bash
git push origin <branch-name>
```

After this, your branch will be visible on GitHub. And you can use the command:

```bash
git push
```

---

## 8. Open a Pull Request

Go to the repository page on GitHub.

GitHub will usually show a button like:

```text
Compare & pull request
```

Open a Pull Request from your branch into `main`.

In the Pull Request description, briefly explain:

- what you changed
- what task you worked on
- anything important for the reviewer to know

Example:

```md
## What changed

- Added the event service
- Added basic methods for listing events
- Updated related documentation

## Notes

No database changes were made.
```

---

## 9. Wait for Review

After opening the Pull Request, wait for review.

Do not merge your own Pull Request unless you are explicitly allowed to do so.

If changes are requested, update your local branch, commit again, and push:

```bash
git add .
git commit -m "Update changes based on review"
git push origin <branch-name>
```

The Pull Request will update automatically.

---

## 10. Update Your Branch if Needed

If `main` changed while you were working, update your branch:

```bash
git checkout main
git pull origin main
git checkout <branch-name>
git merge main
```

If there are conflicts, fix them manually in the files, then run:

```bash
git add .
git commit -m "Resolve merge conflicts"
git push origin <branch-name>
```

---

## 11. After the Pull Request Is Merged

After your Pull Request is merged, update your local `main`:

```bash
git checkout main
git pull origin main
```

You can delete the old local branch:

```bash
git branch -d <branch-name>
```

---

## Useful Commands

```bash
git status
```

Shows which files were changed.

```bash
git diff
```

Shows the actual changes inside files.

```bash
git add .
```

Adds all changed files before committing.

```bash
git commit -m "Message"
```

Saves your changes locally.

```bash
git push origin <branch-name>
```

Uploads your branch to GitHub.

```bash
git pull origin main
```

Downloads the latest changes from `main`.

---

## Important Rules

- Do not work directly on `main`.
- Do not push directly to `main`.
- Use one branch per task.
- Commit only related changes together.
- Push your branch before opening a Pull Request.
- Open a Pull Request when your work is ready.
- Wait for review before merging.
- Update your branch if `main` changed.