# Agent guide

This repo uses GitHub Flow: branch from `master`, and open PRs into `master`.

To open a PR, push your branch, then run:

```
scripts/open-pr.sh <branch> master "<title>" [body]
```

Every commit on the head branch must be signed and GitHub-verified, or the script exits.

Don't use Cursor's create-PR action.

`MOSTER_DEV_APP_ID` and `MOSTER_DEV_PRIVATE_KEY_B64` must be set.

`README.md` is the owner's public GitHub profile, so everything in it must be public-safe: no email addresses, and no client or confidential details.
