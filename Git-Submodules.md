Use `git submodule add https://github.com/microsoft/DirectX-Debugging-Tools.git ext/DRED` to add the remote repo to the path `DRED` inside the `ext` directory.

You can update a submodule by going into the submodule dir and doing a `fetch` and `merge` but make sure you take stable version updates and not the latest from `master`. 

eg. to update tracy, you go into ext/tracy
* `git fetch` fetches latest refspec from remote
* `git merge origin/master` merges the refspec into your local copy
* `git checkout v0.8.1` checks out the latest stable version tagged with v0.8.1

You can also use `git submodule update --remote`. See [here](https://git-scm.com/book/en/v2/Git-Tools-Submodules) 