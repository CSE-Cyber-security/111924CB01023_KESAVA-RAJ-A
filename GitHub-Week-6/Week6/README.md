# GitHub Week 6 | Advanced branching and history

This study planner repository preserves each exercise on separate branches. The baseline tag marks main before the reports were added. Open a terminal here and run `git log --graph --oneline --decorate --all` to explore the complete history.

## 1. Merge and rebase

The Monday plan and the usage guide were developed independently. Both demonstrations started with the same two feature commits.

~~~sh
git switch -c merge-demo main
git merge --no-ff feature-original -m "Merge Monday plan"
git switch -c rebase-demo feature-original
git rebase main
~~~

The merge preserved the original commit IDs and joined the histories with a two-parent commit. Rebase replayed the Monday changes after the guide, creating new IDs and a linear history. Both produced identical files. Run `git diff merge-demo rebase-demo` to check. I would merge a shared branch to preserve its published history and rebase a private branch before review.

## 2. Cherry-pick one change

~~~sh
git switch -c release main
git cherry-pick -x source
~~~

The tip of source clarified checkbox usage. The release branch received that change as a new commit and left the earlier reading list behind. selection.txt records the source ID. Run `git diff --name-status release source` to see that only reading.md differs.

## 3. Interactive rebase

~~~sh
git switch -c cleaned messy
git rebase -i main
~~~

I scripted the interactive editor to move the independent Friday review from second to first, then squash the last two Tuesday edits into the Tuesday section commit. The resulting plan was

~~~text
pick    Set weekly review day
pick    Add Tuesday section
squash  WIP Tuesday exercise
squash  Finish Tuesday checklist
~~~

The combined commit is named "Plan Tuesday rebase and graph exercises". Compare the four original commits with the two cleaned commits using these commands. The final diff should be empty.

~~~sh
git log --reverse --oneline baseline..messy
git log --reverse --oneline baseline..cleaned
git diff messy cleaned
~~~

history.txt captures the graph before documentation commits. operations.txt records the Git operations in reverse chronological order. The commands above describe completed work. Use the log and diff commands for inspection because the branches already exist.
