# Github Repository Guidelines

The _main_ branch of this repository is `main` _(see [why we don't use `master`](https://github.com/github/renaming#renaming-the-default-branch-from-master))_, and it contains the latest functional code. It is continuously deployed to [beta.glowing-octo-guacamole.nathanaelhoun.fr](https://beta.glowing-octo-guacamole.nathanaelhoun.fr).

Each time we want to do a release, we create a Github release and fill here the changelog. The release is then deployed [here](https://glowing-octo-guacamole.nathanaelhoun.fr).

Developement (both bug fixes and new features) Pull Request are made against `main`. They must match several criteria before being merged:

- Pass the `Build and test` CI job, with node v14, which also checks for linting issues
- Check that images are compressed with the [`CalibreApp Image Action`](https://github.com/marketplace/actions/image-actions)
- Do not contain "WIP" in the title, check by the [WIP App](https://github.com/apps/wip)
- Be reviewed by at least one developer

# Releases

We follow the [semantic versioning](https://semver.org) version scheme. Releases and changelog can be found in [our Github Releases](https://github.com/nathanaelhoun/glowing-octo-guacamole/releases).

# Coding conventions

## JavaScript

We use the almost [default Prettier configuration](https://prettier.io/docs/en/options.html), with a printWith of 100 because we have big screen

## SASS

We follow the [Sass Pattern 7-1](https://gist.github.com/rveitch/84cea9650092119527bc).
