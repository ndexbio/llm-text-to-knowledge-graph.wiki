[pypi]: https://pypi.python.org/pypi

To perform a test release (**twine upload dist/* -r testpypi**) or actual release (**twine upload dist/***) to [PyPI][pypi] you must have credentials set up. 

The easiest way to do this is to create a configuration file **~/.pypirc** and fill it with the following information replacing **\<XXX\>** values with correct information:

```Bash
[distutils]
index-servers=
    pypi
    testpypi

[pypi]
username = __token__
password = <API TOKEN FROM PYPI>

[testpypi]
repository:https://test.pypi.org/legacy/
username = __token__
password = <API TOKEN FROM TEST PYPI>


```