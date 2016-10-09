# Git Library libgit2

Libgit2 is a portable, pure C implementation of the Git core methods provided as a re-entrant linkable library with a solid API, allowing for native speed custom Git applications in any language which supports C bindings.

The advantages in using libgit2 are:
* taking advantage of a free and working popular version control system rather than creating one from scratch
* being able to use existing repository systems such as github or bitbucket directly through libgit
* allow the project to, once the library is understood, to concentrate on its particular context and challenges, namely 3D animation 

For this project, we will only be using a small subset of the libgit2 methods. The strict necessary to implement for animation. The methods that will be adapted can be divided into to parts. Methods dealing with the repository and methods dealing with the files being worked on.


### Initialize repository (git init)

If we wish to create a git repository locally, we must call the git_init function. There exists many ways to initialize a repository using libgit2 depending on whether we wish to include init options or not.  

```C
int error;
git_repository *repo = NULL;
git_repository_init_options opts = GIT_REPOSITORY_INIT_OPTIONS_INIT;
/* Customize options */
opts.flags |= GIT_REPOSITORY_INIT_MKPATH; /* mkdir as needed to create repo */
opts.description = "My repository has a custom description";
error = git_repository_init_ext(&repo, "/tm`p/…", &opts);
```

### Clone
Another option to create a repository is to clone an existing one. Cloning a repository using libgit2, where url is the url of the repository and path the location of where to clone the repository.

Git_clone_options is a structure in libgit2 that can be used to add options to the clone method.

```C
git_clone_options* options = null;
git_repository* repository = null;
int r = git_clone(&repository, url, path, options);
git_repository_free(repository);
```


### Add and Remove

Once a repository exists, we must tell git which files we are adding to it. This is done in libgit2 through the git_add methods. Adding a single file is done by:

```C
/* Force a single file to be added (even if it is ignored) */
error = git_index_add_bypath(idx, "path/to/file.py");
```

and removing a single file 
```C
error = git_index_remove_bypath(idx, "path/to/file.py");
```

It is also possible to add and remove multiple files at the same time:

```C
typedef struct { /* … */ } match_data;
int match_cb(const char *path, const char *spec, void *payload)
{
  match_data *d = (match_data*)payload;
  /*
   * return 0 to add/remove this path,
   * a positive number to skip this path,
   * or a negative number to abort the operation.
   */
}

const char *paths[] = {"src/*", "test/*"};
git_strarray arr = {paths, 2};

/* Add matching files (this skips ignored files) */
match_data d = {0};
int error = git_index_add_all(idx, &arr, GIT_INDEX_ADD_DEFAULT,
                              match_cb, &d);
/* … or remove them */
error = git_index_remove_all(idx, &arr, match_cb, &d);

/* Something like 'git add .' */
error = git_index_update_all(idx, &arr, match_cb, &d);
```

### Diff

Diffing is important to find what has been modified between two version of files or project. Libgit2 allows diffing between:
* the index to the work directory (Workdir)
       `int error = git_diff_index_to_workdir(&diff, repo, NULL, NULL);`
* HEAD to index
       `int error = git_diff_tree_to_index(&diff, repo, tree, NULL, NULL);`
* HEAD to work directory (Workdir)
       `int error = git_diff_tree_to_workdir_with_index(&diff, repo, tree, NULL);`
* Commit and its parent
       `int error = git_diff_tree_to_tree(&diff, repo, commit_tree, parent_tree, NULL);`
* for rename detection
       `int error = git_diff_find_similar(diff, &opts);`
* iterating deltas
       `int error = git_diff_foreach(diff,
                             each_file_cb,
                             each_hunk_cb,
                             each_line_cb,
                             &d);`
* for generating patches
       `int error = git_patch_from_diff(&patch, diff, 0);`


### Branch and Checkout
Branches are an arguably one of the most important aspects of version control systems as they allow the existence of multiple versions of the project easily without interference from one branch to the other.

Creating and deleting branches are done using the git_branch methods from libgit2. Creating a simple branch:
`int error = git_branch_create( &branch, open_repo, "MyNewBranch", target, 0 );`
And deleting it:
`int error = git_branch_delete(git_reference *branch);`

To move from one branch to another, libgit2 uses the git_checkout methods.
### Commit



### Stash

### Push

### Pull

### Merge