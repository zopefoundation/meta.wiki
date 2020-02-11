The following steps are necessary to remove Python 2 support from a package:

* [ ] setup.py
  - [ ] Update version number to next major version
  - [ ] Remove Python 2 from the list of classifiers
  - [ ] Update `python_requires` to `python_requires='>=3.4, <4',`
  - [ ] Remove other things pointing to Python 2 or PyPy[2].
* [ ] tox.ini
  - [ ] Remove `py27` and `pypy` from `envlist
  - [ ] Remove Python 2 specific environments
* [ ] CHANGES.rst
  - [ ] Update the version number of the unreleased version
  - [ ] Add an entry: `Drop support for Python 2.` 