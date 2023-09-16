Following the [[title noun|Title Nouns]] of the commit title, each title must contain a [semver](https://semver.org/) flag indicating the impact a commit will have on the [semver](https://semver.org/) version number of a package. Please see the following list for all of the available flags and their usage:

1. `!` Breaking change to the external API, requiring [semver](https://semver.org/) major update
2. `^` Minor change to the external API, requiring [semver](https://semver.org/) minor update
3. `~` Patch to the external API, requiring [semver](https://semver.org/) patch update
4. `=` Internal change which does not propagate changes to the external API, and therefore does not require [semver](https://semver.org/) change or changelog entry
5. `?` Other, reserved for build and revert commits

These flags are chosen to be as consistent with current standards as possible, based on the following factors:

1. Existing use of `!` (exclamation mark) flag to notify breaking changes by the [conventional commit format](https://www.conventionalcommits.org/en/v1.0.0)
2. Existing use of the `^` (caret) and `~` (tilde) flags to denote version ranges of software packages used in project in, such as in a `package.json` file [explained here](https://nodesource.com/blog/semver-tilde-and-caret/)
3. `=` (equal sign) flag to indicate that changes make no difference to the version of the distributed software/external API
4. `?` (question mark) flag to denote the fact that the version change of a given commit is uncertain

The [semver](https://semver.org/) flag should always be decided solely based on the minimum type of version change (i.e. major, minor, patch, or unchanged) that will be required at the next build/software release. Note that the minimum version change at the next release is determined by changes to the *external* API; i.e. version numbers are for end users, and commits are for developers (see these [version increment](https://gitversion.net/docs/reference/version-increments) and [breaking vs non-breaking change](https://github.com/microsoft/FluidFramework/wiki/Breaking-vs-Non-breaking-Changes) notes for more). Please see Although certain [[title nouns|Title Nouns]] and or [[summary verbs|Summary Verbs]] will commonly be used with certain flags, the [[title nouns|Title Nouns]] and [[summary verbs|Summary Verbs]] can in no way mandate the use of a given [semver](https://semver.org/) flag.