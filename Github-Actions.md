# Setting up GitHub actions for testing

The following setup allows testing of GitHub actions locally. This follows mostly the setup provided in the HSF [workshop on continuous integration](https://hsf-training.github.io/hsf-training-cicd-github/index.html).

## Setup

### ACT

Need nektos/act tool to run GitHub Actions locally: follow the installation instructions on [https://github.com/nektos/act](https://github.com/nektos/act).

```
act --version
```

### Docker

nekton/act requires Docker to run GitHub actions locally: follow the installation instructions on the [docker page](https://docs.docker.com/engine/install/). 

```
docker --version
```

## Github action: run pytest

Github actions are encoded in yaml files in the directory 

`.github/workflows/python-tests.yml`.

Follows the example pages:
- [Building in testing python](https://docs.github.com/en/actions/guides/building-and-testing-python)

To test this locally:
```
act -j  build
```
