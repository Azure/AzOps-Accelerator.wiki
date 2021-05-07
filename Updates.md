## Overview

This Accelerator has been constructed whereby repositories are created from a template design. This means at the point in time when the downstream repository is created, it is up to date however as time progress the upstream repository will advance. Due to on-going development of this project (AzOps) there are situations where it's recommended the downstream workflows / pipelines are updated. We aren't planning to alter the Actions / Pipelines files too frequently however manually copying the contents isn't the perfect solution.

To provide the ability to update Actions / Pipelines on demand we created a solution 'Patch', this will allow users to periodically check the upstream repository (Azure/AzOps-Accelerator) for any changes to the SCM folders and if so copy them changes downstream by creating a new temporary branch and opening a Pull Request for the user to review the changes.

## Prerequisites

Due to permission limitations on the built-in GitHub Token which Git authenticates with it's not possible to push any changes to the `.github/` directory. This means that the Patch workflow requires a manually created [Personal Access Token](https://github.com/settings/tokens) to be provides as a Repository Secrets with the `workflow` permissions set.

<Image>

## GitHub Actions

[Source](https://github.com/Azure/AzOps-Accelerator/blob/main/.github/workflows/patch.yml)

## Azure Pipelines

_Coming soon_




