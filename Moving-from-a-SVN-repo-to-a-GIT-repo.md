# Moving from an SVN sandbox to a GIT repository.

Many of us have existing projects from the DART subversion server
https://svn-dares-dart.cgd.ucar.edu/DART which was switched to a readonly state in the summer of 2019.

Transitioning to GitHub will allow improved collaboration and is intended to make it easier for people to contribute code.  This document is intended to provide help moving from your svn sandbox to a git repository.
This document starts out from the perspective that you have already cloned a DART repository onto the same filesystem that contains a svn sandbox. Let's call these directories **dartGIT** and **dartSVN**, respectively.

## The overall process is basically
1. Figure out which svn branch and version you are using.
2. Find the matching git equivalent.
3. Copy any modified files or desired unversioned files from the svn directory to the git directory.
4. Commit what should be committed to the git repository (skip object files, executables, etc.)
5. Check to make sure the directories are equivalent.
6. Run a short test in each to make sure they produce the same result.

### The first step is to figure out which svn branch and version you are using:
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

Then, find the appropriate GIT branch and matching hash.
```
0[1010] machine:dartSVN % cd dartGIT
0[1011] machine:dartGIT % git log > full_git_log.txt
```

The conversion from svn to git resulted in git log entries that contain the svn branch and svn revision number:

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

<left off here>