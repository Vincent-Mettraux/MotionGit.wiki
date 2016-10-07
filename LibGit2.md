# Git Library libgit2

Libgit2 is a portable, pure C implementation of the Git core methods provided as a re-entrant linkable library with a solid API, allowing for native speed custom Git applications in any language which supports C bindings.

The advantages in using libgit2 are:
* taking advantage of a free and working popular version control system rather than creating one from scratch
* being able to use existing repository systems such as github or bitbucket directly through libgit
* allow the project to, once the library is understood, to concentrate on its particular context and challenges, namely 3D animation 

For this project, we will only be using a small subset of the libgit2 methods. The strict necessary to implement for animation. The methods that will be adapted can be divided into to parts. Methods dealing with the repository and methods dealing with the files being worked on.



### Clone
Cloning a repository using libgit2, where url is the url of the repository and path the location of where to clone the repository.

Git_clone_options is a structure in libgit2 that can be used to add options to the clone method.

`statis int clone(const char* url, const char* path){
     git_clone_options* options = null;
     git_repository* repository = null;
     int r = git_clone(&repository, url, path, options);
     git_repository_free(repository);
     return r;
}`

### Add

### Diff

### Branch

### Commit

### Stash

### Push

### Pull

### Merge