# Using GIT for DART development

In this page we discuss the Git best practices and procedures for developing the Data Assimilation Research Testbed (DART). This page is intended for both internal as well as external developers who would like to contribute to DART. For more information on DART, see https://github.com/NCAR/DART/blob/master/docs/pages/Getting_Started.md, and for general purpose information on Git, see https://en.wikipedia.org/wiki/Git

## Purpose of this document (why am I reading this?)

Git is an industry-standard platform for source control, code revision, and making it easier for a team to develop software. Git is **not** a substitute for effective communication, good code design, or following development practices. This document is intended to bridge the gap between the tools provided by Git and Github.com and effectively using those tools in "people-space." 

## Do's and don'ts 

This section gives a list of things you **should** do as well as things you **should not** do (don'ts).

**DO**:
- Be in contact with the DART development team (dart@ucar.edu) to make sure you are not duplicating effort, the basic code ideas/locations seem reasonable, etc.
- Fork DART or DART_Development (detailed below)
- Make a feature branch off of your fork (detailed below)
- Keep your additions as modular and self-contained as possible
- Test your code before committing it
- Make a pull request to merge your changes


**DO NOT**:
- Try to commit directly onto the master branch 
- Combine several "features" onto a single branch
- Let your code get far out-of-date with the master (merging can be difficult)
- Commit code that does not compile ("commit" means it compiles)