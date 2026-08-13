When it is time to release a new version of reference tools (either a minor or major version), you can follow the two procedures below.

Pre-release steps:

1. Ensure the source version markings are updated:
   * The "sonar.projectVersion" field of [`sonar-project.properties`](https://github.com/JHUAPL-DTNMA/dtnma-tools/blob/main/sonar-project.properties#L6) has the correct value.
1. If necessary, update the copyright year in the following files:
   * [`apply_license.sh`](https://github.com/JHUAPL-DTNMA/dtnma-tools/blob/main/apply_license.sh#L32)
   * [`docs/api/footer.html`](https://github.com/JHUAPL-DTNMA/dtnma-tools/blob/main/docs/api/footer.html#L26)
   * [`docs/api/header.tex`](https://github.com/JHUAPL-DTNMA/dtnma-tools/blob/main/docs/api/header.tex#L172)
1. Ensure that the spec version markings are accurate to the REFDM release in the `versionHandler()` function of [`nm_rest.c`](https://github.com/JHUAPL-DTNMA/dtnma-tools/blob/main/src/refdm/nm_rest.c) source.
1. Ensure the license markings are all up-to-date using:
   ```sh
   ./apply_license.sh
   ```
   and if necessary commit the updates to the main branch.
1. Verify that all issues and PRs targeting the associated milestone are completed or closed.

Release steps:

1. On the repo's main page, click on "Releases" in the right side bar
2. Go to Draft a new release, then under "select a tag", make a new version tag (e.g. "v2.0.1") targeting the correct (main) branch
3. Specify the release title, generate release notes for the changelog, set it as the latest release, then publish
4. Close the associated milestone after the release, verifying that there are no open issues or PRs
