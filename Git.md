**Delete the last 1 commit locally**

`git reset --soft HEAD~`

**Changing the Most Recent Commit**

`git commit --amend -m "New commit message."`

**Branch from a previous commit using Git**

`git branch branch_name <commit-hash>`

`git checkout -b branch_name <commit-hash or HEAD~3>`

**Add/Create branch**

`git branch <branch_name>`

**Switch branch**

`git checkout <branch_name>`

**Delete branch**

`git branch -D the_local_branch`

`git push origin :the_remote_branch`

**Check user status (run from git bash)**

`git log --shortstat --pretty="%cE" | sed 's/\(.*\)@.*/\1/' | grep -v "^$" | awk 'BEGIN { line=""; } !/^ / { if (line=="" || !match(line, $0)) {line = $0 "," line }} /^ / { print line " # " $0; line=""}' | sort | sed -E 's/# //;s/ files? changed,//;s/([0-9]+) ([0-9]+ deletion)/\1 0 insertions\(+\), \2/;s/\(\+\)$/\(\+\), 0 deletions\(-\)/;s/insertions?\(\+\), //;s/ deletions?\(-\)//' | awk 'BEGIN {name=""; files=0; insertions=0; deletions=0;} {if ($1 != name && name != "") { print name ": " files " files changed, " insertions " insertions(+), " deletions " deletions(-), " insertions-deletions " net"; files=0; insertions=0; deletions=0; name=$1; } name=$1; files+=$2; insertions+=$3; deletions+=$4} END {print name ": " files " files changed, " insertions " insertions(+), " deletions " deletions(-), " insertions-deletions " net";}'`

**Refresh branches and sync with remote**

`git fetch --prune`
`git remote prune origin --dry-run`
(remove the --dry-run option to actually delete the local branches)
