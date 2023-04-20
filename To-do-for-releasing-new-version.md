1. Update version in `setup.py` and `seml/__init__.py`
2. Commit and push changes: `git commit -m "Update version"`, `git push`
3. Remove old wheels: `rm -r build dist seml.egg-info`
4. Generate distribution archives: `python setup.py sdist bdist_wheel`
5. Push to PyPI: `python -m twine upload --repository pypi dist/*`
6. Publish on Anaconda (add more instructions here once you've done this)
7. Publish release notes (features, bug fixes, breaking changes) on GitHub.
8. If there are breaking changes, announce them in Mattermost.