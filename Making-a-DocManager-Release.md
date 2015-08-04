## Creating a Release

In order to create a release, do the following:

1. If you haven't done so, initialize your Python environment:
   ```
$ ./make_devsetup.sh
```

1. Start a new release branch and replace `RELEASE` with the number you would like to create:
   ```
$ git flow release start RELEASE
```

1. Add all your bugfixes in the `ChangeLog` file. Try to add issue numbers and collect your entries in the sections Bugfixes, New features, and Miscellaneous. Some section may be left empty.

1. Raise your version number with `bumpversion patch` (to raise from a.b.c to a.b.c+1) or `bumpversion minor` (to raise from a.b.c to a.b+1.0). These files are currently affected:

  * `docmanager/__init__.py`
  * `man/xml/docmanager.xml`
  * `setup.py`

1. Run the test suite:
   ```
$ python setup.py test
```

1. Commit all your changes.

1. Finish release branch:
   ```
$ git flow release finish
```

1. Push your changes:
   ```
$ git push
$ git push --tags
$ git checkout master
$ git push
$ git checkout develop
```

1. Build the RPM package in OBS.


## Creating a RPM Package

Before you go further you need to have create a release first (see last section). In order to create a new RPM package in `Documentation:Tools`, do the following:

1. Download the package from GitHub (replace `RELEASE` with your current release number):
   ```
$ wget https://github.com/openSUSE/docmanager/archive/RELEASE.tar.gz
```

2. Rename it:
   ```
$ mv RELEASE.tar.gz docmanager-RELEASE.tar.gz
```

3. Repack it (OBS needs a tar.bz2 archive):
   ```
$ bznew docmanager-RELEASE.tar.gz
```

4. Create a new changelog entry by copying the text from the `ChangeLog` file:
   ```
$ osc vc
# Add the text corpus into the entry
```

5. Change the version number in the spec file.

6. Remove the old archive.

7. Add and remove everything:
   ```
$ osc addremove
```

8. Commit:
   ```
$ osc ci
```

