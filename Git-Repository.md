# Guidelines

### Merging into main
There are several requirements that need to be met before merging into the `main` Branch since it always reflects the currently deployed productive source code. The pull request will tell you wether merging is possible or if there are any unmet requirements.

 > **Note:** When merging always choose `Squash and merge` to squash all commits within the PR into one single commit! 


### Branches
For each development task, create a separate branch. Each logically completed individual task should be committed. A branch always corresponds to a issue and adhere to the following naming convention:
```html
WWI21-<ISSUE_NO>-<DESCRIPTION>
WWI21-58-poc-setup
``` 

# Secrets

This section describes and explains all the required secrets stored in this repository.
They can be found in this repository under `Settings` > `Secrets and variables`.

| **Secret** | **Type** | **Description** | **Example Value** |
| ---------- | -------- |--------------- | ------------------ |
| `GCP_WORKLOAD_IDENTITY_PROVIDER` | `Action` | he full identifier of the Workload Identity Provider, including the project number, pool name, and provider name. If provided, this must be the full identifier which includes all parts ([source](https://github.com/google-github-actions/auth)).  This required value can be retrieved by executing the `/scripts/github-actions-gcp.sh` script. | `projects/123456789/locations/global/workloadIdentityPools/my-pool/providers/my-provider` |
| `GCP_SERVICE_ACCOUNT` | `Action` | Email address or unique identifier of the Google Cloud service account for which to impersonate and generate credentials ([source](https://github.com/google-github-actions/auth)). `service-account` and `project-id` can be retrieved by executing the `/scripts/github-actions-gcp.sh` script. | `<service-account>@<project-id>.iam.gserviceaccount.com` |