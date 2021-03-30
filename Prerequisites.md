_Coming soon_

## Requirements

- [AzureAD Module](https://www.powershellgallery.com/packages/AzureAD)

Please complete the following steps to create a Service Principal with the required permissions for use in the GitHub Actions / Azure Pipelines.
A PowerShell script is provided below that simplifies this process. This script uses the AzureAD PowerShell module, which you need to install as a Administrator.

You may need to elevate your access to Azure before being able to create a root scoped assignment. For more information on how to do this, please refer to [this document](https://github.com/Azure/Enterprise-Scale/blob/main/docs/EnterpriseScale-Setup-azure.md)

1. Create your AAD Service Principal (SPN) for AzOps
2. Create the ARM Role Assignment for the SPN with Owner permissions
3. (Optional) Assign the AzureAD Directory Reader permission

```powershell
#
# Create Service Principal and assign
# 'Owner' role to tenant root scope '/'
#
$servicePrincipal = New-AzADServicePrincipal -Role Owner -Scope / -DisplayName AzOps

Write-Output "ARM_TENANT_ID: $((Get-AzContext).Tenant.Id)"
Write-Output "$((Get-AzContext).Subscription.Id)"
Write-Output "$($servicePrincipal.ApplicationId)"
Write-Output "$($servicePrincipal.Secret))"

#
# Install the Module *If Required*
#
Install-Module -Name AzureAD #Do this in PowerShell as admin

#
# Connect to Azure Active Directory
#
$credential = Get-Credential
Connect-AzureAD -Credential $credential

#
# Get AzOps Service Principal from Azure AD
#
$aadServicePrincipal = Get-AzureADServicePrincipal -Filter "DisplayName eq 'AzOps'"

#
# Get Azure AD Directory Role
#
$DirectoryRole = Get-AzureADDirectoryRole -Filter "DisplayName eq 'Directory Readers'"
#$DirectoryRole = Get-AzureADDirectoryRole | Where-Object {$_.DisplayName -eq "Directory Readers"} #If the line above doesn't work with the Filter param, then do this.

if ($DirectoryRole -eq $NULL) {
    Write-Output "Directory Reader role not found. This usually occurs when the role has not yet been used in your directory"
    Write-Output "As a workaround, try assigning this role manually to the AzOps App in the Azure portal"
}
else {
    #Add service principal to Directory Role
    Add-AzureADDirectoryRoleMember -ObjectId $DirectoryRole.ObjectId -RefObjectId $aadServicePrincipal.ObjectId
}
```
