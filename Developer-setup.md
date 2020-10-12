## Requirements
- [NodeJS](https://nodejs.org/en/) (at least v14)

## Scripts needed
- `.git/hooks/pre-commit`
```BASH
#!/bin/sh

cd "$(git rev-parse --show-toplevel)" || exit 1

cd server || exit 1
npm run format
npm run lint
if [ "$?" ]; then
  echo "Error in linting: run 'npm run lint' in server directory to know more"
  exit 1
fi

cd ../client || exit 1
npm run format
npm run lint
if [ "$?" ]; then
  echo "Error in linting: run 'npm run lint' in client directory to know more"
  exit 1
fi

git add "./*glob*"

exit 0
```