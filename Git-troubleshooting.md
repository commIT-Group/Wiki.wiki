# Git troubleshooting

## Updates were rejected because the tip of your current branch is behind

### Problem
**Problem:** When you try to `git push`, it fails, and shows this error message:

> Updates were rejected because the tip of your current branch is behind its remote counterpart. Integrate the remote changes (e.g. 'git pull...') before pushing again.
See the ['Note about fast-forwards' in 'git push --help'](https://www.git-scm.com/docs/git-push#_note_about_fast_forwards) for details.

**Reason:** Your local Git history doesn't match the commit history in the remote GitHub repo. Most likely, it's because someone else committed to the same branch that you're currently working on, and you haven't pulled their new commit(s) yet. In other words, your local copy of the branch is outdated. You have to update it with the latest remote commits before you're allowed to push to it.

Technical explanation: A branch is actually just a pointer to a certain commit. The remote version of this branch is currently pointing to a commit that you don't have in your local commit history. If your `git push` went through, then that pointer would have to move to your new commit instead--but then the other person's commit would just disappear from the branch, since nothing would be pointing to it anymore. Git tries not to let you do things that would erase history like that.

### Solution
**Warning:** You might see advice on Stack Overflow, etc, to solve this problem with a [force push](https://www.git-tower.com/blog/force-push-in-git/) (`git push -f` or `git push --force`). This is generally not appropriate to use in a shared repo, because it can **permanently erase** commits from GitHub, and you could delete someone else's commit without knowing it. If you ever use it on a shared repo, be very certain you know what you're doing!

**Solution 1:** The simplest solution is to just run `git pull`. If that doesn't help, you can try `git pull --rebase` instead.

**Solution 2:** Make a new branch from your latest commit. Then, [git reset](https://www.atlassian.com/git/tutorials/undoing-changes/git-reset) the old branch back to the most recent commit that your local branch shares with the remote branch.