## Creating a Release

In order to create a release, do the following:

1. If you haven't done so, initialize your Python environment:

       $ ./make_devsetup.sh

1. Start a new release branch and replace `RELEASE` with the number you would like to create:

       $ git flow release start RELEASE

1. Add all your bugfixes in the `ChangeLog` file. Try to add issue numbers and collect your entries in the sections Bugfixes, New features, and Miscellaneous. Some section may be left empty.

1. Raise your version number with `bumpversion patch` (to raise from a.b.c to a.b.c+1) or `bumpversion minor` (to raise from a.b.c to a.b+1.0). These files are currently affected:

   * `docmanager/__init__.py`
   * `man/xml/docmanager.xml`
   * `setup.py`

1. Run the test suite:

       $ python setup.py test

1. Commit all your changes.

1. Finish release branch:

       $ git flow release finish

1. Push your changes:

       $ git push
       $ git push --tags
       $ git checkout master
       $ git push
       $ git checkout develop

1. Build the RPM package in OBS.


