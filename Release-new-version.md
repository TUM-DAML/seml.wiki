1. Update version in `setup.py` and `seml/__init__.py`
2. Commit changes as `Update version`
3. Generate distribution archives: `python setup.py sdist bdist_wheel`
4. Push to PyPI: `python -m twine upload --repository pypi dist/*`
5. Publish release notes (features, bug fixes, breaking changes) on GitHub.
6. If there are breaking changes, announce them in Mattermost.