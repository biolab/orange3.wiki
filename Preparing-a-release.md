This is a collection on notes made during the release process of 3.3.2. Most of the tasks should be automated. The rest can be used as guide for the following releases.

First, check open pull requests and decide, which of them should make it to the current release. For those that should make it, nag authors to complete/rebase/test them until they do.

After all changes have been done and accepted, pull the latest master.
````
git checkout master
git pull
````

Check what changes have accumulated from the previous release (3.3.1)
```
git log stable..master --first-parent
```
Collect the lists of enhancements and fixes (and docs and anything else?)
```
git log stable..master --first-parent | grep "\[ENH]"
git log stable..master --first-parent | grep "\[FIX]"
```

Manually incorporate these lists into CHANGELOG.md.
*(I changed pull request titles into imperative format (instead of Printing Table that contains a TimeVariable I used Fix printing of Tables with TimeVariables). I also added pull request/issue numbers to each line.)*

Set ISRELEASED flag in setup.py to True.

Now commit these changes:
````
git add CHANGELOG.md setup.py
git commit -m "Release 3.3.2"
````

Tag commit as new version:
```
git tag 3.3.2
```

Update setup.py, bump version (3.3.3) and set ISRELEASED to False. Commit the change

````
git add setup.py
git commit -m "Bump version to 3.3.3-dev"
````

Push changes to master.
```
git push upstream master
git push upstream --tags
```

After a sucessful push, update stable branch to the new-released version.
```
git checkout stable
git merge 3.3.2
```

Stable branch is also pushed manually to github.
```
git push upstream stable
```