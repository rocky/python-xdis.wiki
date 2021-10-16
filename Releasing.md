<!-- markdown-toc start - Don't edit this section. Run M-x markdown-toc-refresh-toc -->
**Table of Contents**

- [Get latest sources:](#get-latest-sources)
- [Change version in xdis/version.py.](#change-version-in-xdisversionpy)
- [Update ChangeLog:](#update-changelog)
- [Update NEWS.md from ChangeLog. Then:](#update-newsmd-from-changelog-then)
- [Make sure pyenv is running and check newer versions](#make-sure-pyenv-is-running-and-check-newer-versions)
- [Switch to python-2.4, sync that up and build that first since it creates a tarball which we don't want.](#switch-to-python-24-sync-that-up-and-build-that-first-since-it-creates-a-tarball-which-we-dont-want)
- [Update NEWS.md from master branch](#update-newsmd-from-master-branch)
- [Check against older versions](#check-against-older-versions)
- [Make packages and tag](#make-packages-and-tag)
- [Check package on github](#check-package-on-github)
- [Release on Github](#release-on-github)
- [Get on PyPI](#get-on-pypi)
- [Push/pull tags:](#pushpull-tags)
- [Move dist files to uploaded](#move-dist-files-to-uploaded)
- [Bump version to dev](#bump-version-to-dev)

<!-- markdown-toc end -->

# Get latest sources:

    $ git pull

# Change version in xdis/version.py.

    $ emacs xdis/version.py
    $ source xdis/version.py
    $ echo $__version__
    $ git commit -m"Get ready for release $__version__" .


# Update ChangeLog:

    $ make ChangeLog

#  Update NEWS.md from ChangeLog. Then:

    $ emacs NEWS.md
    $ make check
    $ git commit --amend .
    $ git push   # get CI testing going early
    $ make check-full

# Make sure pyenv is running and check newer versions

    $ admin-tools/check-newest-versions.sh

# Python 3.3-3.5

    $ . ./admin-tools/setup-python-3.3.sh
    $ git merge master
    $ make check-full
    $ ./admin-tools/check-3.3-3.5-versions.sh
    
# Python 3.1-3.2
    $ . ./admin-tools/setup-python-3.1.sh
    $ git merge python-3.3-to-3.5
    $ admin-tools/check-3.1-3.2-versions.sh

# Python 2.4-2.7
    $ . ./admin-tools/setup-python-2.4.sh
    $ git merge python-3.1-to-3.2
    $ make check-full
    $ . ./admin-tools/check-2.4-2.7-versions.sh 

# Switch to python-2.4, sync that up and build that first since it creates a tarball which we don't want.

    $ source admin-tools/setup-python-2.4.sh
    $ git merge master

# Update NEWS.md from master branch

    $ git commit -m"Get ready for release $__version__" .
    $ git push origin HEAD

# Check against older versions

    $ admin-tools/check-2.4-2.7-versions.sh

# Make packages and tag

    $ admin-tools/make-dist-2-4-2.7.sh
    $ pyenv local 3.9.7
    $ twine check dist/xdis-$__version__*
    $ git tag release-python-2.4-$__version__
    $ . ./admin-tools/make-dist-3.1-3.2.sh
    $ . ./admin-tools/make-dist-3.3-3.5.sh
    $ . ./admin-tools/make-dist-newer.sh
    $ twine check dist/xdis-$__version__*

# Check package on github

    $ [[ ! -d /tmp/gittest ]] && mkdir /tmp/gittest; pushd /tmp/gittest
    $ pyenv local 3.8.6
    $ pip install -e git://github.com/rocky/python-xdis.git#egg=xdis
    $ pydisasm --version
    $ pydisasm src/xdis/__pycache__/__pkginfo__.cpython-38.pyc
    $ pip uninstall xdis
    $ popd

# Release on Github

Goto https://github.com/rocky/python-xdis/releases/new

Now check the *tagged* release. (Checking the untagged release was previously done).

Todo: turn this into a script in `admin-tools`

    $ pushd /tmp/gittest
    $ pip install -e git://github.com/rocky/python-xdis.git@$__version__#egg=xdis
    $ pydisasm --version
    $ pydisasm src/xdis/__pycache__/__pkginfo__.cpython-38.pyc
    $ pip uninstall xdis
    $ popd


# Get on PyPI

    $ twine upload dist/xdis-${__version__}*

Check on https://pypi.org/project/xdis/

# Push/pull tags:

    $ git push --tags
    $ git pull --tags

# Move dist files to uploaded

    $ mv -v dist/xdis-${__version__}* dist/uploaded

# Bump version to dev

In `xdis/version.py bump number and add `.dev0`.
