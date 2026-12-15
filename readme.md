# GitHub Actions for Qase TestOps

*  Create Qase test runs: [qase-tms/gh-actions/run-create](https://github.com/qase-tms/gh-actions/tree/main/run-create).
*  Complete (close) Qase test runs: [qase-tms/gh-actions/run-complete](https://github.com/qase-tms/gh-actions/tree/main/run-complete).
*  Send test reports in JUnit, XCTest, Qase, and Allure formats: [qase-tms/gh-actions/report](https://github.com/qase-tms/gh-actions/tree/main/report).
*  Create Qase environments: [qase-tms/gh-actions/env-create](https://github.com/qase-tms/gh-actions/tree/main/env-create).
*  Create Qase milestones: [qase-tms/gh-actions/milestone-create](https://github.com/qase-tms/gh-actions/tree/main/milestone-create).

## Requirements

All actions in this repository are [Docker container actions](https://docs.github.com/en/actions/sharing-automations/creating-actions/about-custom-actions#types-of-actions), so the job that uses them must meet GitHub's requirements for this action type:

* **Linux runner.** Docker container actions run only on Linux runners. `windows-*` and `macos-*` runners are not supported. Both `x64` and `arm64` runners are supported.
* **Docker on self-hosted runners.** GitHub-hosted `ubuntu-*` runners already have Docker installed. A self-hosted runner must have Docker installed, and the user the runner runs as must have access to it.

If your tests run on Windows or macOS, upload the results as an artifact and report them to Qase from a separate job on a Linux runner:

```yaml
jobs:
  test:
    runs-on: macos-latest
    steps:
      # ... run tests
      - uses: actions/upload-artifact@v4
        with:
          name: test-results
          path: test-results.xml

  qase-report:
    needs: test
    if: always()
    runs-on: ubuntu-latest
    env:
      QASE_TESTOPS_API_TOKEN: ${{ secrets.QASE_TOKEN }}
    steps:
      - uses: actions/download-artifact@v4
        with:
          name: test-results
      - uses: qase-tms/gh-actions/run-create@v1
        id: qase-run-create
        with:
          project: CODE
          title: Test Run
      - uses: qase-tms/gh-actions/report@v1
        with:
          project: CODE
          id: ${{ steps.qase-run-create.outputs.id }}
          format: junit
          path: test-results.xml
      - uses: qase-tms/gh-actions/run-complete@v1
        with:
          project: CODE
          id: ${{ steps.qase-run-create.outputs.id }}
```

## Authentication

All actions accept a `token` input for the Qase API token. Alternatively, you can set the `QASE_TESTOPS_API_TOKEN` environment variable at the workflow or job level, and all actions will use it automatically:

```yaml
env:
  QASE_TESTOPS_API_TOKEN: ${{ secrets.QASE_TOKEN }}

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: qase-tms/gh-actions/run-create@v1
        with:
          project: CODE
          title: Test Run
      # ... no need to pass token to each action
```

If both the `token` input and the environment variable are provided, the `token` input takes priority.