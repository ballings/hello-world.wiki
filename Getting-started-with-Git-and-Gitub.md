[Excellent overview of the workflow](https://guides.github.com/introduction/flow/)

[Hello world - example of the workflow using point and click on GitHub](https://guides.github.com/activities/hello-world/)

[Git handbook](https://guides.github.com/introduction/git-handbook/)

### Hello world - example of the workflow using Git:

First, make the repo on GitHub, and call it hello-world, and make sure to have a README.md file.
Then in your terminal:

```
# download the repository from GitHub.com to your machine. Don't forget to change the URL to your account.
git clone https://github.com/ballings/hello-world.git

# change into the `repo` directory
cd repo

# create a new branch, called my-feature, to store any new changes
git branch my-feature

# switch to that branch (line of development)
git checkout my-feature

# make changes, for example, edit `README.md` using the text editor

# stage the changed files
git add README.md 

# take a snapshot of the staging area (anything that's been added)
git commit -m "my snapshot of the feature I am working on"

# push changes to github
git push --set-upstream origin my-feature
```
