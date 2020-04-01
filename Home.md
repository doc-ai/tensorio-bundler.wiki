Welcome to the tensorio-bundler wiki!

## Releasing a new version of the package

For addiitonal instructions see https://packaging.python.org/tutorials/packaging-projects/

From the repository's root directory:

```
$ python3 setup.py sdist bdist_wheel
# python3 -m twine upload dist/*
```