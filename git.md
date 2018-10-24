* `git commit --amend --author "<new_name>"`
* Squash commits `git rebase HEAD~<number_of_commits> -i`
* Remove a file from being tracked: `git update-index --skip-worktree <file>`
* Re-add a file to being tracked: `git update-index --no-skip-worktree <file>`
