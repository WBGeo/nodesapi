# py_api_wbgeo

The API to register new WBGeo data and compute nodes.

## Installation

### From a GitHub release

Every version is published as a wheel on the [releases page](https://github.com/WBGeo/nodesapi/releases).
Releases start with 0.8.14. No access token is needed. Replace `0.8.14` (it occurs twice) with the version you want:

```shell
pip install https://github.com/WBGeo/nodesapi/releases/download/0.8.14/py_api_wbgeo-0.8.14-py3-none-any.whl
```

In a `requirements.txt` or `pyproject.toml`:

```
py_api_wbgeo @ https://github.com/WBGeo/nodesapi/releases/download/0.8.14/py_api_wbgeo-0.8.14-py3-none-any.whl
```

### From source

```shell
pip install "git+https://github.com/WBGeo/nodesapi.git@main#subdirectory=py_api"
```

### From the RWTH GitLab registry

```shell
pip install --extra-index-url https://glpat:<your pat>@git.rwth-aachen.de/api/v4/projects/102532/packages/pypi/simple py-api-wbgeo
```

## Releasing

Push a version tag (e.g. `0.8.15`) to GitHub. The
[release workflow](https://github.com/WBGeo/nodesapi/blob/main/.github/workflows/release-python-package.yml)
builds the package and attaches it to a new GitHub release. The version is taken from the tag.
