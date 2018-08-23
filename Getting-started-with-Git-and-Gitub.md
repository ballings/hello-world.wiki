[Excellent overview of the workflow](https://guides.github.com/introduction/flow/)

[Hello world - example of the workflow using point and click on GitHub](https://guides.github.com/activities/hello-world/)

[Git handbook](https://guides.github.com/introduction/git-handbook/)

Hello world - example of the workflow using Git:

First, make the repo on GitHub, and call it hello-world, and make sure to have a readme
Then in your terminal:

```
# download a repository on GitHub.com to our machine
git clone https://github.com/me/repo.git

# change into the `repo` directory
cd repo

# create a new branch to store any new changes
git branch my-branch

# switch to that branch (line of development)
git checkout my-branch

# make changes, for example, edit `file1.md` and `file2.md` using the text editor

# stage the changed files
git add file1.md file2.md

# take a snapshot of the staging area (anything that's been added)
git commit -m "my snapshot"

# push changes to github
git push --set-upstream origin my-branch
```
