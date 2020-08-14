
## Moving from the private repositories to the public repositories.

Background: There is some development work with DART that is 'embargoed'. For contractual reasons or otherwise, the work is restricted. This caused us to have 'private' repositories on GitHub, and we did a significant amount of development on those private repositories. We got in the habit of doing _all_ our development on a private repository and then pushed the public content to the public repositories.

Experience has now revealed that we should flip that model. The vast majority of our development is public. We should be moving the public content onto the private branches instead of the other way around. Even better, some of the work that was restricted is no longer restricted so we can make that entirely public.

The current situation: Some people have forked or cloned the private repositories and should now be using the public repository.
We need to redefine their remotes to reference the public repository and update their 'remote-tracking branches' to reference the
new public repository.

### The rest of this document presumes you have a 'master' branch on a repository that you would like to track the new public 'master' branch of DART.

## The goal.

In the end, we recommend that you have two remotes, one referring to your fork ('origin') and one referring to the NCAR repository ('upstream').

| remote name | remote target                                       |
| ----------- | --------------------------------------------------- |
| upstream    | git@github.com:NCAR/DART.git   <br /> https://github.com/NCAR/DART.git |
| origin      | git@github.com:<your_username>/DART.git <br /> https://github.com/<your_username>/DART.git |   

If you do not already have a fork of [the public DART repository](https://github.com/NCAR/DART), you should do so now.
We can modify the remotes on your local machine to reference this new public fork.

***

Suppose you started out with the following **private** remotes:
```
upstream    git@github.com:NCAR/DART_development.git (fetch)
upstream    git@github.com:NCAR/DART_development.git (push)
origin	    git@github.com:<yournamehere>/DART_development.git (fetch)
origin      git@github.com:<youramehere>/DART_development.git (push)
```
and the following **public** remotes:
```
public      git@github.com:NCAR/DART.git (fetch)
public      git@github.com:NCAR/DART.git (push)
mypublic    git@github.com:<yournamehere>/DART.git (fetch)
mypublic    git@github.com:<yournamehere>/DART.git (push)
```

You have two options:
1. reassign the 'remote-tracking' feature so that existing branches track `public` or `mypublic` (usually `mypublic`) - or -
2. rename the remotes to stay consistent with current practices and documentation and **then** reassign the 'remote-tracking' feature of the desired branches.

### To rename the branches to be consistent with DART recommendations:
```
git remote rename upstream  dares_private
git remote rename origin    my_private
git remote rename mypublic  origin
git remote rename public    upstream
```

The following instructions will update the local git Index. The `[--prune]` argument is optional and will cause git to delete any _remote_ branches that are present locally but have been deleted on the remote repository. Let me be clear ... it does not delete the _local_ branch, just the _remotes/remote/branch_ branch from your local git Index.

This also presumes you have a clean master branch.

```
git fetch origin   [--prune]
git fetch upstream [--prune]
git checkout master
git merge -Xpatience upstream/master
git branch master --set-upstream-to origin/master
```

### Update an existing branch to use a new remote:

```
git branch branch_name --set-upstream-to your_new_remote/branch_name
```