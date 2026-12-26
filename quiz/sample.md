```ui quiz
title: Four questions on Git
| Question | Options | Answer | Why |
|---|---|---|---|
| Which command moves your commits on top of the latest main? | git merge main / git rebase main / git reset main | git rebase main | Rebase replays your commits after the ones on main. |
| What does git stash keep? | Changes you have not committed / Your last commit / The whole branch | Changes you have not committed | It puts them aside, and git stash pop brings them back. |
| How do you undo a commit others already have? | git reset / git revert / git restore | git revert | It adds a new commit that takes the change back, so no history is rewritten. |
| What does HEAD point at? | The remote / The commit you are on / The first commit | The commit you are on | Usually through the branch you have checked out. |
```
