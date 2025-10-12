<!-- markdown-toc start - Don't edit this section. Run M-x markdown-toc-refresh-toc -->
**Table of Contents**

- [Get latest sources:](#get-latest-sources)
- [Check that new Pythons haven't been released](#check-that-new-pythons-havent-been-released)
- [Change version in xdis/version.py.](#change-version-in-xdisversionpy)
- [Update ChangeLog](#update-changelog)
- [Update NEWS.md from ChangeLog](#update-newsmd-from-changelog-then)
- [Make sure pyenv is running and check newer versions](#make-sure-pyenv-is-running-and-check-newer-versions)
- [Python 3.6 to 3.10](#python-36-to-310)
- [Python 3.3 to 3.5](#python-33-to-35)
- [Python 3.0 to 3.2](#python-30-to-32)
- [Python 2.4 to 2.7](#python-24-to-27)
- [Make packages and tag](#make-packages-and-tag)
- [Check package on GitHub](#check-package-on-github)
- [Release on Github](#release-on-github)
- [Get on PyPI](#get-on-pypi)
- [Push/pull tags:](#pushpull-tags)
- [Move dist files to uploaded](#move-dist-files-to-uploaded)
- [Bump version to dev](#bump-version-to-dev)

<!-- markdown-toc end -->

# Get latest sources:

    $ git pull

# Check that new Pythons haven't been released

    $ cd ~/.pyenv/plugins/python-build/../.. && git pull && cd -

# Change version in xdis/version.py.

    $ emacs xdis/version.py
    $ source xdis/version.py
    $ echo $__version__
    $ git commit -m"Get ready for release $__version__" .


# Update ChangeLog

    $ make ChangeLog
    $ head -n 6000 ChangeLog | codespell -
    $ cp ChangeLog ChangeLog-spell-corrected

#  Update NEWS.md from ChangeLog

    $ emacs NEWS.md
    $ make check
    $ git commit --amend .
    $ git push   # get CI testing going early
    $ make check-full

# Make sure pyenv is running and check newer versions

    $ admin-tools/check-newest-versions.sh

# Python 3.6 to 3.10

    $ ./admin-tools/merge-for-3.6.sh
    $ git commit && git commit .
    $ make check-full
    $ ./admin-tools/check-3.6-3.10-versions.sh

# Python 3.3 to 3.5

    $ ./admin-tools/merge-for-3.3.sh
    $ make check-full
    $ ./admin-tools/check-3.3-3.5-versions.sh

# Python 3.0 to 3.2

    $ ./admin-tools/merge-for-3.0.sh
    $ make check-full
    $ admin-tools/check-3.0-3.2-versions.sh

# Python 2.4 to 2.7

    $ ./admin-tools/merge-for-2.4.sh
    $ make check-full
    $ . ./admin-tools/check-2.4-2.7-versions.sh
    $ git push

# Make packages and tag

    $ admin-tools/make-dist-2.4-2.7.sh
    $ pyenv local 3.5 # We want the earliest Python that has "twine check".
    $ twine check dist/xdis_24-${__version__}.tar.gz
    $ ./admin-tools/install-all-2.4-2.7.sh
    $ ./admin-tools/make-dist-3.0-3.2.sh
    $ pyenv local 3.5 # We want the earliest Python that has "twine check".
    $ twine check dist/xdis_30-${__version__}.tar.gz
    $ ./admin-tools/make-dist-3.3-3.5.sh
    $ git tag release-python-3.3-$__version__
    $ ./admin-tools/make-dist-3.6-3.10.sh
    $ git tag release-python-3.6-$__version__
    $ ./admin-tools/make-dist-newest.sh
    $ twine check dist/xdis-$__version__*.whl

# Check using twine

	$ twine check dist/xdis-*.{whl,egg}


# Check package on GitHub

    $ [[ ! -d /tmp/gittest ]] && mkdir /tmp/gittest; pushd /tmp/gittest
    $ pyenv local 3.11.7 # not the latest 3.11
    $ pip install -e git+https://github.com/rocky/python-xdis#egg=xdis
    $ pydisasm --version
    $ pydisasm src/xdis/__pycache__/__pkginfo__.cpython-38.pyc
    $ pip uninstall xdis
    $ popd

# Release on GitHub

Goto https://github.com/rocky/python-xdis/releases/new

Now check the *tagged* release. (Checking the untagged release was previously done).

Todo: turn this into a script in `admin-tools`

    $ pushd /tmp/gittest
    $ pip install -e git+https://github.com/rocky/python-xdis@$__version__#egg=xdis
    $ pydisasm --version
    $ pydisasm src/xdis/__pycache__/__pkginfo__.cpython-311.pyc
    $ pip uninstall xdis
    $ popd


# Get on PyPI

    $ twine upload dist/xdis-${__version__}*.{whl,gz}

Check on https://pypi.org/project/xdis/

# Push/pull tags:

    $ git push --tags
    $ git pull --tags

# Move dist files to uploaded

    $ mv -v dist/xdis-${__version__}* dist/uploaded

# Bump version to dev

In `xdis/version.py`, bump number and add `.dev0`.
