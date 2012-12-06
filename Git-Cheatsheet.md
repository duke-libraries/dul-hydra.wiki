Create new branch

    git checkout -b newbranch (local only)
    git checkout -b newbranch origin/newbranch (local and track in remote)

Delete a branch

    git branch -d branchname (fully merged or in HEAD)
    git branch -D branchname (force)
    git push origin --delete branchname (delete local and remote)