## Merging from upstream

Run:
```
git fetch upstream
git merge upstream/main
```

Fix merge conflicts.

At a minimum, run:
```
nvm use
yarn setup
yarn test
yarn lint
```
