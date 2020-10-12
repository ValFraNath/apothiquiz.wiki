Coding conventions & Repository guidelines
==========================================

## Github Repository Guidelines

This repository contains two major branches:

- `main`, the _main_ branch, with the latest code _(see [why we don't use `master`](https://github.com/github/renaming#renaming-the-default-branch-from-master))_. It is continuously deployed to [beta.glowing-octo-guacamole.nathanaelhoun.fr](https://beta.glowing-octo-guacamole.nathanaelhoun.fr).
- `production`, the _production_ branch, with code which must be stable and working correctly at any time. It is continuously deployed [here](https://glowing-octo-guacamole.nathanaelhoun.fr).

Developement (both bug fixes and new features) Pull Request are made against `main`, and when features have been implemented and validated, we can do a release and merge it into the `production` branch. Only very important and urgent fixes can be directly merged to the `production` branch.

PRs made against `main` must match several criteria:

- Pass the `Build and test` CI job, for node v14
- Check that images are compressed with the [`CalibreApp Image Action`](https://github.com/marketplace/actions/image-actions)
- Do not contain "WIP" in the title, check by the [WIP App](https://github.com/apps/wip)
- Be reviewed by at least one Code Owner



## Coding conventions

### JavaScript

We use the [default Prettier configuration](https://prettier.io/docs/en/options.html).

### SASS

We follow the [Sass Pattern 7-1](https://gist.github.com/rveitch/84cea9650092119527bc).

## API

API documentation can be found [here](https://web.postman.co/collections/12964640-edb9f396-5c5b-4122-b35c-b7c9a0e37df9?version=latest&workspace=dc3ec45b-bac4-4c20-8563-b0c2a0a8d465).
