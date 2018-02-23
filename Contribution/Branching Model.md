[< Back](Guide.md)

# Branching Model
This document describes the branching model that should be followed
within the project. The used model has been inspired by ['A successful
Git branching model'](http://nvie.com/posts/a-successful-git-branching-model/)
by Vincent Driessen.

## Branch types
The model has five types of branches, of which `master` and `develop` are the
most important ones. Below a short description:

Branch | Description | Branch off from | Merge back to | Protection
-------|-------------|-----------------|---------------|-----------
`master` | Main branch which **always contains a stable release**.  | - | - | Changes only via reviewed pull request and squash merging
`hotfixes-*` | Branch for fixing bugs found in the release or master branch | `master` or `release` | `develop` and (`master` or `release`) | None
`release-*` | Branche(s) for a coming release. | `develop` | `develop` and `master` | Changes only via reviewed pull-request
`develop` | Branch containing the version which is currently under development, but always production ready. It should always contain a working product. | `master` or `release` | - | Changes only via reviewed pull requests and squash merging
`feature-*` | Branches for development of new features. | `develop` | `develop` | None

![](../assets/img/branching_model.png)