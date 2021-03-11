Overview of the stages which the Pull tasks execute:

**Checkout** - _Pull repository source_  
This stage checkouts out the repository source code from the Source Control Platform to the CI/CD runner.

**Configure** - Setup Git global configs  
_Setup the local git command line tools to allow to commit and push changes back to the repository._

**Checkout** - Switch to Git automated branch  
_Switch branches from the main branch to a newly created automated branch._

**Dependencies** - Install required PowerShell modules  
_Download and install Pre-release version of the AzOps module._  
_Download and install Az.Accounts, Az.Billing, Az.Resources and PSFramework as their dependencies of the AzOps module._

**Connect** - Authenticate Azure PowerShell session  
_Authenticate the PowerShell session on the runner via Service Principals to allow interactions with Azure Resource Manager._

**Initialize** - Generate local state  
_Generate a local file system structure of the Azure Resource Manager hierarchy within the runner._

**Status** - Check for changes  
_Validate if there have been any changes within Azure Resource Manager and the Git representation of the hierarchy._

**Add** - Add files to the index  
_If the previous step is true, add the file changes into the index ready for commit._

**Commit** - Record changes to the repository  
_Make a note of the changes within the index for the git log_

**Push** - Update remote refs along with associated objects  
_Push the newly committed changes from the local automated branch to a new remote automated branch._

**Merge** - Create pull request and merge into base ref  
_Create a pull request from the remote automated branch and merge it straight into main if permitted._