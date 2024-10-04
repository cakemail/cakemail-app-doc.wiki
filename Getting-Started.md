# Welcome!

# Where the code lives

The Cakemail APP project includes some repositories other than this one:

- cakemail-app-components: This repository contains the source code for the UI components library.

# Repository File Structure

- `assets` contains all the source code and assets
- `public` contains the bootstrap files

# Issue flow

- Known bugs and new features are tracked using [GitHub issues](https://github.com/cakemail/cakemail-app/issues).  Issue [labels](https://github.com/cakemail/cakemail-app/labels) are used to sort and search.
- Once you have completed your work on the issue, submit a pull request against the repository **dev** branch

# Development Process

If you are new to Git, the development process can be tricky at first.  If you have questions, feel free to ask them on the [discussions](https://github.com/cakemail/cakemail-app/discussions) page.

Here is a quick tutorial on how to get started:

1. Install node.js, which automatically installs the npm package manager.
2. Fork the cakemail-app repository into your own GitHub account.
3. Clone your new fork of the repository onto your local computer.
```
$ git clone https://github.com/YOUR_USERNAME/cakemail-app.git
```
4. Navigate into the project folder and install the dependencies using npm:
```
$ cd cakemail-app
$ npm install
```
5. Start the project locally:
```
$ npm run start
```

# Project Lifecycle

The project has two main branches and three specialised branch naming schemes:

1. `master` branch holds the production code; it is tested and ready. It is the stable branch.
2. `dev` branch is ahead of master and holds features that were selected for the next release. It is the default branch.
3. `feature/*` branches are usually create from master, sometimes from dev and sometimes from features. They hold features to be integrated back into `dev` after it is tested and verified on your local machine.
4. `release/*` branches are created from `dev` and are _feature freeze_; they are created when the `dev` and will not receive new features. Changes to `release` branches must be stabilisation-related.
5. `hotfix/*` branches hold important bugfixes that cannot wait for the next release cycle to be deployed.

## Fork and Upstream

A `fork` is a copy of the main repository code.  It is your workspace, you can organise it as it pleases you.  When your code is ready to be integrated into the main repository, called the `upstream`, a `pull request` is opened and will be reviewed by the project maintainers.  If the code meets the requirements, it will be merged and deployed in the next release.

## Preparing for a new feature

Generally speaking, a new feature starts from the `master` branch and builds on it.  To to this, first fetch the latest version of `upstream` code.  Sometimes, work can start from the `dev` branch but be aware that this branch contains undeployed

```
$ git fetch upstream
```

Before starting your work, create a local branch from the upstream/master branch

```
$ git checkout -b feature/my-feature upstream/master
```

# Preparing a Pull Request

## Saving your work

Once your work is done, add and commit your work to your feature branch

```
$ git add -u
$ git commit
```

## Update

Pull requests are much easier when the base code is up to date. You can use `git rebase` to update your code and apply your changes on top of the last version.

### Apply the updated baseline

Get the latest version of the `upstream` repository and rebase your work on top of the target branch (dev)

```
$ git fetch upstream
$ git rebase upstream/dev
```

## Publishing your branch

Once rebased, push your branch to your fork repository. From there, a Pull Request will be initiated.

```
$ git push origin feature/your_feature
```

# Code Standards and Project Requirements

Code submitted to the repository must meet a set of minimum requirements:

## Linting

to be defined

## Code Standards

to be defined

## Unit Tests and Coverage

to be defined