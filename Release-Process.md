1. Verify no high priority issues are outstanding.
1. Run the full test suite for all versions: ``tox`` (Everything MUST pass.)
1. Ensure these files all have the correct version number
  * ``CHANGELOG``
  * ``setup.py``
  * ``docs/conf.py``
1. Tag the release: ``git tag -a x.y.z; git push --tags``
1. Roll out to PyPI: ``python setup.py sdist upload``
1. Iterate the version number in all files where it is specified. (see list above)
1. Flag the new version for building on Read the Docs.
1. Wait for the documentation build to finish.
1. Flag the new release as the default documentation version.
1. Announce the release on Twitter, etc.
