## Create the project

Browse to [Azure DevOps](https://dev.azure.com), authenticate to the organisation and create a new _Private_ or _Enterprise_ project.

## Create the repository

Within the newly created project, import the template repository from GitHub.

Provide the Clone URL of the AzOps Accelerator repository.

![Import the repository parameters](./Media/Import-Repository-2.png)

Additional documentation can be found [here](https://docs.microsoft.com/azure/devops/repos/git/import-git-repository).

## Delete actions directory

As this deployment will be configured for Azure Pipelines it is safe to delete the `.github` folder.

![Actions](./Media/Delete-Actions.png)

## Configure the pipelines

Create two new pipelines, selecting the existing files:

- .pipelines/pull.yml
- .pipelines/push.yml

It is a good practice to name these pipelines `AzOps - Pull` and `AzOps - Push` respectively (in both the YAML file, *and* the pipeline itself after you create it).

![Create the pipelines](./Media/Pipeline-Create.png)

When creating the pipelines, create the following variables:

![Set the pipeline variables](./Media/Pipeline-Variables.png)

Set the `ARM_CLIENT_SECRET` as secret.

The variables can also be created using the Azure CLI:

```azurecli
az pipelines variable create \
    --name 'ARM_TENANT_ID' \
    --project '<ProjectName>' \
    --pipeline-name 'AzOps - Pull' \
    --secret false \
    --value ''

az pipelines variable create \
    --name 'ARM_SUBSCRIPTION_ID' \
    --project '<ProjectName>' \
    --pipeline-name 'AzOps - Pull' \
    --secret false \
    --value ''

az pipelines variable create \
    --name 'ARM_CLIENT_ID' \
    --project '<ProjectName>' \
    --pipeline-name 'AzOps - Pull' \
    --secret false \
    --value ''

az pipelines variable create \
    --name 'ARM_CLIENT_SECRET' \
    --project '<ProjectName>' \
    --pipeline-name 'AzOps - Pull' \
    --secret true \
    --value ''
```

These variables will used to authenticate with Azure.

## Configure repository permissions

The build service account must have the following permissions on the repository:

- `<Project>\Contributors`

In the *Repository* - *Manage Repository* - *Permissions* screen, ensure that in the Repository permissions that the Contributors group has the `Force Push` permission set to Allow.

![Force Push](./Media/Repository-Permissions.png)

Whilst on the Repository Permissions screen, find the Build User in the list and copy their name for the next step.

![Build service username](./Media/Repository-Permissions-2.png)

Finally, add the user to the Contributor group in *Project Settings* - *Permissions* - *Contributors* - *Members*.

![Permissions](./Media/Repository-Permissions-3.png)

## Configure repository branch policies

In order for the `AzOps Push` pipeline to run, set the repository `main` branch to [require build verification](https://docs.microsoft.com/en-us/azure/devops/repos/git/branch-policies) using most of default settings, but do define a path filter `/azops/*`.

![Build Policy](./Media/Branch-Policies.png)

It is also recommend to allow only `squash` merge types from branches into `main`.

![Repo policy](./Media/Merge-Types.png)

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
