With multiple people working on this project, it's crucial that we all agree on _how_ we'll work to avoid breaking everything. Because that would be bad, mmmkay?

## TL;DR:

1. Always do your work in a local git branch! Don't work directly on `main`.
1. To merge your changes into `main` branch:
   1. Before merging your branch, make sure to rebase from the `main` branch to get all of the changes since you last sync'd. [See below](#link-TODO)
   1. After rebasing, make sure that you run the combined changes locally to ensure there are no issues prior to merging upstream.
   1. Merge your branch with main, _then_ `git push` upstream. Don't push your branch directly to `origin main`.
1. Never, ***ever*** run `evennia makemigrations` without specifying a single django app (e.g., `world.scenes`) to make. Bad stuff happens if you make all migrations.
1. Don't create data migrations.

## The gory details

TODO(@ohboyotero): actually, you know, write this.