# Contribution Guide

> Forked from [Anthony's](https://github.com/antfu/contribute).

Hey there! I'm really excited that you are interested in contributing. This is a general contribution guide for most of [Lumirelle's projects](https://lumirelle.me/projects). Before submitting your contribution, please make sure to take a moment and read through the following guide:

## 🤖 Using AI

You're welcome to use AI tools to help you contribute. But there are two important ground rules:

### 1. Never Let an LLM Speak for You

When you write a comment, issue, or PR description, use your own words. Grammar and spelling don't matter &ndash; real connection does. AI-generated summaries tend to be long-winded, dense, and often inaccurate. Simplicity is an art. The goal is not to sound impressive, but to communicate clearly.

### 2. Never Let an LLM Think for You

Feel free to use AI to write code, tests, or point you in the right direction. But always understand what it's written before contributing it. Take personal responsibility for your contributions. Don't say "ChatGPT says..." &ndash; tell us what _you_ think.

PRs that we consider fully vibe-coded may be closed without further explanation.

For more context, see [Using AI in open source](https://roe.dev/blog/using-ai-in-open-source).

## 👨‍💻 Repository Setup

In most of repositories, we use [Mise](https://mise.jdx.dev/) to manager dev tools and their versions (for example, Node.js), also tasks (for example, a `build` task), etc.

To set Mise up, just following [the official getting started guide](https://mise.jdx.dev/getting-started.html).

### Dev Tools

You can run the command `mise ls --local` in our repository to see what dev tools this repository is using.

### Tasks

You can run the command `mise tasks` in our repository to see the completely list of tasks defined in this repository.

## 🙌 Sending Pull Request

### Discuss First

Before you start to work on a feature pull request, it's always better to open a feature request issue first to discuss with the maintainers whether the feature is desired and the design of those features. This would help save time for both the maintainers and the contributors and help features to be shipped faster.

For typo fixes, it's recommended to batch multiple typo fixes into one pull request to maintain a cleaner commit history.

### Commit Convention

We use [Conventional Commits](https://www.conventionalcommits.org/) for commit messages, which allows the changelog to be auto-generated based on the commits. Please read the guide through if you aren't familiar with it already.

Only `fix:` and `feat:` will be presented in the changelog.

Note that `fix:` and `feat:` are for **actual code changes** (that might affect logic).
For typo or document changes, use `docs:` or `chore:` instead:

- ~~`fix: typo`~~ -> `docs: fix typo`

### Pull Request

If you don't know how to send a Pull Request, we recommend reading [the guide](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request).

When sending a pull request, make sure your PR's title also follows the [Commit Convention](#commit-conventions).

If your PR fixes or resolves an existing issue, please add the following line in your PR description (replace `123` with a real issue number):

```markdown
fix #123
```

This will let GitHub know the issues are linked, and automatically close them once the PR gets merged. Learn more at [the guide](https://docs.github.com/en/issues/tracking-your-work-with-issues/linking-a-pull-request-to-an-issue#linking-a-pull-request-to-an-issue-using-a-keyword).

It's ok to have multiple commits in a single PR, you don't need to rebase or force push for your changes as I will use `Squash and Merge` to squash the commits into one commit when merging.

## 🧑‍🔧 Maintenance

This section is for maintainers with write access, or if you want to maintain your own forks.

### Update Dependencies

Keeping dependencies up-to-date is one of the important aspects to keep projects alive and getting latest bug fixes on time. We recommend to update dependencies in weekly or bi-weekly intervals.

In most of repositories, we use agent skill `/justbump {mode}` to update dependencies, this skill will detect & record the managers it found, and it can orchestrate AI to help you update dependencies, update stale version marks, run checks and tests, commit and push, fix issues caused by updating, and perform emergency rollbacks when necessary.

**NOTICE: After bumpping, you must runing check, build and test to verify nothing breaks before pushing to the remote.**

### Releasing

Before you do, make sure you have lastest git commit from remote and all CI passes.

For most of the time, we do `mise run release`.

After running `mise run release`, it may prompts a list for the target version you want to release. After select, it will bump your version file and commit the changes with git tag.

Changelogs are always generated by GitHub Actions.

#### Releasing to NPM

<table><tr><td valign="top">

##### Manually

Build the package with `mise run build` and publish it to NPM with `nub publish [-r]`. The CLI will ask you to login.

**NOTE: We use Nub.js as the package manager for most of Node packages, and it's managed by Mise too, so you don't need to care about the setup. `-r` flag is necessary for pushing in a monorepo.** 

</td></tr><tr><td valign="top">

##### Via GitHub Actions

They will be triggered by the `v` prefixed git tag pushed by `mise run release`. The action is usually defined under `.github/workflows/release.yml`

If you want to create and publish your own fork, you should change the package name and publish it manually at the first time, then following the [guides](https://docs.npmjs.com/trusted-publishers) and setup trusted publishing on your NPM dashboard.

</td></tr></table>

## 🗒 Additional Info

In case you are interested in, here is Lumirelle's personal configrations and setups:

- [dotfiles](https://github.com/lyrachanter/dotfiles) - My dotfiles. 😃

Dev Tools

  - [Mise](https://mise.jdx.dev) - Your dev environment, prepped and ready
  - [hk](https://hk.jdx.dev) - Fast, powerful, and flexible hook management for modern development workflows
  - [Nub.js](https://nubjs.com) - The all-in-one JavaScript toolkit that augments Node.js instead of trying to replace it
  - ...
