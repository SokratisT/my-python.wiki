git merge --no-ff \<feature_branch\>
=================
#### This is a quick explanation on how the --no-ff option works while merging feature branches into master.

Git version control by default uses the fast forward merging (figure 1).

![Figure 1] (http://pic002.cnblogs.com/images/2012/407713/2012081915245240.png)

What happens, is that master 'inherits' all of the commit history of the feature branch. Git effectively combines/integrates the histories because there was no other changes done in master. This actually occurs always in our case since we always merge master into the feature branch before we merge again vice versa!

***

The --no-ff option, on the other hand, uses a dedicated commit to tie together the histories (left image of figure 2). In this way, it keeps the changes separated and makes it easier to go back and revert the whole branch, if necessary. The merge in this case is a single commit and makes it easier to use other tools like _log, blame, bisect_.

![Figure 2](http://dogfeet.github.io/articles/2011/a-successful-git-branching-model/merge-without-ff.png)

Examples: 

* Use of the --no-ff option, after you have finished working on feature_branch.

`git checkout feature_branch`<br>
`git merge master`<br>
`#resolve any conflicts`<br>
`git checkout master`<br>
`git merge --no-ff feature_branch`

* How to revert the changes, if something goes wrong with the branch.

Reverting the changes made in a single branch is easier and more straight forward when using the --no-ff option. You just have to reset to the commit-sha that was just before the single --no-ff merge commit logged. The single --no-ff merge commit will be by default logged as (if not manually edited):<br>
_"Merge branch 'feature_branch' into master"<br>_
This is easily tracked by using one or a combination of the following commands:

`git log` #Shows the commit logs.<br>
`git log --graph` #Same as above - adds a graphical representation<br>
`git log --first-parent master` #Follows only the first parent's commits<br>
`git log --merges` #Shows only the merge commits<br>
`git log --merges --first-parent` #Same as above - follows only the first parent's commits (current branch)<br>
`git show-branch` #Shows the commit ancestry graph<br>

After determining the commit hash that corresponds to the state that you want to revert to, use the following:

`git reset --hard <commit-sha>`


P.S.: Good read, proposing a branching model and the use/usefulness of --no-ff:
[A successful branching model](http://nvie.com/posts/a-successful-git-branching-model/)