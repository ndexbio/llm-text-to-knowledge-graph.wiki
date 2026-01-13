[testpypi]: https://testpypi.python.org/pypi
[pypi]: https://pypi.python.org/pypi
[rstninja]: http://rst.ninjs.org/

This page describes creation of a new release for textToKnowledgeGraph

**NOTE: THESE INSTRUCTIONS ARE FOR DOING A RELEASE ONLY AND NOT FOR REGULAR COMMITS**

### NOTE: Releases should be done from **main** branch. 

# Testing

Before deploy verify code is working by invoking:

```Bash
make coverage
```
The above command runs the unit tests and calculates code coverage of the unit tests.  

```Bash
 pytest
````
All tests should pass

# Linting

TODO

# Integration testing

TODO

# Committing code

Before doing a release, the code must be assigned a new [version](Versioning-scheme), committed to github, and tagged in the github repo.  

First run **git tag** to find the latest version.  Pick the next highest version number.  The tags in github start with **v** because versions cannot start with numeric value.  

**git tag example:**

```Bash
$ git tag
v0.2.0
v0.3.0
v0.4.0
```

**NOTE:** Versions should adhere to this [scheme](Versioning-scheme)

Be sure to update the `version` in **pyproject.toml**.  Omit the **v** when setting the version in the file.

Commit the above changes and push to **main**:

```Bash
git commit -m 'message...' pyproject.toml
git push origin main
```

# Tagging code

Now tag source with version:

```Bash
git tag -a v0.4.0 -m 'Information describing release'
```

Don't worry if you screw up you can add commit more changes, push those changes and then perform **git tag** adding -f flag for change the tag (Warning: don't do this if you have pushed the tag which is the next step)

Push the tag to github:

```Bash
git push origin v0.4.0
```

# Verify unit tests pass on travis

TODO

The tag should be visible from github now.  If not something is wrong.

# Create distributable binaries

From textToKnowledgeGraph source tree generate the wheel and tar.gz files

```Bash
python -m build
```

Under **dist/** will be files such as these:

```Bash
$ tree
dist
|-- texttoknowledgegraph-0.1.0-py2.py3-none-any.whl
`-- texttoknowledgegraph-0.1.0.tar.gz
```

# Documenting release on github

**Be sure to add release notes to HISTORY.rst file in source tree and be sure the text is in restructured text format otherwise it will fail to install on [PyPI][pypi]. To check text [paste it into this site][rstninja]**

1. From https://github.com/ndexbio/llm-text-to-knowledge-graph click on **releases** link.
1. Click on the **Draft a new release** button. 
1. In the **Tag version** field select the version set above.
1. Enter a release title and describe changes in release copying notes put into **HISTORY.rst**.
1. Attach distributable binaries created above to release via the **Attach binaries** link on the page.
1. Click publish release.

# Deploy to test pypi

First deploy to [pypi test][testpypi] server by running this:

```Bash
make testrelease
```

**NOTE:** The above requires one to have accounts on [Test PyPI][testpypi] server. [Click here for more information](Expected-configuration-for-.pypirc-file)

Once the above is done verify deploy was successful by browsing to https://testpypi.python.org/pypi/texttoknowledgegraph and verifying new release was deployed.

Also test the package by installing it locally by running this:

```Bash
sudo  pip install -i https://testpypi.python.org/pypi texttoknowledgegraph
```

**NOTE:** If there is a problem a new version will need to be tagged in source tree cause pypi does not allow updating of deployed versions.

# Deploy to pypi

If the above works perform the formal release by running:

```Bash
make release
```
**NOTE:** The above requires one to have accounts on [PyPI][pypi] server. [Click here for more information](Expected-configuration-for-.pypirc-file)


```Bash
sudo pip install texttoknowledgegraph
```

