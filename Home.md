## Summary

This document proposes a lightweight and opinionated standard for writing git commit messages called simply the lightweight commit format. The lightweight commit format is heavily inspired and influenced by the [conventional commit format](https://www.conventionalcommits.org/en/v1.0.0), and by the [keep a changelog](https://keepachangelog.com/en/1.1.0) project. Note that the lightweight commit format has no strict direction with respect to the size of a commit, however for best results it is advised that developers keep their commits as small as possible, preferably adopting [atomic commits](https://en.wikipedia.org/wiki/Atomic_commit) wherever possible. In this manner, commits will be concerned with only one "thing", and therefore concise commit messages will be easier to write.

## Motivation

The main motivation behind creating this standard for writing git commits is a personal drive to standardise the way I write git commits in my own projects. Please see the following list of goals in writing this standard:

1. Reduce unnecessary characters in the title of the git commit, maximising the space available for the summary
2. Reduce potential ambiguity on the usage of [conventional commit format](https://www.conventionalcommits.org/en/v1.0.0) nouns
3. Reduce overlap between [conventional commit format](https://www.conventionalcommits.org/en/v1.0.0) nouns, git commit summary lead imperative verbs, and changelog sections suggested by the [keep a changelog](https://keepachangelog.com/en/1.1.0) project
4. Increase clarity with respect to the impact a commit will have on the [semver](https://semver.org/) version number of a package 
5. Increase git log utility in automatically generating prompts for package changelogs upon release of a new version
6. Increase visual uniformity across git commit titles so that they can be scanned more easily when they are logged
