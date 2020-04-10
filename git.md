* Set global user name: `git config --global user.name "<name>"`
* Set global email: `git config --global user.email "<email>"`
* Add a change to the last commit: `git commit -a --amend`
* Change author of last commit: `git commit --amend --author "<new_name>"`
* Merge and Squash in one command: `git merge --squash <branch>`
* Change branch name: `git -m <old_name> <new_name>` (-m means move)
* `merge.tool` is config for which merge tool to use
* `^` denotes minus one (`HEAD^` is commit before most recent commit)
* `~N` is the number of previous revisions (`HEAD~1` is the commit before most recent)
* A `^` in front of a commit hash denotes the first commit to a repository
* Detect copies
  * in a file: `git blame -M <file>`
  * between files: `git blame -C -C <file>`
  * within log: `git log -C -C -l -p`
* When resolving merge conflicts `git checkout --ours/--theirs` to wholesale take one of the branches

## Alias commands

* Add alias: `git config --global alias.ci "commit"` (adds ci as an alias for commit)

## remotes

* Show remote branches `git branch -r`
* Add new remote alias: `git remote add <alias> <remote_url>`
* Delete branch from remote: `git push --delete <remote> <branch>`
  * short hand `git push origin :<branch>`

## log

* Display log messages in different formats: `git log --pretty=oneline` (more predefined formats in man)
* Show logs since master: `git log master..<your_branch_name>`
* Show logs from tip of master and tip of branch: `git log master...<your_branch_name>`
* Show logs with dates: `git log --pretty=format:"%h%x09%an%x09%ad%x09%s"` (`--date=short`)
* Show commit graph: `git log --graph --pretty=oneline --abbrev-commit`
* Show branches in graph: `git log --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset%n' --abbrev-commit --date=relative --branches`

## diff

* Show just number of changes per-file `git diff --stat <commit>`
* Show only files name: `git diff --name-only`

## rebase

* Manipulate history of commits: `git rebase -i <list_of_commits>` (interactive mode)
  * Reorder commits: `p/pick` and move commits into desired order
  * Combine commits: `s/squash` will combine the squashed commit with the picked commit above it
  * Split or modify commits: `e/edit` will stop rebase process at commit and allow modifications such as making 2 new commits in place of the 1 existing commit
  * Example: Squash commits `git rebase -i HEAD~<number_of_commits>`
* Rebase a branch twice removed from master back to master: `git rebase --onto <target> <branch_a> <branch_b>`
  * This basically says, take `branch_b`, figure out the patches since it diverged from `branch_a` replay these patches in `branch_b` as if it was based directly off the `target` branch instead.

## reset

Reset changes to a previous point in history
* stage previous commits while resetting: `--soft`
* erase previous commits from history: `--hard`

## hunks

* Commit chunks of a file
  * `git add --interactive` then choose patch
  * `git add -p` goes directly to interactive patch mode
* `-p` on the end of `checkout` or `reset` will guide you through the hunks of a commit to do the operation on.

## Ignore files

* Ignore local files unique to me: `.git/info/exclude`
* Remove a file from being tracked: `git update-index --skip-worktree <file>`
* Re-add a file to being tracked: `git update-index --no-skip-worktree <file>`

## bisect

Search for a bug causing commit with `git bisect`

* start the search: `git bisect start`
* mark commit as bad: `git bisect bad`
* mark starting good commit: `git bisect good <commit/tag>`
* mark current commit as good: `git bisect good`
* return to branch: `git bisect reset`
* visualize history: `git bisect visualize`
* show history of marked commits: `git bisect log`
* supply a file to fix bisect history: `git bisect replay <file>`
* automate testing a bisect commit (where test script return 0 for bad and 1 for good): `git bisect run /path/to/script`
  * use a file in an outside directory to avoid git from changing the file with bisecting occurs

## cleanup

* Cleanup git disk space: `git gc`
* takes longer: `git gc --agressive`