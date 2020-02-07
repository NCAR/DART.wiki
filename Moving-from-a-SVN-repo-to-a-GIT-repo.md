# Moving from an SVN sandbox to a GIT repository.

Many of us have existing projects from the DART subversion server
https://svn-dares-dart.cgd.ucar.edu/DART which was switched to a readonly state in the summer of 2019.

Transitioning to GitHub will allow improved collaboration and is intended to make it
easier for people to contribute code.
This document is intended to provide help moving from your svn working directory to a git repository.
This document starts out from the perspective that you have already cloned a DART repository onto the same filesystem that contains a svn working directory that has uncommitted changes, new files, etc.
Let's call these directories **dartGIT** and **dartSVN**, respectively.

## The overall process is basically
1. Figure out which svn branch and version you are using.
2. Find the matching git equivalent.
3. Copy any modified files or desired unversioned files from the svn directory to the git directory.
4. Commit what should be committed to the git repository (skip object files, executables, etc.)
5. Check to make sure the directories are equivalent.
6. Run a short test in each to make sure they produce the same result.

### 1. The first step is to figure out which svn branch and version you are using:
```
0[1008] machine:~/dartSVN % cd dartSVN
0[1009] machine:~/dartSVN % svn info
Path: .
Working Copy Root Path: /Users/me/dartSVN
URL: https://svn-dares-dart.cgd.ucar.edu/DART/branches/rma_trunk
Relative URL: ^/DART/branches/rma_trunk
Repository Root: https://svn-dares-dart.cgd.ucar.edu
Repository UUID: dfa8782c-da17-4c45-ba5c-5625b50a00d6
Revision: 13211
Node Kind: directory
Schedule: normal
Last Changed Author: someone@ucar.edu
Last Changed Rev: 13211
Last Changed Date: 2019-07-31 08:56:01 -0600 (Wed, 31 Jul 2019)
```

### 2. Then, find the appropriate GIT branch and matching hash.
```
0[1010] machine:dartSVN % cd dartGIT
0[1011] machine:dartGIT % git log > full_git_log.txt
```

The DART conversion from svn to git resulted in git log entries that contain the svn branch and svn revision number:

```
commit 773e6a23b0b73a2a11c2188d22626614950d0130
Author: John Doe <someone@ucar.edu>
Date:   Wed Jul 31 14:56:01 2019 +0000

    add the start of a test for our sort routines.
    for sorts there are two things to test - that it gives
    the correct results, and that it is fast.  so there are
    some starts of timing routines in this test as well.

    git-svn-id: https://svn-dares-dart.cgd.ucar.edu/DART/branches/rma_trunk@13211 dfa8782c-da17-4c45-ba5c-5625b50a00d6

    Former-commit-id: 4b6bb6ed15d572754a95b0bc04382035b4905ed0
```

Use the git commit hash to check out the matching git version of the svn revision.

```
0[1012] machine:dartGIT % git checkout 773e6a23b0b73a2a11c2188d22626614950d0130
Updating files: 100% (929/929), done.
Note: switching to '773e6a23b0b73a2a11c2188d22626614950d0130'.

You are in 'detached HEAD' state. You can look around, make experimental
changes and commit them, and you can discard any commits you make in this
state without impacting any branches by switching back to a branch.

If you want to create a new branch to retain commits you create, you may
do so (now or later) by using -c with the switch command. Example:

  git switch -c <new-branch-name>

Or undo this operation with:

  git switch -

Turn off this advice by setting config variable advice.detachedHead to false

HEAD is now at 773e6a23b
    add the start of a test for our sort routines.
    for sorts there are two things to test - that it gives
    the correct results, and that it is fast.  so there are
    some starts of timing routines in this test as well.
0[1013] machine:dartGIT %
```

From there, you can create a git branch with whatever name you like.

### 3. Determine what files exist in the svn directory that you want in the git directory and copy them over.

You are on your own here, but 
```
0[1020] machine:dartGIT % cd dartSVN
0[1021] machine:dartSVN % svn status
```
will give you a pretty good idea.

### 4. Use git in the normal fashion to commit what you like.


### 5. Check to make sure the two directories are compatible - or - make sure you didn't miss anything.

I have written a script that will compare two directories and log all the files that are identical (excluding changes from SVN keywords) and put up a graphical comparison of the ASCII files that are different. If binary files are different, they are flagged as different in the run-time output. It is wise to capture the run-time output and search for differences.

https://www.image.ucar.edu/pub/DART/CompareDirectories.csh.gz

Uncompress the file, open it up and figure out what it is doing (always a good idea), and then run it.
If you run it with no arguments, it provides user notes:

```
0[1030] machine % ./CompareDirectories.csh
 
usage(csh): CompareDirectories.csh Directory1 Directory2 [copy]      |& tee log.txt
usage(sh):  CompareDirectories.csh Directory1 Directory2 [copy] 2>&1 |  tee log.txt
 
Recursively compares Directory1 with Directory2
If the same filename appears in both directories and the contents
are different, diffuse will be used to display the differences.
 
If you want to copy the unique files from Directory1 to Directory2,
supply the optional 'copy' argument.
```

left off here ...