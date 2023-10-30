Use `git submodule add https://github.com/microsoft/DirectX-Debugging-Tools.git ext/DRED` to add the remote repo to the path `DRED` inside the `ext` directory.

You can update a submodule by going into the submodule dir and doing a `fetch` and `merge` but make sure you take stable version updates and not the latest from `master`. 

eg. to update tracy, you go into ext/tracy
* If you are in DETACHED_HEAD state use `checkout master`
* `git fetch` to fetch merge latest refspec from remote
* `git tag` to view the latest tagged releases
* `git merge <tag> master` merges the changes from the tagged release into master.
* Commit the submodule changes

You can also use `git submodule update --remote` if you want to merge to origin/master and not a tagged release. See [here](https://git-scm.com/book/en/v2/Git-Tools-Submodules) 