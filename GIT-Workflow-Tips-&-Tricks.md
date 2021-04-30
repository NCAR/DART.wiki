# How to do things in GIT

* [Differencing](#differencing)
* [Working with Remotes](#working-with-remotes)
* [Recovering deleted files](#recovering-deleted-files)
* [Merging branches](#merging-branches)
* [Customizing your GIT environment](#customizing-your-git-environment)
* [Resolving GIT problems](#resolving-git-problems)
* [Multiple branches locally](#multiple-branches-locally)
* [Pull Requests](#pull-requests)
* [Pull Request Cleanup](#pull-request-cleanup)
* [Nuisance Changes](#nuisance-changes)

## Useful command-line examples

<table width=100%>
<tr><td width=40%>git&nbsp;checkout&nbsp;[branch]&nbsp;--&nbsp;[file]</td> 
    <td>checkout specific files from this branch into the branch you currently have checked out</td>
</tr>
<tr><td>git&nbsp;fetch&nbsp;[remote]<br>
        git checkout [branch]</td> 
    <td>create a local branch from a branch on the remote repo</td>
</tr>
<tr><td>git status -uno</td>
    <td> shows changed files, and suppresses listing all untracked files</td>
</tr> 
<tr><td>git status -uall</td>
    <td>insanity</td>
</tr>
<tr><td>git status -ignored</td>
    <td>shows status of files which are normally ignored because of a .gitignore file</td>
</tr>
<tr><td>git add [file] [file2] [file3] </td>
    <td>Adds this file to the list of things that will be committed</td>
</tr>
<tr><td>git commit </td>
    <td>Actually commits the files to your repo</td>
</tr>
<tr><td>git push [remote] [localbranch]:[destinationbranch]</td>
    <td>If your local branch name is not the same as the destination branch name. If you have multiple repositories and each one has a master, it's hard to keep track. So my local branches have names like 'dev_main', or 'public_main' but the GitHub repo name is just 'main' because they are in different repositories. TMI?</td>
<tr><td>git branch -rd [remotename]/[branch]</td>
    <td>removes the 'remote-tracking' branch on your local git repository. This does nothing to the version on GitHub, nor to the _actual_ branch on your local git repository.</td></tr>
<tr><td>git rev-parse --verify [branch] </td>
    <td>returns the revision associated with [branch]</td>
</tr>
<tr><td>git rev-parse --verify [remotename]/[branch] </td>
    <td>returns the revision associated with the <strong>local</strong> definition of [remotename]/[branch].
        The local definition may be out-of-date relative to the definition of [branch] <strong>on</strong> the remote!</td>
</tr>
<tr><td>git branch -m [existingbranch] [newbranch] </td>
    <td>renames branches</td>
</tr>
<tr><td>git branch -u [remotename]/[remotebranch] [branch] </td>
    <td>makes [branch] a 'remote-tracking branch' which tracks the remote branch</td>
</tr>
</table>


## Differencing
"port install diffuse" if you don't have it on your laptop,
    "module load diffuse" on the supers.
**It is important to know that when you specify the revision as `origin/main` for example, it is referring to the LOCAL revision `origin/main`, _not_ the branch `main` on the GitHub remote named `origin`!** You must `git fetch origin` to update your local revision of `origin/main` if you want to difference your local repository with the content on GitHub.

<table width=100%>
<tr><td width=50%>git fetch [remotename]</td>
    <td>update the local git repository index (the set of revisions, not the working files) with the index on the remote (i.e. GitHub).
        In the examples that follow, the [remotename] is either 'origin' or 'upstream' or ... </td>
</tr>
<tr><td width=50%>git diff origin/main -- [file]</td>
    <td>differences between your local revision 'origin/main' and your version</td>
</tr>
<tr><td>git diff --name-only upstream/main</td>
    <td>list of files that are different on my local branch vs. the _local_ index of what is on the remote repository branch 'main'</td>
</tr>
<tr><td>git diff --name-only [remotename]/[branch]</td>
    <td>list of files that are different on my branch vs some other remote branch</td>
</tr>
<tr><td>diffuse [file]</td>
    <td>the diffuse* tool diffs the file against the HEAD version of the file</td>
</tr>
<tr><td>diffuse -r HEAD~N [file]</td>
    <td>diffs the file against N versions before HEAD</td>
</tr>
<tr><td>diffuse -r #hash# [file]</td>
    <td>diffs the file against the specific version</td>
</tr>
</table>

I have found that one alias in particular has been very convenient (and works on worktrees):
<table>
<tr><td>tcsh</td>
    <td>alias gitdiff 'git difftool --tool=diffuse --no-prompt \!*'</td></tr>
<tr><td>sh</td>
    <td>alias gitdiff='git difftool --tool=diffuse --no-prompt'</td></tr>
</table>

The uses are fantastic (these are made-up examples):


|    |    |
| ----------------------------------------------------- | ------------------------------------------------------------ |
| gitdiff upstream/main                                 | Show the differences in every local file (one after another) that is different from the upstream/main. The branch doesn't even have to be 'checked out'.                         | 
| gitdiff f3e41b7c033 -- [whatever file is interesting] | Show difference in one file from some revision.              |
| gitdiff Manhattan -- [whatever file is interesting]   | Same ... you can use branch names, lots of other choices     |
| gitdiff Manhattan                                     | Show the differences in all files that differ from Manhattan |                     
| gitdiff .                                             | Just the differences from this directory (and below)         |


### git diff allows several algorithms ... 
TJH: I am trying these to see which one is 'best'.
These are straight from `man git-diff`
```
       --diff-algorithm={patience|minimal|histogram|myers}
           Choose a diff algorithm. The variants are as follows:

           default, myers
               The basic greedy diff algorithm. Currently, this is the default.

           minimal
               Spend extra time to make sure the smallest possible diff is produced.

           patience
               Use "patience diff" algorithm when generating patches.

           histogram
               This algorithm extends the patience algorithm to "support low-occurrence common elements".
```

***
## Working with remotes
### How do you refer to remote repositories?

We agreed to use the names _origin_ and _upstream_ the same way most other github users do.  We assume you have made a personal fork (the _origin_) of the DART repository (the _upstream_ repository), and then cloned the _origin_. The source of the clone is automatically added as the _origin_, but it is useful to also have a way to compare or pull from the _upstream_ repository. You will likely need to add a remote, both are shown for reference. Note that the syntax used above requires setting up SSH keys on GitHub, which greatly streamlines the day-to-day workflow by relieving the requirement to incessantly type passwords.

`git remote add origin	 git@github.com:your_github_user_name/DART.git`  
`git remote add upstream git@github.com:NCAR/DART.git`  

You can add many remotes ... so if you want to compare your version with my version or maybe pull down my branch to test, you can do that too ...

`git remote add tim      git@github.com:timhoar/DART.git`  

To get the string to use for other remote repositories, go to github and click on the green 'Clone or download' button on the repo page you want to use, and have it show you the URL to copy and paste.


<table width=100%>
<tr><td width=50%>git remote -v </td>
    <td> shows what remote repositories your local git repo knows about</td></tr>
<tr><td>git remote add [name] [URL_for_remote]</td>
    <td> adds a name for a remote repository.</td></tr>
</table>


### Copying your local repo changes to your own github repo ... and undoing that.

<table width=100%>
<tr><td width=50%>git push origin [branchname]</td>
    <td>Assuming you have 'origin' as the name of your own github repo,
        copy changes in your currently checked out branch to the named
        branch in your github repo </td></tr>
<tr><td>git push [remote] --delete [branchname]</td>
    <td>Delete a branch on a remote. Does nothing to the local branch.</td></tr>
</table>


### Copying changes from your github repo to your local repo

<table width=100%>
<tr><td width=50%>git&nbsp;pull&nbsp;origin&nbsp;[branchname]</td>
    <td> Assuming you have 'origin' as the name of your own github repo,
         copy changes from that repo to your currently checked out copy</td></tr>
</table>

### Determining which branch is tracking which remote

At some point, you get a bunch of branches from different remotes and you need to untangle the mess.
I found myself in this mess:

```
0[1242] cisl-minnetonka:~/git/DART_public % git branch -a | grep main
  clean_main
+ dares_private_main
* public_main
  upstream_main
  remotes/dares_private/main
  remotes/my_private/main
  remotes/origin/main
  remotes/upstream/main
```

and wondered how do I know which branch is supposed to be tracking what remote?
The good folks at Stackoverflow provided most of the answer:

```
0[1243] cisl-minnetonka:~/git/DART_public % git branch -vv | grep clean_main
  clean_main                6d344f7d0 [upstream/main: ahead 51, behind 36] Adding the content from public PR 56
```


***
### Someone created a new branch and pushed it to the NCAR/DART repository.  How do I add it to my clone of the repo, and work on it on my laptop?

<table width=100%>
<tr><td width=50%>git fetch [remotename]</td>
    <td>get all of the branches from the remote into your local repo</td></tr>
<tr><td>git branch -a</td>
    <td>  list all of the branches ... say we are interested in 'test'</td></tr>
<tr><td>git checkout -b test [remotename]/[test]</td>
    <td> actually check out a local copy</td></tr>
</table>

***
### I made changes to my branch.  How do I get people to review the changes and add them to the main NCAR/DART repo?

Make sure your changes are pushed up to your fork of the repository.  (See command lines above for details on this.)  Then do this on the github web page:

- go to the page for YOUR fork of DART
- create a pull request by clicking the 'create pull request' button
- describe your changes
- add reviewers
- create the request
- wait for people to comment. address the comments, either online or in person if discussion needed
- if you need to make changes, make them and test them on your local clone
- when you are happy with the changes, simply push the (same) branch to your fork. The Pull Request is updated automatically.
- when enough reviewers have approved the changes, someone on the DAReS team will merge them into the NCAR/DART by clicking the green 'merge' button 

***
### Recovering deleted files 
This only applies to files that were version-controlled. There are two scenarios:
- you simply used a UNIX command (`rm` or `mv` or ...) and the file is simply not present anymore -OR-
- you used a Git command (`git rm`) to remove the file from some branch (the file always exists in the repository).

#### If you used a UNIX command to remove the file or directory
Recovering a deleted file or directory that was version-controlled is simple. In GIT-speak, this is simply 'discarding a change in the working directory'. Here is an example of how I deleted and then restored the file (it works equally well on directories):
```
0[1090] cisl-minnetonka:~/git/DART % rm CHANGELOG.md
0[1091] cisl-minnetonka:~/git/DART % git status -uno
On branch main
Your branch is ahead of 'upstream/main' by 3 commits.
  (use "git push" to publish your local commits)

Changes not staged for commit:
  (use "git add/rm <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	deleted:    CHANGELOG.md

no changes added to commit (use "git add" and/or "git commit -a")
0[1092] cisl-minnetonka:~/git/DART % git restore CHANGELOG.md
0[1093] cisl-minnetonka:~/git/DART % git status -uno
On branch main
Your branch is ahead of 'upstream/main' by 3 commits.
  (use "git push" to publish your local commits)

nothing to commit (use -u to show untracked files)
0[1094] cisl-minnetonka:~/git/DART % 
```
Please note that somewhere between git v 1.21 and 1.25, the `restore` command was introduced.
If `restore` does not work for you, `git checkout -- <filename>` should do the trick. Git will actually
prompt you for the right syntax to 'discard changes in working directory', so try that first.

#### If you used `git rm` to remove something.

This method will restore the file - the entire file history will be available via `git log --follow`. If you leave off the `--follow`, you only get the most recent part of the log, not the part before the inadvertent delete.

- Find out which commit deleted the files.
- Take note of the commit.
- check out the deleted file from the _preceeding_ commit.

<table width=100%>
<tr><td width=50%>git log --diff-filter=D --summary</td>
    <td>This command will list all the commits which have deleted files, as well as the files deleted.</td></tr>
<tr><td width=50%>git log --diff-filter=D --summary "*bisection_subr.f90*"</td>
    <td>If you know the approximate name of the file and you just want to know the commit that deleted it (or anything that matches the expression).</td></tr>
<tr><td width=50%>git log --all --full-history -- "*bisection_subr.f90*"</td>
    <td>This command will list all the commits that pertain to the files that match the expression.</td></tr>
</table>

The output will look something like
```
commit e0483828b7b2b6ce5f3011f0ef4ac566eeb75fac
Author: Tim Hoar <thoar@ucar.edu>
Date:   Mon Aug 19 16:10:35 2019 -0600

    removing simply 'dot' graphs
   
    These were baggage from the earliest days of implementing rma.
    They are no longer needed given the graphs created by either FORD
    or doxygen.

 delete mode 100644 docs/Graphs/distributed_state_files.gv
 delete mode 100644 docs/Graphs/distributed_state_files.gv.svg
 delete mode 100644 docs/Graphs/forward_operator.gv
 delete mode 100644 docs/Graphs/forward_operator.gv.svg
 delete mode 100755 docs/Graphs/run_all_dots.sh
 delete mode 100644 docs/Graphs/window.gv
 delete mode 100644 docs/Graphs/window.gv.svg
```

<table width=100%>
<tr><td width=50%>git checkout commid_id^1 filename</td>
    <td>The ^1 appended to the commit_id means the previous commit.</td></tr>
<tr><td width=50%>git checkout e0483828b7^1 docs/Graphs/window.gv</td>
    <td>Restores docs/Graphs/window.gv for example.</td></tr>
</table>

***
### Updating your local repository to the latest GitHub repository version

If you have integrated changes to your repo (e.g. from a pull request) and would like to update your local repository to the latest version of the GitHub repository, you need to conceptually perform two different git operations: a **fetch** and a **merge**.

A **fetch** is a non-destructive, non-intrusive operation that downloads the latest file change information from the repository to your local machine. It is thus recommended to **fetch** often and without fear.

The second operation, the **merge**, is an intrusive operation that will attempt to combine any changes to your local clone with any changes from the repository. This may result in a **conflict** which will need to be manually addressed.

It is possible to combine these two steps into a single git command, which is called a **pull**. I will tell you I am not a fan of the default differencing algorithm. When it decides there is a conflict it will put conflict delimeters around every line instead of grouping the changes into one region to resolve. The following commands have some options that I like that result in fewer (but perhaps larger) conflicts that I find to be easier to resolve.

<table width=100%>
<tr><td>(Two steps: fetch then merge)</td><td>(Single step: combines a fetch and a merge)</td></tr>
<tr><td> git fetch [remote]</td><td>git pull -s recursive -Xpatience [remote] [branch]</td></tr>
<tr><td> git merge -s recursive -Xpatience [remote]/[branch]</td></tr>
</table>

Keeping track of which files have been flagged as in 'conflict' is facilitated by a nice git alias
(which you only need to do once, from anywhere):

```
git config --global alias.conflicts 'diff --name-only --diff-filter=U'
```

Once you create the alias, a simple `git conflicts` will let you know which files are in conflict.

***
### Merging branches
In the case of a conflict, you may need some (or a lot) of additional work to get your changes integrated with the repository. This section details the commands necessary for this.

You can use any of the diff algorithms as the value of the '-X'.\
I don't feel like I've been particularly successful resolving conflicts.\
I don't know how to configure GitHub to use a specific one ...

<table width=100%>
<tr><td>(sh)</td>
    <td> git merge -s recursive -Xpatience [branch] 2>&1 | tee merge_log.txt</td></tr>
<tr><td>(csh)</td>
    <td> git merge -s recursive -Xpatience [branch] |& tee merge_log.txt</td></tr>
</table>
<table width=100%>
<tr><td>git merge -s recursive -Xtheirs [branch]</td>
    <td>use [branch] files to resolve conflicts</td></tr>
<tr><td>git merge -s recursive -Xours [branch]</td>
    <td>use files from current branch to resolve conflicts</td></tr>
</table>

Should you encounter a CONFLICT, you can resolve it by hand and then
```
git add <each filename>
git commit
-or (maybe) -
git merge --continue
-or if you really want to 'do-over'-
git merge --abort
```
To be honest, when I have CONFLICTS, I don't know what to do with some of the files created by the merge. These are some files that _may_ go away when the conflict is resolved. I have no idea why I have multiples of them.
```
  assimilation_code/programs/obs_assim_count/work/path_names_preprocess~HEAD
  assimilation_code/programs/obs_assim_count/work/path_names_preprocess~master
  assimilation_code/programs/obs_total_error/work/path_names_preprocess~HEAD
  assimilation_code/programs/obs_total_error/work/path_names_preprocess~HEAD_0
  assimilation_code/programs/obs_total_error/work/path_names_preprocess~master
  assimilation_code/programs/obs_total_error/work/path_names_preprocess~master_0
```


***
## Customizing your GIT environment
Git is highly customizable. You can define your own commands as shortcuts for some of the longer syntaxes, you can specify your desired differencing tool, etc. by declaring them in your '~/.gitconfig'

```
[core]
        excludesfile = /Users/<yournamehere>/.gitignore_global
        editor = vim
[user]
        name = John Doe
        email = <yournamehere>@ucar.edu
[alias]
        lol     = log --graph --decorate --oneline --all
        short   = log --abbrev-commit --pretty=oneline
        root    = rev-parse --show-toplevel
        st      = status
        mod     = status -uno
        stig    = status --ignored
        unstage = reset HEAD --
        last    = log -1 HEAD
```
Furthermore, if you are an NCAR employee, it is advantageous to associate your NCAR affiliation with your GitHub membership. You can then create 'private' repos (among other things). Simply update your UCAR People Search profile. The instructions are provided here: 
https://wiki.ucar.edu/display/SWES/GitHub+Organization+Membership
Be aware that if you leave the organization it has ramifications for the longevity of your associated GitHub repositories. The SWES wiki has the details.

***
## Resolving GIT problems

Here's one I got when I tried to update a rather out-of-date repository:
```
0[509] webpub:~/git/group > git pull
Username for 'https://git.ucar.edu': thoar
Password for 'https://thoar@git.ucar.edu': 
remote: Counting objects: 148, done.
remote: Compressing objects: 100% (146/146), done.
remote: Total 148 (delta 81), reused 0 (delta 0)
Receiving objects: 100% (148/148), 83.83 MiB | 10.75 MiB/s, done.
fatal: cannot pread pack file: Bad file descriptor
fatal: index-pack failed
```

A web-search suggested I increase this buffer to 500M (524288000) but that is what I
had (by default?), so I doubled it - and it worked.

```
0[515] webpub:~/git/group > git config http.postBuffer
524288000
0[516] webpub:~/git/group > git config http.postBuffer 1073741824
0[517] webpub:~/git/group > git pull
remote: Counting objects: 148, done.
remote: Compressing objects: 100% (146/146), done.
remote: Total 148 (delta 81), reused 0 (delta 0)
Receiving objects: 100% (148/148), 83.83 MiB | 11.77 MiB/s, done.
Resolving deltas: 100% (81/81), completed with 5 local objects.
From https://git.ucar.edu/dares-group
   23623ee..b298580  main     -> origin/main
Merge made by the 'recursive' strategy.
...
```


***
## Multiple branches locally

GIT "worktrees" allow one to have multiple branches from a single repository available at the same time
without the overhead (i.e. disk) of completely redundant repositories. The definitive source is https://git-scm.com/docs/git-worktree.   Newer Git versions have better support for worktree - on cheyenne, there is a git module for version 2.22 which was used for the following examples.
Here is how I added a worktree for an existing branch named "BRANCHNAME". The example presumes that you are actually IN the GIT repository of interest. The worktree (i.e. branch) must be made one directory 'up'.
The '-b' option is required to avoid being left in a detached head state.

`git worktree add -b [BRANCHNAME] ../[NEWDIRECTORY] remotes/[REMOTE]/[BRANCHNAME]`

This will create a new worktree with a new branch (from 'master') in a new directory of the same name:

`git worktree add ../[BRANCHNAME]`

And to delete the worktree (this does not delete the branch):

`git worktree remove ../[BRANCHNAME]`

One thing to note about worktrees and `diffuse`. There is a handy shell alias that allows `diffuse` to work well in a worktree environment (the following is for csh, modify to your own shell):
```
alias gitdiff 'git difftool --tool=diffuse --no-prompt \!*'
```
otherwise, `diffuse` does not seem to be able to query the git resources to reconstruct the HEAD version of whatever you are differencing (it normally does that on its own). If you launch `diffuse <filename>` and one panel is completely blank ... you are either on a worktree or the file is not under version control. That's your clue to use `gitdiff`. Of course, you could just use `gitdiff` in the first place ...

***
## Pull Requests

There is a lot to know about pull requests. My first suggestion is to search for 'GitHub Pull Requests'
to get background information. The terms used here refer specifically to the way
we operate with the DART project. 

### Issuing a pull request

The 'big picture' view is that you have forked the DART project to create your own repository on Github
and then cloned your repository to some machine. Your repository on GitHub will have a remote name of 'origin'. At some point, you something to share with the rest of the project. The phases are: 
* issue a pull request
* people comment on the pull request
* people make suggestions
* you implement and test the suggestions on your local machine
* you push these changes to your GitHub repository (same branch)
* people love what you did and would love it even more if you changed one more thing
* you implement and test the new changes on your local machine
* you push these changes to your GitHub repository (same branch)
* people relent, resolve the comments, and approve the pull request
* someone with write/admin privileges merges the pull request.

Good practice dictates that the stuff to share is on a branch that has a different name than 'main'.
There is no real difference between any of the branches, and there is nothing special about 'main'
other than we will ultimately use it to consolidate all the code we want to use as the basis for the next release. We keep 'main' current and well-tested. It is a good idea to keep your development branches consistent with 'main'. Any tagged release will get bugfixed, but that's all.

Back to pull requests.
1. Create a temporary branch with a short name that captures something about what your branch does. It is a good idea to create a new branch rather than use your existing development branch for reasons that may become apparent later.
   - `git checkout -b [new_branch_name] [existing_tested_branch]`
2. Push your new branch to your GitHub repository
   - `git push origin [new_branch_name]`
3. Go to your GitHub repository and use the web interface to create a pull request. Since you have just pushed a branch, GitHub generally prompts you with a banner item asking if you'd like to issue a pull request. There is always a button `New pull request` next to the `Branch` button from the 'Code' tab. Next to the 'Code' tab is a 'Pull Request' tab - you can use that too. Make sure you choose the proper branches ... the repository and branch you would like to merge ONTO will be on the left, your repository and new branch should be on the left.
GitHub provides an arrow to denote the intended flow of information. Everyone on the DART team gets notified of every pull request to NCAR/DART.
4. The pull request 'Conversation' tab is really useful. If you have a specific reviewer in mind, use the 'reviewers' button - be aware that after you select a reviewer and 'click somewhere' to end the selection process, it takes a second for the reviewer to appear in the reviewer list.
5. At some point, someone takes a look and makes comments - hopefully by clicking on the little '+' symbol near
each line they'd like to comment on. If they choose the 'Start a Review' option, all the comments get digested into a single email when they 'Submit Review'. Otherwise, each comment spawns an email.
6. Respond to the comments using the same facility. If the comment thread is resolved to everyone's satisfaction, resolve the comment.
7. If you need to make changes, make them **on the same branch** on your machine and test them. If they pass,
you can simply push that branch to your GitHub repository again and the pull request _automatically_ reflects the new content. Beautiful. You do not need to issue another pull request.
8. When the pull request gets merged, you can take the opportunity to make your repositories consistent.
The following command will merge the changes to whatever branch you have checked out on your local machine.
The `-s recursive -Xpatience` options are pretty nice and do a better job of presenting any conflicts.
   - `git pull -s recursive -Xpatience upstream <upstream_branch_in_question>`
9. Delete the temporary branch that was used to create the pull request.

Since reviews are not instantaneous, it is nice to be able to continue working. This is one of the benefits of
creating a temporary branch. Your development work can continue and if you need to go back to make changes, you can check out the temporary branch, make the change, push it, then check out your development branch and keep going. Whatever new development is happening is then not part of the updated pull request (unless you want it to be).

### Reviewing a pull request

If you have been asked to review a pull request, it may be necessary to actually run and test someone's request.
If you have write access to the repository that will ultimately be modified, the GitHub 'conversation' view will have a subtle link to the 'command line instructions' next to the big green 'Merge pull request' button. The link will provide explicit instructions with actual repository and branch names. Nice. Be aware that they also provide instructions ('Step 2') on how to make changes and 'update on GitHub'. If you choose to perform their
last step: `git push [remote] main`; you are actually **merging and closing** the pull request!

If you have read access to the requestor's GitHub repository, you can pull a copy of that branch and test it.
As always, things go smoother if you have all your modifications committed or stashed. The process is something like:
```
git checkout -b [user-users_merge_branch] [whatever_branch_they_are_wanting_to_contribute_to]
git pull https://github.com/[their_github_username]/[their_fork_name] [users_merge_branch]
```
If you are reading this paragraph, you don't have write permission to the upstream repository, so you don't have
to worry about that responsibility. Making comments and suggestions, yes; actually merging, no.

***
## Pull Request Cleanup

This section could also be called 'How do I delete a local branch if it has been deleted on the remote?'
After a feature branch Pull Request has been merged, it is good style to delete the feature branch. Since developers typically have multiple clones of the feature branch, and may have multiple remotes with that same feature branch, trying to keep everyone consistent can be a challenge.

You can use the `git fetch --prune` command to delete resolved/removed branches on a repository (presuming that branch has been removed from the remote). _The `git fetch` command will still fetch new content from the remote._ It always feels more comfortable if you know what is going to happen:

`git fetch --dry-run --prune [REMOTE]`

If this looks good to you, go ahead and

`git fetch --prune [REMOTE]`

According to an article on Stackoverflow https://stackoverflow.com/questions/2003505/how-do-i-delete-a-git-branch-locally-and-remotely ... if you have deleted a branch locally and want to remove it from a remote, there is some obtuse syntax:

`git push [REMOTE] :[BRANCHNAME]`

***
## Nuisance Changes

### Files that are not under version control ... 
This is easy ... create a .gitignore file and add the filename there. Be careful, if you ignore 'filter`, it will actually ignore the filter directory as well as the file (which is sensible behavior because in *nix, directories are just files too).

### For files that are version controlled ...

This is a tricky one. Because of the differences in compiler support for the 'system' command, and the fact that when we compile _with_ MPI vs _without_, some files change every time you switch compilers or compile with MPI. These are not meaningful changes that should be committed to the repository. Similarly, there are output files for the low-order models that are provided simply to aid in testing and changes to these files are not meaningful and should not be committed. git provides two mechanisms for 'ignoring' 
https://stackoverflow.com/questions/13630849/git-difference-between-assume-unchanged-and-skip-worktree
indicates that it might be useful to use the --skip-worktree for things like the `mpi_utilities_mod.f90`. Since I have not explored whether or not these changes survive 'push'es - I am not yet willing to recommend them for general use.

```
git update-index --skip-worktree
git update-index --assume-unchanged
```

