## Scripts

Run either the `bash` or `powershell` script blocks from within the root of repository.

```bash
# Copy templates to the root
cp -R .pipelines/templates/simple/ .pipelines/

# Edit the following files
.pipelines/pull.yml
.pipelines/push.yml

# Remove Actions
rm -rf .github/
```

```powershell
# Copy actions templates
Copy-Item -Path ./.pipelines/templates/simple/* -Destination ./.pipelines/ -Recurse

# Remove pipelines
Remove-Item -Path ./.github/ -Recurse -Force
```

After running the script blocks, the following pipeline variables will need to be created.

- ARM_CLIENT_ID
- ARM_CLIENT_SECRET
- ARM_TENANT_ID
- ARM_SUBSCRIPTION_ID


## 1. Create the Azure DevOps project

If you don't already have an Azure DevOps Project;
Go to [dev.azure.com](https://dev.azure.com), log in to the organisation and create a new private Project

## 2. Create the repository

Within the Azure DevOps project, import the [Enterprise-Scale](https://github.com/Azure/Enterprise-Scale) repository from GitHub. Repository importing documentation can be found [here](https://docs.microsoft.com/azure/devops/repos/git/import-git-repository).

![Importing a repository](../media/ado-import-repo.png)

## 3. Configure the pipelines

*Create* two new pipelines, selecting the existing files `.azure-pipelines/azops-pull.yml` & `.azure-pipelines/azops-push.yml`.
It is a good practice to name these pipelines `AzOps - Pull` and `AzOps - Push` respectively (in both the YAML file, *and* the pipeline itself after you create it).

![Creating a pipeline](../media/ado-pipeline-create.png)

When creating the pipelines, define a new secret variable to each of the pipelines.
This variable is the connection credentials to Azure, that we generated in the Prerequisites script at the beginning.

* AZURE_CREDENTIALS - Set as the value of the *$escapedServicePrincipalJson* variable string from the script at the beginning of this article.

![Pipeline variable](../media/ado-pipeline-variable.png)

## 4. Configure the Environment Approvers

In Environments, open `AzureEnv` and select `Approvals and checks`, then configure an Approval for a user or group.

![Environment approval](../media/ado-env-approval.png)

## 5. Configure repository permissions

The build service account must have the following permissions on the repository:

* `<Project>\Contributors`

In the *Repository* - *Manage Repository* - *Permissions* screen, ensure that in the Repository permissions that the Contributors group has the `Force Push` permission set to Allow.  

![Force Push](../media/ado-repo-forcepush.png)

Whilst on the Repository Permissions screen, find the Build User in the list and copy their name for the next step.

![Build service username](../media/ado-repo-buildservice.png)

Finally, add the user to the Contributor group in *Project Settings* - *Permissions* - *Contributors* - *Members*.

![Permissions](../media/ado-permissions-group.png)

### 6. Configure repository branch policies

In order for the `AzOps Push` pipeline to run, set the repository `main` branch to [require build verification](https://docs.microsoft.com/en-us/azure/devops/repos/git/branch-policies) using most of default settings, but do define a path filter `/azops/*`.

![Build Policy](../media/ado-add-build-policy.png)

It is also recommend to allow only `squash` merge types from branches into `main`.

![Repo policy](../media/ado-repo-policy.png)

### 7. Discover Environment

At this stage we're ready to discover your environment with the `AzOps - Pull` pipeline.  However, if you have a greenfield environment with no Management Groups configured then its advised that you select a Enterprise Scale [Reference Implementation](https://github.com/Azure/Enterprise-Scale/blob/main/docs/EnterpriseScale-Deploy-reference-implentations.md) to deploy to Azure.

Manually trigger the `AzOps - Pull` pipeline. The pipeline will run, and discover the existing Azure environment at the configured scope.

The following steps will be executed automatically to ensure that the current Azure environment is represented in your Azure DevOps repository:

* Current Management Group, Subscriptions, Policy Definitions and Policy Assignments are discovered and RESTful representation of the resources are saved as ARM template parameters file.
* If changes are detected that is not represented in your `main` branch, it will create `system` branch representing your current configuration as ARM templates parameter file.
* Create a Pull Request (PR) with the name `Azure Change Notification` (`system`  -> `main`) and auto-merge into `main`.

### 8. Verify PR and merge

Once the discovery process has completed, select the Pull Request that was automatically created (`Azure Change Notification`). Verify the changes discovered by clicking in the Files tab within the PR. In order to accept these changes into your `main` branch:

1. If you enabled Environment approvals, there will be An `Az-Ops Push` Build queued that needs approval.
1. Complete the pull request with a `Squash commit`, deleting the system branch.

![Repo policy](../media/ado-complete-pr.png)

The current Azure environment is now represented in your repository, there will be an `azops` folder of the `main` branch. By default the `AzOps Pull` pipeline will run every 6 hours, however you can invoke this action at any time when you suspect configuration drift due to Out of Band changes in Azure.

## Next steps

Once Azure DevOps reflects your existing Azure environment, you can [deploy a new Policy Assignment](./deploy-new-policy-assignment.md).

## Supported scenarios

We currently support all AzOps scenarios. However, the Pull Request procedure slightly deviates from the review process in GitHub. In its default configuration, Azure DevOps starts the build validation process when a Pull Request is created. To support the same AzOps push scenario, the manual review process (approval) has to be completed before the AzOps - Push pipeline will start. Azure DevOps environments support Approvals and checks which we will be leveraged for the Pull Request flow.
