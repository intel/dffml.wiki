> Placeholder for info on DFFML release process until it can be automated and made more clean.

```console
python3.7 setup.py test && rm -rf dist && git clean -fdx && python3.7 setup.py sdist && twine upload dist/*
```