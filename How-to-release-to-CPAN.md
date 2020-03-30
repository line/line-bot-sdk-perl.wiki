
# Cheatsheet

If all preparation described below is done, run these commands:

```bash
git checkout release master
milla release
git push -u origin release
git push --tags
```

Than, create a new "release" item on Github with the newly-pushed tag here: https://github.com/line/line-bot-sdk-perl/releases. The content of this new release item should be the change log.

`milll release` does all the leg work and it'll prompt you for:

1. The next version number (usually current version number + 0.01)
2. Confirmation to really upload to CPAN or not.

After which, create a PR in this repo to merge "release" to "master", then ask someone to merge.

# Preparation

1. Permission to create PR in the repo https://github.com/line/line-bot-sdk-perl/
2. PAUSE account and co-maintainer permission of the distribution LINE-Bot-API
3. Permission to create PR in the repo https://github.com/line/line-bot-sdk-perl/
4. `cpm install -g Dist::Milla`
5. `milla setup`
6. Make sure the remote "origin" is `git@github.com:line/line-bot-sdk-perl.git`. This is needed by `milla`

# Checklist

These steps produces a tarball named like 

- https://metacpan.org/pod/LINE::Bot::API
- https://metacpan.org/pod/LINE::Bot::API



