# SweetMail, WindmillTown's version

A small set of patches on top of [MrXiaoM/SweetMail](https://github.com/MrXiaoM/SweetMail), a plugin for mails with items. It is for Paper behind Velocity. We follow the original and change as little as possible.

## Branches

- `windmill`: the newest commit of the original, then our patches. `git log upstream/v1..windmill` is the list of what we changed, and each message says why.
- `v1`: the original, never committed to. GitHub's "Sync fork" brings it up to date.
- Tags such as `1.1.12-windmill.1`: the source of every jar that was put on a server. A rebase rewrites the branch, so without the tag that source would be lost.

`origin` is [windmill-town/SweetMail](https://github.com/windmill-town/SweetMail), where `windmill` is the default branch, and `upstream` is the original, to which pushing is switched off.

## Patches

- **One matter for each commit**, so that it can be dropped once the original has it, or be sent to its author.
- **Changes to a patch go into its commit:** `git commit --fixup=<commit>`, then `git rebase --autosquash upstream/v1`. No commits that repair an earlier patch of ours.
- **As few lines as possible in existing files.** No reformatting, renaming or tidying up of the original. Larger additions go into new files.
- Write like the original: comments in Chinese, short commit subjects in English and in lower case.
- Nothing that serves only once, such as a conversion of data, belongs in here.

## Taking a new version of the original

```
git fetch upstream --tags
git branch -f v1 upstream/v1
git rebase upstream/v1
git push origin v1
git push --force-with-lease origin windmill
```

Leave out a patch that the original has solved itself: `git rebase --skip`. `rerere` is on, so git remembers how a conflict was solved. Compare before and after with `git range-diff <old tag>...windmill`, then build, test, push and tag. Never move a tag that is on GitHub.

## Build and test

With `JAVA_HOME` on a JDK 25:

```
./gradlew clean build release -Pversion=1.1.12-windmill.1
```

- The jar is in `out/`. The version is that of the original and a number of ours. It is only given here, never in `gradle.properties`, where every release of the original would conflict. Without `release` the version ends in `-unstable` and the plugin complains at every start.
- On the maintainer's computer, `bash E:/minecraft/tools/sweetmail-test/test.sh` plays the newest jar in `out/` on a real server: inbox, claiming, drafts, timed mails and renamed players in UUID mode. Every line has to say PASS.
- Icons of mails such as `mythic-silver_key` come from our plugin for items, which registers them through `SweetMail#registerItemProvider`. Its `gradlew integrationTest -Pcases=sweetmail` checks both together, with the jar in `E:/minecraft/tools/sweetmail`.

## Licence

AGPL-3.0: players of a server that runs a changed version have to be able to get its source.
