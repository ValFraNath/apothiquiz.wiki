# Github Repository Guidelines

The _main_ branch of this repository is `main` (see [why we don't use `master`](https://github.com/github/renaming#renaming-the-default-branch-from-master)), and it contains the latest functional code. It is continuously deployed to [guacamole.valentin-perignon.fr](https://guacamole.valentin-perignon.fr).

<!-- Each time we want to do a release, we create a Github release and fill the changelog there. The release is then deployed [here](https://guacamole.nathanaelhoun.fr). -->

Developement (both bug fixes and new features) Pull Request are made against `main`. They must match several criteria before being merged:

- Pass the Github CI worflows, with node v14, which run tests, ensure that the app still builds, and also checks for linting issues
- Check that images are compressed with the [`CalibreApp Image Action`](https://github.com/marketplace/actions/image-actions)
- Be reviewed by at least one developer
- The PR must have a proper (read descriptive) title, because it will be the title of the merged commit

# Releases

We try to follow the [semantic versioning](https://semver.org) version scheme. Releases and changelog can be found in [our Github Releases](https://github.com/ValFraNath/guacamole/releases).

# Coding conventions

## JavaScript

We use the almost [default Prettier configuration](https://prettier.io/docs/en/options.html), with a printWith of 100 because we have big screens.

## SASS

We follow the [Sass Pattern 7-1](https://gist.github.com/rveitch/84cea9650092119527bc).
