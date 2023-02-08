With multiple people working on this project, it's crucial that we all agree on _how_ we'll work to avoid breaking everything. Because that would be bad, mmmkay?

## TL;DR:

1. Always do your [work in a local git branch](#work-in-a-feature-branch)! Don't work directly on `main`.
1. To merge your changes into `main` branch:
   1. Before merging your branch, make sure to rebase from the `main` branch to get all of the changes since you last sync'd. [See below](#how-to-merge-your-changes)
   1. After rebasing, make sure that you run the combined changes locally to ensure there are no issues prior to merging upstream.
   1. Merge your branch with main, _then_ `git push` upstream. Don't push your branch directly to `origin main`.
1. Never, ***ever*** run `evennia makemigrations` without specifying a single django app (e.g., `world.scenes`) to make. Bad stuff happens if you make all migrations.
1. Don't create data migrations.

## The gory details

### Work in a feature branch

Don't do any development work in the `main` branch. Why? So many reasons, but among them:

* You risk accidentally pushing partial changes that break everybody if you `git push` without thinking.
* You can very easily break your own local changes if you accidentally `git pull` because you will pick up other's changes. These changes may not be compatible with yours and may take a lot of time to reconcile/merge that you weren't expecting to spend right now.
* Makes it harder to revert your changes.
* Makes it harder to understand the history/sequencing of changes.

What to do instead: create a branch just for the change you want to make (can be big or small) and keep it separate until it's done. These branches are typically called "feature branches" or "development branches," but terminology differs between organizations.

1. You're ready to create a new set of related changes / new feature / etc.
1. `git checkout main` and `git pull`: make sure that you have the latest changes before you branch for your own development.
1. `git checkout -b <your-new-branch>`: [Linus Torvalds](https://en.wikipedia.org/wiki/Linus_Torvalds) hates you, so "git checkout -b" creates a new branch. Intuitive, right?! This will both create the branch _and_ switch to using it.

   If your terminal shows you the current git branch, you will see this change reflected in terminal immediately:
   
   `otero@danmac:~/Documents/workspace/goofery/scsmush/scsmush-evennia (create-board-model) $` (`create-board-model` is the branch).

   This new branch is typically referred to as a "feature branch" or "development branch."

   You will come to have many branches going at once, so name your new branch descriptively. `daniel-branch-3` is a terrible name, for instance. `new-post-notifications` is a better name. Don't worry, you'll rarely have to type it out.
1. Do your normal development:
   1. Make a change or set of changes
   1. `git add` the changed files (or use the `-a` flag in the next step to commit all changed files)
   1. `git commit -m <message describing what you changed>` to commit the changes to git's history. This _does not_ push any changes to the main repo.
1. If you need to switch branches or do something else while developing:
   1. Make sure that you've committed all your changes using the steps immediately above
      1. OR alternatively look into `git stash`. It's a little tricky; easier to just commit all your open changes if you're new.
   1. `git checkout <other-branch>` to switch away to another branch. Note that `-b` is not needed if you're switching to an existing branch like `main`.
   1. When you're ready to go back to work, `git checkout <my-feature-branch>` and you're right back in action.
1. When your changes are all done, everything is working, you're pretty sure you haven't broken anything (lol testing what's that), and you want everybody else to see it...
   1. Follow the steps to [merge your changes](#how-to-merge-your-changes) below.


### How to manage multiple changes at once

> _*NOTE*_: This is not recommended with changes that affect database schema / migrations! Switching branches when you've applied new
> migrations in one branch may break your development database for your other branches until changes are rebased in.

One of the benefits of working in branches is that you can put orthogonal projects/changes in different branches to keep them from interfering with each other.

If you try to make multiple unrelated changes at the same time in the same feature branch (or even worse, on `main` branch), it's very easy to get into a state where you've made intertwined changes, neither of which is working, and neither of which can be submitted or reverted cleanly.

Keeping changes in separate branches also makes it really easy to tell which changes are towards which goal/purpose, especially if two different changes both need to touch the same file (specially common central files like `settings.py`, `urls.py`, etc.).

Instead, you can use _multiple_ feature branches ([as above](#work-in-a-feature-branch)). Because each branch is self-contained, you can switch which branch you're working on and ensure that the changes for that branch stay only on that branch. I typically have anywhere from 3-10 branches going at once depending on how many irons I have in the fire.

### How to merge your changes

Merging changes is not straightforward in git, nor is there one way to do it. There are many different conventions one could use, so I've picked one that makes things the simplest and we'll roll with that.

To give a quick "why this way" without explaining too much crazy git stuff:

* git models its history as a TREE of commits. Not a log. A TREE.
* While trees are an elegant structure for computers, they quickly surpass human comprehension once they grow beyond a few levels/branches. Linear structures are much easier for us feeble hew-mahns to understand.
* Using `rebase` in the way described below results in a git repo history that "linearizes" all of the branches so that you don't get a crazy tree-xplosion.

Here's how it works. For the sake of simplicity, I'll use `feature-branch` to mean _*your feature/development branch*_. In practice it will be named however you named it. `main` on the other hand, is literally called `main`.

1. You `git rebase` from `main` branch into `feature-branch` while you're working. To pick up new changes from `main`:
   1. `git pull` to pull the latest changes from the GitHub repo to your local machine
   1. Make sure you're on `feature-branch` (`git checkout feature-branch` if you're not)
   1. Rebase main INTO your feature-branch using `git rebase main`
      1. If there are conflicts between your changes and the `main` branch changes, you'll have to resolve them just as with any pull/merge
1. You `git merge` from your feature/development branch into `main` branch when you're done with your feature.
   1. Make sure that all changes from `main` are already rebased into your feature branch (i.e., repeat the steps above one last time)
   1. Switch to the main branch (`git checkout main`)
   1. Merge your feature branch into `main` using `git merge feature-branch`
      1. If you did it right, there will be no merge conflicts here because you will have already rebased all changes from `main` into your feature branch prior to merging back into the `main` branch. If there are merge conflicts, that's a sign something's gone wrong.
   1. Push the changes to everybody with `git push origin main` (you can also use `git push`, but that will push ALL branches, even your local feature branches, which you may or may not want to push)