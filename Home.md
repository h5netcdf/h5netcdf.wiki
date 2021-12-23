Welcome to the h5netcdf wiki!

# Contribution Guidelines

- New features and changes should be added via Pull Requests from forks for contributors as well as maintainers.
- Pull Requests should have at least one approval.
- Self merges without approval are allowed for repository maintenance and hotfixes.
- Directly pushing to the repository main branch should only be used as a last resort.
- Releases should be introduced via Pull Request and approved. Exception: Patch release after hotfix. 

# Release Workflow

1. Create release commit (can be done per PullRequest for more visibility)
    * set `__version__` in [h5netcdf/h5netcdf/core.py](https://github.com/h5netcdf/h5netcdf/blob/master/h5netcdf/core.py) to the wanted version (eg. `0.11.0`)
    * set `version` in [h5netcdf/setup.py](https://github.com/h5netcdf/h5netcdf/blob/master/setup.py) to the wanted version
    * update CHANGELOG.rst if necessary
    * add/update sections to README.rst (or documentation) if necessary
2. Create release
    * draft [new github release](https://github.com/h5netcdf/h5netcdf/releases/new)
    * tag version (eg `v0.11.0`) `@ Target: master`
    * set release title (eg. `release 0.11.0`)
    * add release description (eg. `bugfix-release`), tbd.

This will start the CI workflow once again. The workflow creates `sdist` and universal `wheel` and uploads it to PyPI.

