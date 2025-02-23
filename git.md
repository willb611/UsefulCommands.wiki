# Show me what changed
```git diff -C -M40 <commit-hash>```
* -C = detect renames
* -M40 = consider a delete/add pair to be a rename if no more than 40% of file changed


# Create git tag with a message
`git tag -a 1.1 -m "Release version 1.1 with changes to UI"`


# List all tags, with at most x lines of output (if annotated tag).
`git tag -nx`

# Eg, show all tags with at most 2 lines from tag message:
`git tag -n2`


# Git diff output linewrap
If using less as pager (the default?) type -S while viewing the diff to reenable line wrapping

# Show tracked files on whatever HEAD is pointing at
`git ls-tree -r HEAD --name-only`

# Delete branches which are merged into the current branch (and are behind HEADn and not called master or main or dev)
`git branch --no-color --merged | egrep -v "(^\*|master|main|dev)" | xargs git branch -d`

# Purge and clean the repository
- Be warned, I think this clears out the git stash :( 
- https://stackoverflow.com/questions/1904860/how-to-remove-unreferenced-blobs-from-my-git-repo
- `git -c gc.reflogExpire=0 -c gc.reflogExpireUnreachable=0 -c gc.rerereresolved=0 -c gc.rerereunresolved=0 -c gc.pruneExpire=now gc`

# Terminate Gradle instances
Terminate Gradle instances while in a project which has the Gradle wrapper.

`./gradlew --stop`

Alternatively from within a location which does not have the Gradle wrapper:

`gradle --stop`

# Submodules!
Basically submodules let you have nested git repositories. Mainly useful if you want to keep a snapshot of another repository to read from. Not the best use case if you expect to be writing to the submodules a lot.

`man git-submodule`

## Clone module which has submodules (possibly recursive)
`git clone --recursive`

## Ensure child submodules, using the commit specified by the parent module
`git submodule update --recursive`
Note that this won't force download of child repositories, to do use instead:
`git submodule update --init --recursive`

## Ensure latest version of all child submodules
`git submodule update --remote`
Note that this won't force download of child repositories, to do use instead:
`git submodule update --init --recursive`
