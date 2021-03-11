Overview of the stages which the Pull tasks execute:

**Checkout** - _Pull repository source_  
This stage checkouts out the repository source code from the Source Control Platform to the CI/CD runner.

**Configure** - _Setup Git global configs_  
Setup the local git command line tools to allow to commit and push changes back to the repository.

**Checkout** - _Switch to Git automated branch_  
Switch branches from the main branch to a newly created automated branch.

**Dependencies** - _Install required PowerShell modules_  
Download and install Pre-release version of the AzOps module.  
Download and install Az.Accounts, Az.Billing, Az.Resources and PSFramework as their dependencies of the AzOps module.

**Connect** - _Authenticate Azure PowerShell session_  
Authenticate the PowerShell session on the runner via Service Principals to allow interactions with Azure Resource Manager.

**Initialize** - _Generate local state_  
Generate a local file system structure of the Azure Resource Manager hierarchy within the runner.

**Status** - _Check for changes_  
Validate if there have been any changes within Azure Resource Manager and the Git representation of the hierarchy.

**Add** - _Add files to the index_  
If the previous step is true, add the file changes into the index ready for commit.

**Commit** - _Record changes to the repository_  
Make a note of the changes within the index for the git log.

**Push** - _Update remote refs along with associated objects_  
Push the newly committed changes from the local automated branch to a new remote automated branch.

**Merge** - _Create pull request and merge into base ref_  
Create a pull request from the remote automated branch and merge it straight into main if permitted.