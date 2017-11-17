This is a collection of notes made during the release process of 3.3.2 and slightly updated when releasing 3.7.1. Most of the tasks should be automated. The rest can be used as a guide for the following releases.

First, check open pull requests and decide, which of them should make it to the current release. For those that should make it, nag authors to complete/rebase/test them until they do.

After all changes have been done and accepted, pull the latest stable and master.
````
git checkout stable
git pull
git checkout master
git pull
````

If you are doing a **patch** release, you first have to check out the latest released version. If you are doing a **minor** released, skip this step.
```
git checkout 3.7.0
```

Create a release branch
```
git checkout -b release-3.7.1
```

For **patch** releases, all required changes that should make it into a release should be manually cherry-picked. For **minor** releases this step should be skipped.
```
git cherry-pick -m 1 <hash>
```

Set ISRELEASED flag in setup.py to True.
If you are doing a patch release (updating the third number), update the version as well.

Collect the lists of enhancements and fixes
```
scripts/create_changelog.sh
```

Manually incorporate these lists into CHANGELOG.md.
Don't forget to update the links at the end of the file.

Now commit these changes:
````
git add CHANGELOG.md setup.py
git commit -m "Release 3.4.4"
````

Tag commit as new version:
```
git tag 3.4.4
```

If you are doing a **patch release**, merge the changes onto master, discarding the changes to the setup.py in the process.
```
git checkout master
git merge --no-ff --no-commit release-3.4.4
git checkout HEAD -- setup.py
git commit
```

If you are doing a **minor release**, update setup.py, bump version (3.6.0) and set ISRELEASED to False. Commit the change and merge all changes into master. 
````
git add setup.py
git commit -m "Bump version to 3.6.0-dev"
cit checkout master
git merge release-3.4.4
````

Push changes to master.
```
git push upstream master --tags
```

After a successful push, update stable branch to the newly-released version.
```
git checkout stable
git merge 3.4.4
```

Branch `stable` is also pushed manually to github.
```
git push upstream stable
```

So far so good.

Trigger the build of OSX and windows wheels by updating the version in the master branch of the https://github.com/ales-erjavec/orange3-wheels repository. In about 10 minutes, the built files will appear on https://anaconda.org/ales-erjavec/orange3/files

Download the OSX and windows wheels (9 files) to dist dir inside your repository. Add a source distribution by running

```
python setup.py sdist
```

And upload the file to pypi using [twine](https://pypi.python.org/pypi/twine)

```
twine upload dist/Orange3-3.4.4*
```

Create a pull request on [orange3-feedstock](https://github.com/conda-forge/orange3-feedstock) which bumps orange version and hash in recipes/meta.yml file. Merging this PR will trigger build of updated packages on conda-forge.

Create a similar pull request on https://github.com/ContinuumIO/anaconda-recipes. When merged, this will update the package in the main conda repository.

Finally, every once in a while, you might consider publishing the [release on GitHub](https://github.com/biolab/orange3/releases/).