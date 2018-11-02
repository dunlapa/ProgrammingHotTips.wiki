* `git commit --amend --author "<new_name>"`
* Squash commits `git rebase HEAD~<number_of_commits> -i`
* Merge and Squash in one command: `git merge --squash <branch>`
* Remove a file from being tracked: `git update-index --skip-worktree <file>`
* Re-add a file to being tracked: `git update-index --no-skip-worktree <file>`
* Commit chunks of a file
  * `git add --interactive` then choose patch
  * `git add -p` goes directly to interactive patch mode
* Add alias: `git config --global alias.ci "commit"` (adds ci as an alias for commit)\
* Ignore local files unique to me: `.git/info/exclude`
* Change branch name: `git -m <old_name> <new_name>` (-m means move)