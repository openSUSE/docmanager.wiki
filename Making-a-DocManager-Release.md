In order to create a release, do the following:

1. Start a new release branch and replace `RELEASE` with the number you would like to create:
   ```
$ git flow release start RELEASE
```

2. Add all your bugfixes in the `ChangeLog` file. Try to add issue numbers and collect your entries in the sections Bugfixes, New features, and Miscellaneous. Some section may be left empty.

3. Raise your version number in
  * `docmanager/__init__.py`
  * `man/xml/docmanager.xml`
  * `setup.py`

4. Run the test suite:
   ```
$ ./make_devsetup.sh
$ python setup.py test
```

5. Build the RPM package in OBS.
