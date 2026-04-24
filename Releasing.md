<!-- markdown-toc start - Don't edit this section. Run M-x markdown-toc-refresh-toc -->
**Table of Contents**

- [Get latest sources:](#get-latest-sources)
- [Change version in version.py](#change-version-in-versionpy)
- [Update ChangeLog:](#update-changelog)
- [Update NEWS from ChangeLog. Then:](#update-news-from-changelog-then)
- [Make sure pyenv is running and check newer versions](#make-sure-pyenv-is-running-and-check-newer-versions)
- [Python 3.6 to 3.10](#python-36-to-310)
- [Python 3.3 to 3.5](#python-33-to-35)
- [Python 3.1 to 3.2](#python-31-to-32)
- [Python 2.4-2.7](#python-24-27)
- [Make packages, check, and tag](#make-packages-check-and-tag)
- [Release on Github](#release-on-github)
- [Get on PyPI](#get-on-pypi)
- [Push and Pull tags:](#push-and-pull-tags)
- [Move dist files to uploaded](#move-dist-files-to-uploaded)

<!-- markdown-toc end -->

# Get latest sources:

```shell
$ git pull
```

If we are tracking an API change, check `.github/workflows` to see if we can use PyPI packages instead of GitHub repositories.


# Change version in pyficache/version.py

Update `__version__` in `mathics_scanner/version.py`.

```shell
$ source pyficache/version.py # to set in POSIX shell
$ echo $__version__
```

# Make release branch:

```shell
$ git commit -m"Get ready for release $__version__" .
```


# Update Changes

```shell
$ make ChangeLog
$ head -n 2200 ChangeLog | codespell -
```

If ChangeLog has spelling typos, make the corrections and:

    $ mv -v ChangeLog ChangeLog-spell-corrected
    $ cp -vp ChangeLog.orig ChangeLog
    $ diff -u ChangeLog ChangeLog-spell-corrected > ChangeLog-spell-corrected.diff

If the diff looks like it captures the corrections::

    $ diff -u ChangeLog ChangeLog.spell-corrected > ChangeLog-spell-corrected.diff
    $ make ChangeLog
    $ diff -u ChangeLog ChangeLog-spell-corrected

If the diff looks like it captures the corrections:

    $ diff -u ChangeLog ChangeLog-spell-corrected > ChangeLog-spell-corrected.diff
	$ make ChangeLog

And see that everything patches fine.


#  Update NEWS from ChangeLog. Then:

    $ emacs NEWS.md
    $ make check
    $ git commit --amend .
    $ git push   # get CI testing going early
    $ make check

# Make sure pyenv is running and check newer versions

    $ admin-tools/check-newest-versions.sh

# Python 3.6 to 3.10

    $ ./admin-tools/merge-for-3.6.sh
    $ git commit && git commit .
    $ make check-full
    $ ./admin-tools/check-3.6-3.10-versions.sh
    $ git push origin HEAD

# Python 3.3 to 3.5

    $ ./admin-tools/merge-for-3.3.sh
    $ make check-full
    $ ./admin-tools/check-3.3-3.5-versions.sh
    $ git push origin HEAD

# Python 3.0 to 3.2

    $ ./admin-tools/merge-for-3.0.sh
    $ make check-full
    $ admin-tools/check-3.0-3.2-versions.sh
    $ git push origin HEAD

# Python 2.4-2.7

    $ ./admin-tools/merge-for-2.4.sh
    $ make check-full
    $ . ./admin-tools/check-2.4-2.7-versions.sh
    $ git push origin HEAD

# Make packages, check, and tag

    $ admin-tools/make-dist-2.4-2.7.sh
    $ pyenv local 3.11
    $ twine check dist/pyficache-$__version__*
    $ git tag release-python-2.4-$__version__
    $ ./admin-tools/make-dist-3.0-to-3.2.sh
    $ git tag release-python-3.0-$__version__
    $ ./admin-tools/make-dist-3.3-to-3.5.sh
    $ git tag release-python-3.3-$__version__
    $ ./admin-tools/make-dist-3.6-3.10.sh
    $ git tag release-python-3.6-$__version__
    $ ./admin-tools/make-dist-newest.sh
    $ twine check dist/pyficache-$__version__*

# Release on Github

Goto https://github.com/rocky/python-filecache/releases/new

Set version, copy in `NEWS.md` item, upload binaries.

Now check the *tagged* release. (Checking the untagged release was previously done).

Todo: turn this into a script in `admin-tools`

	$ [[ ! -d /tmp/gittest ]] && mkdir /tmp/gittest
	$ pushd /tmp/gittest
	$ pyenv local 3.8.8
	$ pip install -e git+https://github.com/rocky/python-filecache.git@$__version__#egg=pyficache
	$ pip uninstall pyficache
	$ popd

# Get on PyPI

	$ twine upload --verbose dist/pyficache-${__version__}*

Check on https://pypi.org/project/pyficache/

# Push and Pull tags:

    $ git push --tags
    $ git pull --tags

# Move dist files to uploaded

	$ mv -v dist/pyficache-${__version__}* dist/uploaded
