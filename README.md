# Git Version Control - Lab 2

## Project Description

This lab demonstrates basic Git operations including branching, merging, tagging, and ignoring files. The goal is to practice working with local and remote repositories using Git and GitHub.

---

## Step 1: Create Local Repository

First, a new project was created on the local machine and initialized as a Git repository.

```
mkdir lab2
cd lab2
git init
```

Create a README file and commit it.

```
echo "# Lab2 Project" > README.md
git add .
git commit -m "Initial commit"
```

Connect the local repository with the remote GitHub repository.

```
git remote add origin https://github.com/yousef-abo-elatta/lab_2.git
git push -u origin master
```

---

## Step 2: Create Branches

Two branches were created: **dev** and **test**.

### Create dev branch

```
git checkout -b dev
```

Create a file in dev branch.

```
echo "This is dev branch" > dev.txt
git add dev.txt
git commit -m "Add dev file"
git push origin dev
```

---

### Create test branch

```
git checkout -b test
```

Create a file in test branch.

```
echo "This is test branch" > test.txt
git add test.txt
git commit -m "Add test file"
git push origin test
```

---

## Step 3: Merge Branches

Return to the main branch and merge the changes.

```
git checkout master
git merge dev
git merge test
git push origin master
```

---

## Step 4: Delete Branches

### To Delete branches locally

```
git branch -d dev
git branch -d test
```

### To Delete branches remotely

```
git push origin --delete dev
git push origin --delete test
```

---

## Step 5: To Switch Branch Without Committing Changes

If there are uncommitted changes, they can be saved temporarily using:

```
git stash
git checkout branch_name
```

To restore the changes:

```
git stash pop
```

---

## Step 6: Create Annotated Tag

Create an annotated tag named **v1.7**.

```
git tag -a v1.7 -m "version 1.7"
```

Push the tag to the remote repository.

```
git push origin v1.7
```

---

## Step 7: To List Tags

```
git tag
```

---

## Step 8: To Delete Tag

Delete the tag locally.

```
git tag -d v1.7
```

Delete the tag from the remote repository.

```
git push origin --delete v1.7
```

---

## Step 9: Add Image to README

```
![Cup Image](finalll_cup.png)
```
![Cup Image](finalll_cup.png)
---

