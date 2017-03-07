0. Set up a work branch as usual
1. Go to directory you want to update, e.g. `cd third_party/libpng/src`
2. `git pull` to pick up the most recent stage of remote repository
3. Checkout the version you want, e.g. `git checkout v1.2.57`
4. `cd ..`
5. Add the submodule directory as to a commit in the main checkout, e.g. `git add src`
6. Make a commit, push it, create a pull requests as usual

