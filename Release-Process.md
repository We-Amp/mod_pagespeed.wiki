# Overview

The release process has two components:

1. Things that can be done anywhere (cutting the branch, writing release notes, building binaries)
2. Things that have to be done at Google (signing the binaries, deploying them to `dl.google.com`)

Most of the process is in the first category, and this doc only covers that category.

We have two kinds of releases:

1. Feature releases: cut a new branch off of `master`, which contains all work up to this point.
2. Point release: patch a few small changes onto an existing branch.

For example, release [1.9.32.1](http://modpagespeed.com/doc/release_notes#release_1.9.32.1-beta) was a feature release, and all later 1.9.x.x releases ([1.9.31.2](http://modpagespeed.com/doc/release_notes#release_1.9.32.2-beta) through [1.9.32.14](http://modpagespeed.com/doc/release_notes#release_1.9.32.14-stable)) were point releases.

A feature release is generally a lot more work to get out, because we've made larger changes and it's more likely that something has broken that needs to be fixed before releasing.  A point release, on the other hand, should be as small as possible to minimize the risk of breaking one thing while fixing another.  Often this means we'll fix a bug two ways if the real fix involves a refactor: release a minimal fix for a point release, and put the larger refactor on master for the future.

Point releases are further broken down into "bugfix" and "security" releases.  A bugfix release does exactly that: fixes bugs.  We won't generally put one out unless there are serious bugs, but if there's a bug serious enough to be putting out a release then we'll generally backport fixes for less serious bugs to release along with it.  Security releases are ones that people need to apply to avoid their site being exploited.  Because we want people to apply these as quickly as possible, other fixes should go out in a separate bugfix release.

# Branching approach

For each feature release series we maintain a branch.  The name (number) of the branch is the third component of the release version.  For example, the 1.12.x.x series of releases is based on branch `34`, and the 1.10.x.x and 1.11.x.x series were based on branch `33`.  When working on a release you work with the branch, and then when you have something ready to release you'll tag it.

## Feature releases: cutting a branch

    cd .../mod_pagespeed
    git checkout master
    git checkout -b NN
    git push

    cd .../ngx_pagespeed
    git checkout master
    git checkout -b NN
    git push

If the current most recent branch is `34` (1.12.x.x) then you'd make a new branch and call it `35`.  Any changes you need to make to get this release ready (updating VERSION etc) should be committed to this branch.

## Point releases: use the existing branch

If you're making a point release, say 1.13.35.7, then first check out the branch for that release (`35`).  Now you can `cherry-pick` commits onto it.  For example:

    cd .../mod_pagespeed
    git checkout 35
    git cherry-pick COMMIT-HASH
    git cherry-pick OTHER-COMMIT-HASH
    git push

# Release Notes

Start a draft of the release notes early: they take a surprisingly long time to get right.

The goal is to list everything that has changed between releases that users might care about.  For a patch release this is simple: list the bugs fixed and the commits applied.  For a feature release it's a bit more work to get a picture of what changed:

* Look over bugs that have been marked fixed since the last release (both for nps and mps)
* Look over pull requests that have been closed since the last release (both for nps and mps)
* Don't look at the full diff between versions, because that's way too big, but look at diffs for files that often correspond to changes we should be noting:
  * `apache/mod_instaweb.cc`
  * `system/system_rewrite_options.cc`
  * `rewriter/rewrite_filter_names.gperf`
  * `rewriter/rewrite_options.cc`
  * everything under `doc/`
  * `ngx_rewrite_options.cc` in ngx_pagespeed
* Also look over the open issues for mps and nps to find ones that are fixed but are still marked as open

[working here]