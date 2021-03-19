
Overview of the jobs and steps which the Push tasks run through:

## Settings:

Strict Mode - 
Auto Merge - 

## Workflow:

### Jobs

Pre:

**Checkout** - _Pull repository source_
This stage checkouts out the repository source code from the Source Control Platform to the CI/CD runner.

**Dependencies** - _Install required PowerShell modules_
Download and install Pre-release version of the AzOps module.
Download and install Az.Accounts, Az.Billing, Az.Resources and PSFramework modules.

**Connect** - _Authenticate Azure PowerShell session_
Authenticate the PowerShell session on the runner via Service Principal.

**Initialize** - _Generate local state_
Generate a local file system structure of the Azure Resource Manager hierarchy within the runner.

**Issue** - _Write issue and stop workflow_
If changes are detected within the Git Diff then halt the workflow and write warning message to Pull Request.

Push:

**Checkout** - _Pull repository source_
This stage checkouts out the repository source code from the Source Control Platform to the CI/CD runner.

**Dependencies** - _Install required PowerShell modules_
Download and install Pre-release version of the AzOps module.
Download and install Az.Accounts, Az.Billing, Az.Resources and PSFramework modules.

**Connect** - _Authenticate Azure PowerShell session_
Authenticate the PowerShell session on the runner via Service Principal.

**Diff** - _Check for changes_
Validate if there have been any changes within Azure Resource Manager and the Git representation of the hierarchy.

**Deploy** - Push the changes
> Push the new template changes to Azure Resource Manager

Post: 

**Checkout** - _Pull repository source_
> This stage checkouts out the repository source code from the Source Control Platform to the CI/CD runner.


