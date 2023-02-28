Use `git submodule add https://github.com/microsoft/DirectX-Debugging-Tools.git ext/DRED` to add the remote repo to the path `DRED` inside the `ext` directory.

You can update a submodule by going into the submodule dir and doing a `fetch` and `merge` but make sure you take stable version updates and not the latest from `master`. 

eg. to update tracy, you go into ext/tracy
* If you are in DETACHED_HEAD state use `checkout master`
* `git pull` to fetch and merge latest refspec from remote
* `git tag` to view the latest tagged releases
* `git checkout <tag>` checks out the tag version. This leaves the submodule repo in a detached head state, but that's ok.
* Commit the submodule changes

You can also use `git submodule update --remote`. See [here](https://git-scm.com/book/en/v2/Git-Tools-Submodules) 