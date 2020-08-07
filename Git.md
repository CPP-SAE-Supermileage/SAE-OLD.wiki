# Using Git

This page will walk you through using git for this project. The guide will be broken into two sections, [using git with GitHub Desktop](#-using-git-with-github-desktop) and [using git with the command line](#-using-git-with-the-command-line)

## Using Git with GitHub Desktop

Download and install GitHub desktop from [here](https://desktop.github.com/). Make sure you log in with the GitHub account that you use to acess the SAE repos. 

### Cloning a Repository

![](images/desktopClone.gif)

To clone a repo for use, click on the "Current repository" button in the upper left. You can select a repo from your account (as shown above) or enter the git url for the repo.

### Creating a new Branch

![](images/desktopBranch.gif)

When creating a branch for updates and fixes, **always** base it off the master branch. To create a new branch open the branch menu at the top and select "New branch....". If you have already made changes on the master branch, you will be asked if you want to move these changes to your new branch. **NOTE: When creating new branches, the names should be in all lowercase with hyphens seperating the words, ex. new-branch. Branch names should either describe what was changed or be your name-dev for the SAE repo.** Once the branch has been created, the name of the branch should be present in the "Current branch" tab at the top. Any new changes will be recorded in this branch.

### Commiting Changes

![](images/desktopCommit.gif)

Once changes have been made in an editor (such as Visual Studio Code which can be opened from GitHub desktop) they will be listed on the left side of the application. Clicking on a changed file will bring up the changes in the main window. Once the changes have been been recorded, you can type the commit message in the "Summary (required)" field describing what changes have been made. Then click "Commit to \<branch>" button at the bottom.

### Pushing Changes

![](images/desktopPushing.gif)

Once your changes have been committed as outlined above, you'll need to push your branch. If this is new branch, the tab on the right should show "Publish branch". If this is a prexisting branch it will say "Push origin"

## Using Git with the Command Line

Download and install git from [here](https://git-scm.com/downloads). Verify the installation by typing `git` in the command line (terminal on a Mac). The code for this tutorial is designed for Windows but should be the same as on Mac and Linux. **NOTE: Portions of code in angled brackets, like \<your-url> should be replaced, brackets and all, with the variable referenced.**

### Cloning a Repository

![](images/cmdClone.gif)

To clone a repository you'll need to get the repository's git url. This can be done from the github page as shown above. Clicking the clipboard icon next to the url will copy the git url to your clipboard. Next, navigate to the folder where you want to clone the repo to and run the command `git clone <git-url>`. This should create a folder named after the git repo's name. Navigate into this folder to run git commands for this repo.

### Creating a new Branch

![](images/cmdBranch.png)

To create a new branch with git commands, first run the `git branch`. The branch that is highlighted with an asterick (`*`) next to it is your current branch. When creating a branch to add features or fix bugs, make sure that you base your new branch off master (make sure master is your current branch. See [Changing-Branches] for more information). To create the new branch run the command `git checkout -b <your-branch-name>`.  

### Commiting Changes



### Pushing Changes
