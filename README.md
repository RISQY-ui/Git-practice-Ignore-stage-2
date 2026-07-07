# Git Practice: `.gitignore` - Stage 2

Learn how to use `.gitignore` to prevent sensitive files and unnecessary directories from being tracked and uploaded to GitHub.

---

# Overview

This practice introduces the basic Git workflow and demonstrates how to use the `.gitignore` file to exclude confidential information and large directories from version control.

---

# 1. Git Basics (Project Workflow)

## Navigate to a Project Directory

```bash
cd project-name
```

Moves into the project directory.

---

## List Files and Directories

```bash
ls
```

Displays the files and folders in the current directory.

---

## Check the Current Branch

```bash
git branch
```

Shows the active Git branch.

---

## Stage a Specific File

```bash
git add file-name
```

Stages a specific file for the next commit.

---

## Stage All Changes

```bash
git add .
```

Stages all modified and newly created files.

---

## Commit Changes

```bash
git commit -m "Commit message"
```

Creates a new commit containing the staged changes.

---

## Check Repository Status

```bash
git status
```

Displays the current status of the working directory and staging area.

> **Best Practice:** Always run `git status` before using `git add` or `git commit` to review your changes.

---

# 2. Using `.gitignore`

The `.gitignore` file tells Git which files and directories should not be tracked.

---

## Create a `.gitignore` File

```bash
touch .gitignore
```

Creates a new `.gitignore` file in the project directory.

---

## Edit the File

```bash
nano .gitignore
```

Opens the file using the Nano text editor.

After editing:

- Press **Ctrl + O** to save.
- Press **Enter** to confirm.
- Press **Ctrl + X** to exit Nano.

---

## Example

```gitignore
.env
vendor/
node_modules/
```

Git will ignore these files and directories during version control.

---

# Why Use `.gitignore`?

Using `.gitignore` helps keep your repository clean and secure by excluding:

- Sensitive files (such as `.env`)
- Dependency directories (`vendor/`, `node_modules/`)
- Generated or temporary files
- Files that should not be shared with collaborators

---

# Workflow Summary

1. Navigate to the project directory.
2. Check the repository status.
3. Stage the required files.
4. Commit the changes.
5. Create and configure a `.gitignore` file.
6. Exclude sensitive files and large directories from Git tracking.

---

# Conclusion

Understanding Git basics and using `.gitignore` effectively are essential skills for managing professional software projects. By excluding sensitive information and unnecessary files from version control, developers can maintain cleaner repositories, improve collaboration, and reduce the risk of exposing confidential data.
