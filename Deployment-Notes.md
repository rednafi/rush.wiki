Welcome to the rush wiki!

# Deployment Notes

You have to bump the version in two places. Bummer!!!

* Bump the `__version__` variable in `rush_cli/__init__.py`
* Bump the `version` variable in `pyproject.toml`
* Push to master branch and the CI will take care of the deployment to PyPI
* To skip the CI while pushing to the master branch, commit like this:
    ```
    git commit -m "Fixed bugs [skip-ci]"
    ```
