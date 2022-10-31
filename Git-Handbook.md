- Set up Git with your name:

`git config --global user.name <full-Name>`

- Set up Git with your email:

`git config --global user.email <email-address>`

- Status of the repo on Git:

`git status`

- Create a new and switch to that branch:

`git checkout -b <branch_name>`

- Switch the existing branch:

`git checkout <branch_name>`

- See branch list:

`git branch --list`

- Add all files to the staging area:

`git add .`

- Commit with a commit message:

`git commit -m "Commit message"`

- Push to the remote branch:

`git push origin <branch_name>`

- Get all the updates from the remote repository, including new branches:

`git fetch`

- Get new updates from the remote and merge it to your local branch:

`git pull`

- Merge master into the branch:

`git merge master`

- See the Git history:

`git log`

`git log -- oneline` - see only one line

- See the unstaged changes on the current branch:

`git diff`

- See the staged changes:

`git diff --staged`

- Compare two branches:

`gif diff <branch1> <branch2>`

- Delete branch locally:

`git branch -d <branch_name>`

- Delete branch remotely

`git push origin --delete <remote_branch_name>`

- Undo commits:

`git revert <commit_id>` - shift + q to exit




## For signing a commit: 
[About commit signature, Github Docs](https://docs.github.com/en/authentication/managing-commit-signature-verification/about-commit-signature-verification)

If gpg failed after that:

`brew upgrade gnupg`

`brew link --overwrite gnupg`

`brew install pinentry-mac`

`echo "pinentry-program /opt/homebrew/bin/pinentry-mac" >> ~/.gnupg/gpg-agent.conf killall gpg-agent`

`git config --global gpg.program gpg`

`git config --global commit.gpgsign true  # if you want to sign every commit`

For [more](https://stackoverflow.com/questions/39494631/gpg-failed-to-sign-the-data-fatal-failed-to-write-commit-object-git-2-10-0) info.




## Useful links:
- [Git For Ages 4 And Up](https://youtu.be/1ffBJ4sVUb4)
- [How to Write a Git Commit Message](https://cbea.ms/git-commit/)
