[< Back](../Home.md)

# Contribution Guide
To ensure smooth project development and a high quality result, please
follow this Contribution Guide. It contains details of the entire
process, from creating a branch to the pull request, from writing code
to committing it.

Contributing consists out of the following phases:

1. Creating a new branch
1. Write, document and test new or updated code
1. Commit it and go back to step 2 if not yet completed
1. Create a pull request to the correct branch

## 1. Creating a branch
Please study the [branching model](Branching%20Model.md) to see how you
should create a new branch. Typically,
you will or:

* Branch of from `develop` to create a new feature in your new branch:
`feature-<your-feature>`
* Branch of from `develop`, `release` or `master` to fix a bug in your
new branch: `hotfix-<fixed-bug>`

## 2. Coding
This section specifies how all pieces of code should be
*written*, *documented* and *tested*, in order to guarantee code quality
and guarantee that it is very well possible to build upon the code. Following
these requirements is **mandatory** for code to be approved.

In this project, convention is preferred over configuration. This means
that no exceptions are allowed to the given conventions except explicitly
specified.

These conventions are divided into three sections:

* [Writing code](Writing%20code.md)
* [Documenting code](Documenting%20code.md)
* [Testing code](Testing%20code.md)

## 3. Committing your code
To make sure commits are used the right way, follow the following guidelines:

1. Choose which (part of a) feature you'd like to commit. Commit only
one (part of a) feature at a time.
1. Only select files which actually play a role in your feature. Change
other files via a separate commit.
1. Make sure that all 'Before Commit' actions are checked
1. Make sure there are no warnings (everything is green)
1. Give a your commit a clear name, so that it is clear what was
changed. For complex commits, use a description. For instance:
```
#!python
# Good commit message
Updated Commit Guideline with Before Commit actions

# Bad commit messages
Added Before Commit
Updated guideline
```

## 4. Pull request
When your feature or bug-fix is finished you create a pull request.
Please see the [branching model](Branching%20Model.md) to see to which
branch(es) you should merge back. Please include the following in your
pull request:

* A clear title
* A clear and short description about what this pull request changes to
the current product
* Also add additional info about why you took certain decisions, if this
may not be clear in the first place.


Your pull request has to be reviewed
by at least one person, depending on the branch.