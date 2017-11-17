1. Change a version in a `setup.py`

2. Run `python setup.py sdist` from a package directory.

3. Test release with installing `dist/<filename>.tar.gz`:

        pip install <path to the addon>/dist/<filenam>.tar.gz

3. Make a PyPI and PyPI Test account if you do not have them yet and ask administrator for permission to upload on PyPI.

5. Make sure that you have your usernames and passwords for PyPI stored in `~/.pypirc` file which should look like this:

       [distutils]
       index-servers=
           pypi
           testpypi

       [testpypi]
       repository: https://test.pypi.org/legacy/
       username: <your username>
       password: <your password>

       [pypi]
       username: <your username>
       password: <your password>
   
4. Install Twine: `pip install twine` if you do not have it installed yet.

5. Make a test release:

    - `twine upload --repository testpypi dist/<latest tar.gz>`

    - Install add-on and test it: `pip install --index-url https://test.pypi.org/simple/ <addon-name>`

6. Make a release:
   `twine upload dist/<latest tar.gz>`

7. Make new tag on the Github:

       git add setup.py
       git commit -m "..."
       git push upstream master
       git tag <release number>
       git push upstream --tags
   

