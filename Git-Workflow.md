## Useful Information

The work-flow model we will use is referred from an article: [A successful Git branching model](http://nvie.com/posts/a-successful-git-branching-model/). And this is also applied to lots of software companies.

To make a long story short, we will have:
- a master branch to hold our workable, stable result to our customers
- a develop branch to hold our workable but need to be tested product
- lots of feature branches to hold different independent features (such as your "keyword" work and my "benchmark" work")

## Work-Flow
Every time before we start to work, we must check whether any updates in develop branches or not.

```
git checkout develop
git pull
git checkout -b <your name>/<the feature you wanna build>
```

Then use `git branch` to make sure you're in the branch you just created. That branch belongs to you; no one will affect your code until you're going to merge back to the develop branch. But someone else will do the review and merge stuff, so the only commands you need is:

1. Check which files you modified before you commit: `git status`
2. Add new or modified files: `git add <all files you want to add>`
3. Commit to your local repository: `git commit -m "<one line message tells what you did>"`

After finishing the feature, I will rebase the commit history to make them looks better. And here is the [tutorial](https://robots.thoughtbot.com/git-interactive-rebase-squash-amend-rewriting-history). But remember, don't mess up the commit history before the origin/HEAD, which is the last pushed commit to the remote repo because you will mess up other members commit history. 

Next, if you want others to check your work, log in your GitHub and link to our repository, and then [make a pull request](http://imgur.com/HaKYlHG). Choose the base as "develop", and choose "compare" as the branch you just publish, and then click "[create pull request](http://imgur.com/FsAl2qv)" button. Then you're done with your work for now.

Otherwise, you just need to
```
git checkout develop
git pull
git rebase <the branch you want to merge>
--- fix some conflicts maybe ---
```

And if you want to work on other features, check out to develop branch and use:
```
git branch -D <the branch you made>
```
Then you can create another branch to work on the next feature.

Finally, to make sure your local repository and our remote repository keep on the same track, you can type the following command:
```
git remote prune origin
```