
# Cheatsheet

If all preparation described below is done, run these commands:

```bash
git checkout release master
milla release
git push -u origin release
```

`milll release` does all the leg work and it'll prompt you for:

1. The next version number (usually current version number + 0.01)
2. Confirmation to really upload to CPAN or not.

After which, create a PR in this repo to merge "release" to "master", then ask someone to merge.

# Preparation

1. `cpm install -g Dist::Milla`
2. `milla setup`
3. Make sure the remote "origin" is `git@github.com:line/line-bot-sdk-perl.git`. This is needed by `milla`
4. Permission to create PR in the repo https://github.com/line/line-bot-sdk-perl/
5. PAUSE account and co-maintainer permission of the distribution LINE-Bot-API





