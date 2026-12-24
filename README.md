# IMPLVR-Workflows

IMPLVR Workflows are meant to host each workflow that might help or be used by multiple repos.

Currently the following workflows are created:

- [docker-publish.yml](https://github.com/IMTEL/IMPLVR-Workflows/blob/main/.github/workflows/docker-publish.yml): Creates a docker image and publishes them to a registry as long. Refrains from pushing to the registry on a pull request

Refer to each individual file or the github action plugin for the parameters needed to set it up  

To use them, create a workflow in your repository and link to them as a action, as following

```yaml
jobs:
  job-name:
    uses: IMTEL/IMPLVR-Workflows/.github/workflows/workflow-file.yml@main
```
