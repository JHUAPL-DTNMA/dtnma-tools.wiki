When it is time to release a new version of reference tools (either a minor or major version), you can follow the two procedures below.

Pre-release steps:

1. If necessary, update the copyright year in the following files:
   * [`apply_license.sh`](https://github.com/JHUAPL-DTNMA/dtnma-tools/blob/main/apply_license.sh#L32)
   * [`docs/api/footer.html`](https://github.com/JHUAPL-DTNMA/dtnma-tools/blob/main/docs/api/footer.html#L26)
   * [`docs/api/header.tex`](https://github.com/JHUAPL-DTNMA/dtnma-tools/blob/main/docs/api/header.tex#L172)
2. Ensure the license markings are all up-to-date using:
   ```sh
   ./apply_license.sh
   ```
   and if necessary commit the updates to the main branch.
3. Verify that all issues and PRs targeting the associated milestone are completed or closed.

Release steps:

1. On the repo's main page, click on "Releases" in the right side bar
2. Go to Draft a new release, then under "select a tag", make a new version tag (e.g. "v2.0.1") targeting the correct (main) branch
3. Specify the release title, generate release notes for the changelog, set it as the latest release, then publish
4. Close the associated milestone after the release, verifying that there are no open issues or PRs
1. Check if the release tag automatically triggered a CI action by going to the Actions tab and seeing if there are any jobs run for the tag
1. For PyPI, if the release tag didn't automatically trigger the CI action, you can run them manually in a local working copy of the repo on the tag (run `git checkout vX.Y.Z`), locally following [these](https://packaging.python.org/en/latest/guides/distributing-packages-using-setuptools/#uploading-your-project-to-pypi) python docs.The goal is to get an access/API token for your PyPI account, copying from the upstream, and uploading the distribution to PyPI using twine Specifically the following steps:
```
python3 -m build --sdist
python3 -m build --wheel
twine check dist/*
# only if the check succeeds
twine upload dist/*
```