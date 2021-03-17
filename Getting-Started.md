## Discover the environment

At this stage we're ready to discover your environment with the `AzOps - Pull` pipeline.  However, if you have a greenfield environment with no Management Groups configured then its advised that you select a Enterprise Scale [Reference Implementation](https://github.com/Azure/Enterprise-Scale/blob/main/docs/EnterpriseScale-Deploy-reference-implentations.md) to deploy to Azure.

Manually trigger the `AzOps - Pull` pipeline. The pipeline will run, and discover the existing Azure environment at the configured scope.

The following steps will be executed automatically to ensure that the current Azure environment is represented in your Azure DevOps repository:

- Current Management Group, Subscriptions, Policy Definitions and Policy Assignments are discovered and RESTful representation of the resources are saved as ARM template parameters file.
- If changes are detected that is not represented in your `main` branch, it will create `system` branch representing your current configuration as ARM templates parameter file.
- Create a Pull Request (PR) with the name `Azure Change Notification` (`system` -> `main`) and auto-merge into `main`.

## Verify the pull request

Once the discovery process has completed, select the Pull Request that was automatically created (`Azure Change Notification`). Verify the changes discovered by clicking in the Files tab within the PR. In order to accept these changes into your `main` branch:

1. If you enabled Environment approvals, there will be An `Az-Ops Push` Build queued that needs approval.
2. Complete the pull request with a `Squash commit`, deleting the system branch.

![Verify](./Media/Pull-Request-Verify.png)

The current Azure environment is now represented in your repository, there will be an `azops` folder of the `main` branch. By default the `AzOps Pull` pipeline will run every 6 hours, however you can invoke this action at any time when you suspect configuration drift due to Out of Band changes in Azure.

## Supported scenarios

We currently support all AzOps scenarios. However, the Pull Request procedure slightly deviates from the review process in GitHub. In its default configuration, Azure DevOps starts the build validation process when a Pull Request is created. To support the same AzOps push scenario, the manual review process (approval) has to be completed before the AzOps - Push pipeline will start. Azure DevOps environments support Approvals and checks which we will be leveraged for the Pull Request flow.
