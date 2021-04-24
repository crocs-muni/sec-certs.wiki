# Concept
The files contained in the `/.github/workflows` folder will set workflows and will be shown in the **_Actions_** menu of the repository, depending on their content, they will be triggered on various events.

Currently, this repository defines three actions:
1. Run of `test` folder on any push to any branch in the repository.
2. Build and publish Docker image on [DockerHub](https://hub.docker.com/) on push or PR to `master` branch.
3. Build and publish Python package to [PyPi](https://pypi.org/) on push or PR to `master` branch. 

# Security info
These files are using one's account credentials, therefore a solution is needed to hide the credentials. For this purpose, we use the _**secrets**_ functionality that allows us to have encrypted variables callable through a specific syntax (e.g. ${{secrets.MY_CREDENTIALS}} ).

# Docker image building and publishing

### How does it work?

A PR on `master` triggers this Action. According to the Dockerfile added to the repository, a Docker image will be built, and then published to the DockerHub repository of the account linked to the repository secrets. The image can then be found on DockerHub and downloaded with docker with `sudo docker pull NAME_OF_REPO/sec-certs:latest`.

### Versioning

There is no need to be aware of versioning, since the date is the version number (and the tag `latest` is even more useful).

# PyPI Package building

### How does it work?
This Action lies on the same concept as the previous one, in your python environment, a simple call to `pip install sec-certs` should install anything you'll need.

### Versioning
PyPI is quite demanding regarding packages names (e.g. sec-certsv0.0.0 is one name), so we need to modify the version number when we want to release a new version, as modifying the setup.py manually wouldn't be convenient, we use [**_setuptools-git-versioning_**](https://github.com/dolfinus/setuptools-git-versioning). This allows us to specify a version number in a git tag, and the Action will automatically search for a tag containing a version number (e.gg `0.0.1` or `v0.0.1`)