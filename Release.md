# Release HOWTO

The following document should be followed for anyone wishing to release COAL.

## Update setup.py and Docs conf.py

Ensure that [_version variable within `setup.py`](https://github.com/capstone-coal/pycoal/blob/master/setup.py#L42), [version and release variables within `conf.py`](https://github.com/capstone-coal/pycoal/blob/master/docs/source/conf.py#L71-L74) and [version constant in `pycoal/__init__.py`](https://github.com/capstone-coal/pycoal/blob/master/pycoal/__init__.py#L1) indicate the version you intend to release. Note, this needs to contain semantic versioning e.g. 0.2.0

## Create a Tag for the Release
Create a tag with the following command

```git tag -a <VERSION> -m "COAL <VERSION>"```

Push the tag to remote Github server

```git push --tags```

## Publish to PyPi
Upload your package to PyPI Test

First lets set up a test

### Test Pypi

```python setup.py register -r pypitest```

This will attempt to register your package against PyPI's test server, just to make sure you've set up everything correctly. If all is good then run.

### Test Upload

```python setup.py sdist upload -r pypitest```

You should get no errors, and should also now be able to see your library in the test PyPI repository.

### Upload to PyPI Live

Once you've successfully uploaded to PyPI Test, perform the same steps but point to the live PyPI server instead. To register, run:

### Publish to Pypi

```python setup.py egg_info -Rb '' sdist register upload```

You should now see the package present within Pypi.

## Upload package to conda-forge

To update the package on conda-forge, fork our [feedstock repo](https://github.com/conda-forge/pycoal-feedstock) and bump the version number in `recipe/meta.yaml` (it should be in the 2nd line of the file) as well as the sha256 of the tar.gz which was uploaded to Pypi. This can be done simply
```
shasum -a 256 pycoal-${version}.tar.gz
```
If you have not already done so, you should also add your github username to the `recipe-maintainers` section. Commit your changes and submit a pull request, then merge if the CI tests are all green. conda-forge's CI services will then automatically rebuild the package from the newly updated recipe and upload the fully built package to their channel.

# Conclusion

If all went well, you've successfully released COAL. Please announce the release to the following channels
```
TO: Coal-capstone coal-capstone@googlegroups.com, AVIRIS_Exp_Coord@jpl.nasa.gov, rog@jpl.nasa.gov, sarah.r.lundeen@jpl.nasa.gov
```
Additionally, release the announcement at the following URL
```
https://aviris.jpl.nasa.gov/ask/index.php
```
Email template below...
```
TOPIC: [ANNOUNCEMENT] COAL ${version} Released

Hi Folks,

We are happy to announce release and immediate availability of COAL [0] ${version}.

What is COAL?
A Python toolkit for characterizing Coal and Open-pit surface mining impacts on American Lands http://capstone-coal.github.io/. 

How can I install COAL?
The Python COAL package `pycoal` is available through the Pip package manager, more information can be found at [1].

Community and Development
Please report any issues to the COAL issue tracker at [2].

License
COAL is licensed permissively under the Apache License v2.0, more information can be found at [3].

Best
Lewis

[0] https://github.com/capstone-coal/pycoal/
[1] https://github.com/capstone-coal/pycoal/#installation
[2] https://github.com/capstone-coal/pycoal/#community-and-development
[3] https://github.com/capstone-coal/pycoal/#license
```
