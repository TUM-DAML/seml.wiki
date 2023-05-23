1. Update version in `setup.py` and `seml/__init__.py`
2. Commit and push changes: `git commit -m "Update version"`, `git push`
3. Remove old wheels: `rm -r build dist seml.egg-info`
4. Generate distribution archives: `python setup.py sdist bdist_wheel`
5. Push to PyPI: `python -m twine upload --repository pypi dist/*`
6. Publish on Anaconda
   1. The conda package is managed in [seml-feedstock](https://github.com/conda-forge/seml-feedstock) (the repository is managed by `n.gao@tum.de`, write a mail if you need access)
   2. To update the package, update the version number in `recipe/meta.yaml` (see update instructions in `readme.md`)
7. Publish release notes (features, bug fixes, breaking changes) on GitHub.
8. If there are breaking changes, announce them in Mattermost.