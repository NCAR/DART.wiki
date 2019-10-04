To test the generation of the Fortran documentation, we use FORD and some other bits which can be run locally - inside a docker container. (Easier than trying to install FORD and its dependencies on your local O/S). Must have docker running locally, naturally.

> cd /git/DART\
> docker run -it -v `pwd`:/work timhoar/dart_docs\
> cd /work/docs\
> ford ford_config.md