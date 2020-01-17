Currently releases are automated, as soon as you bump the version of a package it will get released on PyPi once merged into master.

### Old Process

```console
python3.7 setup.py test && rm -rf dist && git clean -fdx && python3.7 setup.py sdist && twine upload dist/*
```