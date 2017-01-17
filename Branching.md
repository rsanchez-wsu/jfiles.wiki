# Branches

## When to Branch?
* To implement a new feature.
* To fix a bug

For example, if you are wanting to add a search functionality to the client GUI then you would create a new branch called `client-search`. You would do all the work implementing this feature on this branch, and when the feature is complete you merge this branch back into master. 

## Command Line
1. First create a new branch on your local machine. This can be done using the command `git branch <branch-name>
1. Checkout that branch using `git checkout <branch-name>`. This will set your working tree to that branch.
1. Complete the work necessary to implement the feature or fix a bug.
1. Merge the master branch into your branch using `git merge master`, resolving any conflicts that may arise. This allows us to resolve conflicts on our side giving us a conflict free merge of our branch into master.
1. Perform another merge, this time first checkout master and use `git merge <branch-name>`.
1. You are now ready to push your changes to the remote following the procedures documented in [[Pushing Procedure|Pushing-to-Remote-Branches-Procedure]]

## Eclipse