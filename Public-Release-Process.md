## Tags
We tag every new release we push from the private repository to the public one.
The current format for tags is `X.Y.Z` with `X` as the major version and `Y` as the minor version.
We currently increment `Z` for each small release, and will increment the others as needed.

We may want to consider switching to [Semantic Versioning](https://semver.org/), which clearly specifies when to increment each component.

## Release Process
There are several steps to take to create a new tag and publish it to the public repository at https://github.com/immunant/c2rust:
* On the private repo, create the new tag:
  ```
  $ git tag X.Y.Z
  ```
* Push that tag to the public repository, where `public-mirror` is the remote for the public repository:
  ```
  $ git push public-mirror X.Y.Z
  ```
* Optional: merge the new tag into the public master, then push it:
  ```
  $ git checkout public-master
  $ git merge X.Y.Z
  $ git push public-mirror public-master:master
  ```

The steps above operate on a local repository that has two remotes, one for the private repository and one for the public one. With this setup, the same tags can be kept in sync across both repositories, and the public master branch is managed under a separate name, e.g., `public-master`.
Here is the branch configuration from my `.git/config`:
```
[remote "origin"]
        url = git@github.com:GaloisInc/C2Rust.git
        fetch = +refs/heads/*:refs/remotes/origin/*
[branch "master"]
        remote = origin
        merge = refs/heads/master

[remote "public-mirror"]
        url = git@github.com:immunant/c2rust.git
        fetch = +refs/heads/*:refs/remotes/public-mirror/*
[branch "public-master"]
        remote = public-mirror
        merge = refs/heads/master
```

Other git setups may also work, as long as the outcome is the same and the tags match between the two repositories.

**WARNING!!!** Be very careful not to mix the `master` and `public-master` branches. Accidentally pushing `master` to the public repository will completely bypass this release process.