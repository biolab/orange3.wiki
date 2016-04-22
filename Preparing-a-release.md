This is a collection on notes made during the release process of 3.3.2. Most of the tasks should be automated. The rest can be used as guide for the following releases.

The first step was to check open pull requests and decide, which of them should make it to the current release. 

The first think I did was check what changes have accumulated from 3.3.1.
```
git log stable..master --first-parent
```
Then I collected the lists of enhancements and fixes
```
git log stable..master --first-parent | grep "\[ENH]"
git log stable..master --first-parent | grep "\[FIX]"
```

While manually incorporating these lists into CHANGELOG.md, I changed pull request titles into imperative format (instead of Printing Table that contains a TimeVariable I used Fix printing of Tables with TimeVariables). I also added pull request/issue numbers to each line.

Changes to change log go to a separate commit. Along with them, I have also changed ISRELEASED flag in setup.py to True.
This commit is then tagged with version 3.3.2.
```
git tag 3.3.2
```
Next is a version bump commit that changes version to 3.3.3 and sets ISRELEASED to False.

Both commits are manually pushed to master.
```
git push upstream master
git push upstream --tags
```

All that remains is to move the stable branch to the just released version by executing
```
git checkout stable
git merge 3.3.2
```

Stable branch is also pushed manually to github.
```
git push upstream stable
```