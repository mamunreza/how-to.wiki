Delete the last 1 commit locally

`git reset --soft HEAD~`

Changing the Most Recent Commit

`git commit --amend -m "New commit message."`

Branch from a previous commit using Git

`git branch branch_name <commit-hash>`

`git checkout -b branch_name <commit-hash or HEAD~3>`

Add/Create branch

`git branch <branch_name>`

Switch branch

`git checkout <branch_name>`

Delete branch

`git branch -D the_local_branch`

`git push origin :the_remote_branch`