# Git as a version management system

### Version control system:

A Version Control System (VCS) keeps track of the status of the codebase when it is saved by saving we mean pushing to the repository in Git. By keeping track of the codebase, it allows you to revert files back to a previous state, revert the entire project back to a previous state, review changes made over time, see who last modified something that might be causing a problem, who introduced an issue and when, and more.

### Git
Git is an open source distributed version control system, widely used by developers in the projects. GitHub ,BitBucket, GitLab can be used with Git. It makes it easier to work on the project as a group. To understand Git, you need to first understand the concept of repository. 


#### Repository 
It is the collection of the codebase. There are two kinds of repositories:

1- Local: The code on your computer

2- Remote: The code on an online website such as GitHub ,BitBucket, GitLab

But there are couple of more steps to save your code to these repositories, because you can't just `cmd+S` and save the code to your local repository. Now let's get into Working Directory and Staging Area to show you how it works.

#### Working Directory and Staging Area
When you first open your code and start working on it, you are basically coding on your working directory. Git doesn't keep track of this area. If you save any of the work by `cmd+S`, you can find it on your local the next time you open it but you can't keep track of the past works you have done. Let's assume you want to revert back, too bad, you can't. So what do you need to do?
First you need a local repository, type this command to create one:

`git init`

Once you are done with your changes in the codebase you need to add these changes to the staging area. To add all the files:

`git add .`

Now it on the staging area, you can check the status of the files with:

`git status`

#### Push/Pull

Now your changes are on the staging are what to do next?
You need to add a meaningful message to your changes and put them on to your local repository, this action is called committing.
So you need to add a commit message:

`git commit -m "First commit"`

You are almost there. Now the changes are on your local repository. You can use version control on your local. But what happens if you lose your computer or if you want to share your code with somebody else. You need to upload your code somewhere online a.k.a to your remote repository, this action is called `push`:

`git push`

And if someone else changes this remote you need to get all the changes into your local:

`git pull`

#### Cheatsheet:
To commit:

`git checkout -b <branch_name>`

`git add .`

`git commit -m "Commit message"`

`git push origin <branch_name>`

To merge master into the branch:

`git merge master`

#### Useful links:
- [Git For Ages 4 And Up](https://youtu.be/1ffBJ4sVUb4)
- [How to Write a Git Commit Message](https://cbea.ms/git-commit/)



# Wikidata

Wikidata is a data storage for semantic web.