# Basic Git Commands

This README provides a quick reference for essential Git commands used in day-to-day development.

---

## 1. Initialize a Repository
```bash
git init
```
Initializes a new Git repository in the current directory.

---

## 2. Clone a Repository
```bash
git clone <repository-url>
```
Creates a local copy of a remote repository.

---

## 3. Check Repository Status
```bash
git status
```
Shows the status of your working directory and staging area.

---

## 4. Add Files to Staging Area
```bash
git add <file-name>
# or
git add .
```
Stages changes for commit.

---

## 5. Commit Changes
```bash
git commit -m "Your commit message"
```
Saves staged changes with a message.

---

## 6. View Commit History
```bash
git log
```
Displays the commit history of the repository.

---

## 7. Create and Switch Branches
```bash
git branch <branch-name>
git checkout <branch-name>
# or
git switch <branch-name>
```
Creates and moves to a new branch.

---

## 8. Pull Latest Changes
```bash
git pull
```
Fetches and merges changes from the remote repository.

---

## 9. Push Changes
```bash
git push origin <branch-name>
```
Uploads your commits to the remote repository.

---

## 10. Merge Branches
```bash
git checkout <target-branch>
git merge <source-branch>
```
Merges changes from one branch into another.

---

## 11. Discard Local Changes
```bash
git checkout -- <file-name>
# or
git reset --hard
```
Reverts changes in your working directory.

---

## 12. Remove Files
```bash
git rm <file-name>
```
Removes a file from the working directory and stages the deletion.

---

## 13. Set Remote Repository
```bash
git remote add origin <repository-url>
```
Links your local repo to a remote GitHub repository.

---

## Uploading This README to GitHub
1. Create a GitHub repo.
2. Initialize Git (if not already):
   ```bash
   git init
   ```
3. Add and commit the README:
   ```bash
   git add README.md
   git commit -m "Add basic Git commands README"
   ```
4. Add remote:
   ```bash
   git remote add origin <your-repo-url>
   ```
5. Push to GitHub:
   ```bash
   git push -u origin main
   ```

Your README is now uploaded to GitHub!

