# Create Test Run

Create a new test run in Qase TMS and return its ID.

## Requirements

This is a Docker container action: it runs only on Linux runners (`x64` or `arm64`), and self-hosted runners must have Docker installed. See [Requirements](https://github.com/qase-tms/gh-actions#requirements) for details and a workaround for Windows and macOS runners.

## Inputs


### token

Qase API token. You can get it in your account settings.
If not provided, the `QASE_TESTOPS_API_TOKEN` environment variable will be used.

### project

**Required**. Project code where the test run will be created.

### title

**Required**. Test run title. 

### description

Test run description, shown on the test run page.
Markdown formatting is supported in descriptions.

### environment

Qase test environment to use for a new test run.
For example, 'dev', 'feature-123', 'production'

### milestone

Qase milestone to use for a new test run, specified by ID.

### plan

Qase test plan to use for a new test run, specified by ID.

### verbose

Verbose mode. Default: false.

## Outputs

### id

ID of the created test run.

## Example usage

### Using token input

Full workflow with creating and completing a test run:

```yaml
steps:
  - name: Create a Qase test run
    uses: qase-tms/gh-actions/run-create
    id: qase-run-create
    with:
      token: ${{ secrets.QASE_TOKEN }}
      project: CODE
      title: Test Run Title
      description: |
        Test Run Description
        Use multiline text and [markdown formatting](https://example.com)
      environment: my-env
      milestone: 123
      plan: 321

  - name: Run tests
    env:
      QASE_TESTOPS_PROJECT: CODE
      QASE_TESTOPS_API_TOKEN: ${{ secrets.QASE_TOKEN }}
      QASE_TESTOPS_RUN_ID: ${{ steps.qase-run-create.outputs.id }}
    run: |
      # Run tests here  

  - name: Complete a Qase test run
    uses: qase-tms/gh-actions/run-complete
    id: complete
    # use always() to run even if test step failed or job was canceled
    # but don't run if creating a test run failed before this step
    if: always() && steps.qase-run-create.result == 'success'
    with:
      token: ${{ secrets.QASE_TOKEN }}
      project: CODE
      id: ${{ steps.qase-run-create.outputs.id }}
```

### Using environment variable

Set `QASE_TESTOPS_API_TOKEN` once at the workflow level, and all actions will use it automatically:

```yaml
env:
  QASE_TESTOPS_API_TOKEN: ${{ secrets.QASE_TOKEN }}

steps:
  - name: Create a Qase test run
    uses: qase-tms/gh-actions/run-create
    id: qase-run-create
    with:
      project: CODE
      title: Test Run Title
      description: |
        Test Run Description
      environment: my-env
      milestone: 123
      plan: 321

  - name: Run tests
    env:
      QASE_TESTOPS_PROJECT: CODE
      QASE_TESTOPS_RUN_ID: ${{ steps.qase-run-create.outputs.id }}
    run: |
      # Run tests here  

  - name: Complete a Qase test run
    uses: qase-tms/gh-actions/run-complete
    id: complete
    if: always() && steps.qase-run-create.result == 'success'
    with:
      project: CODE
      id: ${{ steps.qase-run-create.outputs.id }}
```
