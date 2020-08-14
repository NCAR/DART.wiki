
## Moving from the private repositories to the public repositories.

Background: There is some development work with DART that is 'embargoed'. For contractual reasons or otherwise, the work is restricted. This caused us to have 'private' repositories on GitHub, and we did a significant amount of development on those private repositories. We got in the habit of doing _all_ our development on a private repository and then pushed the public content to the public repositories.

Experience has now revealed that we should flip that model. The vast majority of our development is public. We should be moving the public content onto the private branches instead of the other way around. Even better, some of the work that was restricted is no longer restricted so we can make that entirely public.

The current situation: Some people have forked or cloned the private repositories and should now be using the public repository.
We need to redefine their remotes to reference the public repository and update their 'remote-tracking branches' to reference the
new public repository.

## The goal.

In the end, we recommend that you have two remotes, one referring to your fork ('origin') and one referring to the NCAR repository ('upstream').

| remote name | remote target                                       |
| ----------- | --------------------------------------------------- |
| upstream    | git@github.com:NCAR/DART.git   <br /> https://github.com/NCAR/DART.git |
| origin      | git@github.com:<your_username>/DART.git <br /> https://github.com/<your_username>/DART.git |   

### Update an existing branch to use the new remote:

```
git branch branch_name --set-upstream-to your_new_remote/branch_name
```