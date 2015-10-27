First, create a release, as described in [Making a DocManager Release](https://github.com/openSUSE/docmanager/wiki/Making-a-DocManager-Release)). Then, to create a new RPM package in `Documentation:Tools`:

1. Download the package from GitHub (replace `RELEASE` with your current release number):
   ```
$ wget https://github.com/openSUSE/docmanager/archive/RELEASE.tar.gz
```

2. Rename it:
   ```
$ mv RELEASE.tar.gz docmanager-RELEASE.tar.gz
```

3. Repack it (OBS needs a `tar.bz2` archive):
   ```
$ bznew docmanager-RELEASE.tar.gz
```

4. Create a new changelog entry by copying the text from the `ChangeLog` file:
   ```
$ osc vc
# Add the changelog text into the entry
```

5. Change the version number in the `.spec` file.

6. Remove the old archive.

7. Add and remove everything:
   ```
$ osc addremove
```

8. Commit:
   ```
$ osc ci
```
