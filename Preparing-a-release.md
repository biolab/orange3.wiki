This is a collection on notes made during the release process of 3.3.2 and slightly updated when releasing 3.4.3. Most of the tasks should be automated. The rest can be used as guide for the following releases.

First, check open pull requests and decide, which of them should make it to the current release. For those that should make it, nag authors to complete/rebase/test them until they do.

After all changes have been done and accepted, pull the latest master.
````
git checkout master
git pull
````

To collect the lists of enhancements and fixes, first update your stable branch to match the state of the previous release:
````
git checkout stable
git pull
````

and then create the list with:
```
scripts/create_changelog.sh
```

Manually incorporate these lists into CHANGELOG.md.
Don't forget to update the links at the end of the file.

Set ISRELEASED flag in setup.py to True.

Now commit these changes:
````
git add CHANGELOG.md setup.py
git commit -m "Release 3.3.7"
````

Tag commit as new version:
```
git tag 3.3.7
```

Update setup.py, bump version (3.3.8) and set ISRELEASED to False. Commit the change

````
git add setup.py
git commit -m "Bump version to 3.3.8-dev"
````

Push changes to master.
```
git push upstream master --tags
```

After a successful push, update stable branch to the new-released version.
```
git checkout stable
git merge 3.3.7
```

Stable branch is also pushed manually to github.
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
twine upload dist/Orange3-3.3.7*
```

Create a pull request on [orange3-feedstock](https://github.com/conda-forge/orange3-feedstock) which bumps orange version and hash in recipes/meta.yml file. Merging this PR will trigger build of updated packages on conda-forge.

Create a similar pull request on https://github.com/ContinuumIO/anaconda-recipes. When merged, this will update the package in the main conda repository.

Finally, every once in a while, you might consider publishing the [release on GitHub](https://github.com/biolab/orange3/releases/).