## Requirements
- [NodeJS](https://nodejs.org/en/) (at least v14)

## Scripts needed
- `.git/hooks/pre-commit`
```BASH
#!/bin/sh

cd "$(git rev-parse --show-toplevel)"

cd server
npm run format
if [ ! "$(npm run lint)" ]; then
  echo "Error in linting: run 'npm run lint' in server directory to know more"
  exit 1
fi

cd ../client
npm run format
if [ ! "$(npm run lint)" ]; then
  echo "Error in linting: run 'npm run lint' in client directory to know more"
  exit 1
fi

git add *

exit 0
```