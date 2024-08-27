### Note: Git and GitHub have recently changed the term master to main.

### GitHub:

Create a free user account on GitHub:[https://github.com/](https://github.com/)

### Installing and setting up Git

Check if git is already installed on your system:
```
git --version
```
If not, download and install Git:
[https://git-scm.com/download/](https://git-scm.com/download/)

See all your configurations:
```
git config --list
```

These configurations are stored in multiple documents: one at the user level and one at the repository level.

Configure your Git installation at the user level:

```
# add your GitHub user and email
git config --global user.name 'Firstname Lastname'
git config --global user.email 'you@you.com'
git config --global core.editor nano

# add color:
git config --global color.ui true

# See the file:
cd ~
cat .gitconfig

```

In 2020-2021 GitHub has switched to personal access tokens (PATs) for authentication from git. Previously one could simply enter one's GitHub account handle and password when pushing to GitHub, but that does not work anymore. Instead of a password, users now have to use a PAT. A PAT can be obtained as explained [here](https://docs.github.com/en/github/authenticating-to-github/creating-a-personal-access-token). Since we don't want to enter the PAT every time when we access GitHub we want to store the PAT on our disk so that authentication happens automatically. The process is described in detail [here](https://git-scm.com/book/en/v2/Git-Tools-Credential-Storage) and the command that we need to run is the following: 
```
git config --global credential.helper 'store --file ~/.my-credentials'
```
We can then again check the config file. We will see a new section entitled 'credential':
```
cat ~/.gitconfig
```

The next time when we push to GitHub we will be asked to type our account handle and PAT. From then on the account handle and PAT will be stored in the credentials file. We can see the contents of the file as follows:
```
cat ~/.my-credentials
```
Note that this is stored as plain text (not encrypted). There are ways to encrypt this using an external program, but this is out of the scope of this class.

### Creating a repo on GitHub

In this document we will create a new GitHub repository called hello-world. 

After logging into your account click `New repository'.

![](https://github.com/ballings/hello-world/blob/master/new_repository.png)

Next fill out the form as follows (note the typo in the repo name).

![](https://github.com/ballings/hello-world/blob/master/new_repo_screen.png)


###  High-level overview of the workflow

Before starting this part, make sure you have created the hello-world repo on GitHub, and make sure to have a README.md file.

First time getting all the documents from GitHub (cloning):

The first thing we need to do is to get the repository URL as follows:

![](https://github.com/ballings/hello-world/blob/master/clone.png)


Then open a new shell and type the following commands: 

```
# go to the folder on your computer where you want to store the repo (e.g., document folder)
cd documents

# download the repository from GitHub.com to your machine. Don't forget to change the URL to your account.
git clone https://github.com/ballings/hello-world.git
```

See your repo config file (after creating it):
```
cat /Users/mballin2/documents/hello-world/.git/config
```

Once the repo is cloned the following diagram outlines the workflow. Step 1 would be useless if you execute it immediately after cloning, because we just received the most up to date information in the cloning process. Step 1 gets the latest information from the remote (on GitHub) master branch (actually all remote branches, but ignore that for now) with the fetch command, and merges that information with the local (on your computer) master branch with the merge command. In step 2 we create a feature branch (aka topic branch). We want a name for this branch that is representative of what we are working on. If the branch already exists then we can merge the master into the feature branch. We want to keep a trail of our changes (so we can revert to previous versions - version control) and therefore we need to commit theses changes with commit messages to the feature branch. Once we are done we go to step 3 in which we push our branch to GitHub (aka origin, or remote). Once our feature branch is on GitHub and we do not expect to update it anymore, we want to merge it into the master in step 4. This is called a pull request. This means that we request the owner of the repo (which can be yourself) to pull (other word for merge) into the master.

This workflow holds if other people who are working with you in this repo agree not to commit to the feature_x branch. A smart move to avoid unintended commits to this branch is to add your name in the branch, e.g., feature_x_john.

![](https://github.com/ballings/hello-world/blob/master/workflow.png)


**Step 1**: Suppose you have cloned the repo a while ago, and others have made changes to the repo. You can simulate this by going to, for example, the readme file on GitHub and manually adding some text (for example, write 'Somebody else made this change.') 

![](https://github.com/ballings/hello-world/blob/master/manually_changing_readme.png)


Then, to download the latest data to your computer, this is what you would do in terminal:

```
# Change directory to the repo
cd hello-world

# fetch all branches of the origin
git fetch origin

# see all the branches
git branch --all

# see the differences between our local copy and the fetched branch
git diff master origin/master

# merge the remote master branch with our local master branch
git merge origin/master master

#see the commit messages:
git log --oneline master

```


**Step 2 and 3:** To create a new branch, make changes and push them to GitHub, go to your terminal and do the following:

```
# change into the `hello-world` directory
cd hello-world

# create a new branch, called my-feature, to store any new changes
git branch my-feature

# switch to that branch (line of development)
git checkout my-feature

# make changes, for example, edit `README.md` using the text editor

# see what is happening
git status

# stage the changed files
git add README.md 

# see what is happening
git status

# take a snapshot of the staging area (anything that's been added)
git commit -m "my snapshot of the feature I am working on"

# see what is happening
git status

# push changes in my-feature to github
git push https://github.com/ballings/hello-world.git my-feature

# a shorter way of doing this push to github is
git push origin my-feature

# We can do that because the git clone command has done two things:
# 1 created a folder, called hello-world and downloaded all the documents
# 2 stored the url that we gave to git clone and labeled that url as 'origin'
# check the url assigned to the alias/label 'origin'
git remote --verbose

```



**Step 4**:
### Pull Requests

The next step is to create a pull request (request to review your code and merge it in the master on GitHub), and once it is accepted by the team you can delete your ``my-feature`` branch. 

The following text is from [https://guides.github.com/introduction/flow/](https://guides.github.com/introduction/flow/).

**Open a Pull Request**

Pull Requests initiate discussion about your commits. Because they're tightly integrated with the underlying Git repository, anyone can see exactly what changes would be merged if they accept your request.

You can open a Pull Request at any point during the development process: when you have little or no code but want to share some screenshots or general ideas, when you're stuck and need help or advice, or when you're ready for someone to review your work. By using GitHub's @mention system in your Pull Request message, you can ask for feedback from specific people or teams, whether they're down the hall or ten time zones away.

**Discuss and review your code**

Once a Pull Request has been opened, the person or team reviewing your changes may have questions or comments. Perhaps the coding style doesn't match project guidelines, the change is missing unit tests, or maybe everything looks great and props are in order. Pull Requests are designed to encourage and capture this type of conversation.

You can also continue to push to your branch in light of discussion and feedback about your commits. If someone comments that you forgot to do something or if there is a bug in the code, you can fix it in your branch and push up the change. GitHub will show your new commits and any additional feedback you may receive in the unified Pull Request view.

Merge
Now that your changes have been discussed and you have verified that they do not break anything, it is time to merge your code into the master branch.

Once merged, Pull Requests preserve a record of the historical changes to your code. Because they're searchable, they let anyone go back in time to understand why and how a decision was made.

Let's now create a pull request:

Everything is explained here: [https://guides.github.com/activities/hello-world/#pr](https://guides.github.com/activities/hello-world/#pr). I will summarize the steps here:

* Step 1. Go to the **Pull requests** tab
* Step 2. In **Example Comparisons** select the ``my-feature`` branch you made to compare with master
* Step 3. Look over your changes in the diffs on the Compare page, make sure they’re what you want to submit.
* Step 4. When you’re satisfied that these are the changes you want to submit, click the big green **Create Pull Request** button.
* Step 5. Give your pull request a title and write a brief description of your changes.
* Step 6. When you’re done with your message, click **Create pull request**
* Step 7: Wait for team members to review and comment. 
* Step 8: Once everyone agrees that it's time to merge, click the green **Merge pull request** button to merge the changes into master. If this button is red, and says something like *This pull request cannot be automatically merged.*, which means that this pull request was updated in the meantime. See below for what to do in this situation.
* Step 9: Click **Confirm merge**
* Step 10: Go ahead and delete the ``my-feature`` branch on GitHub, since its changes have been incorporated, with the **Delete branch** button in the purple box.
* Step 11: Next, checkout another branch (e.g., ``git checkout master``) and delete the ``my-feature`` branch locally using ``git branch -d my-feature`` or ``git branch --delete my-feature``

In step 8, you might have gotten *This pull request cannot be automatically merged.*. It means that this pull request was updated in the meantime. You can fix this by merging the origin's master branch into the feature branch. Take the following steps:

```
#fetch
git fetch origin

# make sure you are on my-feature
git checkout my-feature

# merge
git merge origin/master

# You'll see something like this:
# Auto-merging README.md
# CONFLICT (content): Merge conflict in README.md

# Then fix the file manually in your editor

# Commit
git commit -m "explain what you fixed"

# Push
git push origin my-feature

#Then get your reviewer to look at it again

```


### Tips:
* always fetch before you work, every morning
* fetch before you push
* fetch often
* Why are changes in one branch visible in another? Git becomes much easier to use when you realize that a branch is a pointer to a commit. If a change is not committed it does not belong to any branch.
* Git prompt: [https://thucnc.medium.com/how-to-show-current-git-branch-with-colors-in-bash-prompt-380d05a24745](https://thucnc.medium.com/how-to-show-current-git-branch-with-colors-in-bash-prompt-380d05a24745)
* How do I restore a previous version as a new commit in Git? Checkout a commit as explained here: [https://stackoverflow.com/questions/44727750/how-do-i-restore-a-previous-version-as-a-new-commit-in-git](https://stackoverflow.com/questions/44727750/how-do-i-restore-a-previous-version-as-a-new-commit-in-git)