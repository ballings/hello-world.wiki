### Installing and setting up Git

### Creating a repo on GitHub and high-level overview of the workflow

[Excellent overview of the workflow](https://guides.github.com/introduction/flow/)

[Hello world - example of the workflow using point and click on GitHub](https://guides.github.com/activities/hello-world/)

### Hello world - example of the workflow using Git:

[Git handbook](https://guides.github.com/introduction/git-handbook/)

Before starting this part, make sure your made a repo on GitHub, called hello-world, and make sure to have a README.md file.
Then in your terminal:

```
# go to the folder on your computer where you want to store the repo (e.g., document folder)
cd documents

# download the repository from GitHub.com to your machine. Don't forget to change the URL to your account.
git clone https://github.com/ballings/hello-world.git

# the git clone command has done two things:
# 1 created a folder, called hello-world and downloaded all the documents
# 2 stored the url that we gave to git clone and labeled that url as 'origin'

# change into the `repo` directory
cd repo

# check the url assigned to the alias/label 'origin'
git remote --verbose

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

### Extra things to do when you are cloning a private, as opposed to public repo