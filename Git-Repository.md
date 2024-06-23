# Guidelines

### Merging into main
There are several requirements that need to be met before merging into the `main` Branch since it always reflects the currently deployed productive source code. The pull request will tell you wether merging is possible or if there are any unmet requirements.

> [!IMPORTANT]
>
> When merging always choose `Squash and merge` to squash all commits within the PR into one single commit! 

### Branches
For each development task, create a separate branch. Each logically completed individual task should be committed. A branch always corresponds to a issue and adhere to the following naming convention:
```html
WWI21/<ISSUE_NO>-<DESCRIPTION>
WWI21/58-poc-setup
``` 



# Structure

This section presents the structure of this repository.

```javas

ROOT
├── .github
│   └── workflows               // hold all github action workflows
│       ├── deploy.yml          // ├── continuous deployment pipeline
│       └── integration.yml     // └── integration deployment pipeline
|
├── .gitignore
├── .ruff.toml
├── .vscode                     // vs code specific files
│   ├── launch.json             // └── local launch json for debugging
│   └── settings.json.       
|
├── README.md
├── renovate.json
├── requirements.txt            // holds all python dependencies for local dev, prod and pipeline runs
├── doc                         // holds files relevant for documentation in readme.md or wiki
│   └── imgs                    // └── figures and images used in this repository's documentation
|
├── scripts                     // holds misc scripts for local dev
│   └── github-actions-gcp.sh
|
├── src                         // contains main source code
│   ├── cloud-function-1        // ├── source code for 1st cloud function
|   ├── cloud-function-2        // ├── source code for 2nd cloud function
|   ├── ...                     // ├── source code for 2nd cloud function
|   └── transformer             // └── contains transormation business logic
|
└── test                        // contains all tests
    ├── e2e                     // ├── contains all end-to-end tests
    │   └── ...                 
    ├── integration             // ├── contains all integration tests
    │   └── ...
    └── unit                    // └── contains all unit tests
        └── ...
```


# Secrets

This section describes and explains all the required secrets stored in this repository.
They can be found in this repository under `Settings` > `Secrets and variables`.


> [!CAUTION]
>
> **Never publish or push credentials, secrets, or any sensitive information directly to your repository or any other public platform.**
> Exposing sensitive information can lead to security vulnerabilities, unauthorized access, and potential data breaches. Always use secure methods to manage and store your credentials.

| **Secret** | **Type** | **Description** | **Example Value** |
| ---------- | -------- |--------------- | ------------------ |
| `GCP_WORKLOAD_IDENTITY_PROVIDER` | `Action` | he full identifier of the Workload Identity Provider, including the project number, pool name, and provider name. If provided, this must be the full identifier which includes all parts ([source](https://github.com/google-github-actions/auth)).  This required value can be retrieved by executing the `/scripts/github-actions-gcp.sh` script. | `projects/123456789/locations/global/workloadIdentityPools/my-pool/providers/my-provider` |
| `GCP_SERVICE_ACCOUNT` | `Action` | Email address or unique identifier of the Google Cloud service account for which to impersonate and generate credentials ([source](https://github.com/google-github-actions/auth)). `service-account` and `project-id` can be retrieved by executing the `/scripts/github-actions-gcp.sh` script. | `<service-account>@<project-id>.iam.gserviceaccount.com` |
| `DOCKER_HUB_USERNAME ` | `Action` | Username of the corresponding Docker Hub account. Docker images will be published automatically to this container registry by the deployment pipeline. | `<username-as-a-simple-string>` |
| `DOCKER_HUB_ACCESSTOKEN ` | `Action` | Access token of (not password!) the corresponding Docker Hub account. Docker images will be published automatically to this container registry by the deployment pipeline. | `<accesstoken-as-a-simple-string>` |
| `GCP_SERVICE_ACCOUNT_CERTIFICATE ` | `Action` | Google Cloud Platform Service account certificate json contents **encoded as a base 64 string**. | `<json-as-base64>` |

> [!NOTE]
> Use `echo $(<certificate-file.json) | base64` to encode the certificate file (here named to `certificate-file.json`).