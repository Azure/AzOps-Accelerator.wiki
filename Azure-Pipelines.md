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

## Supported scenarios

We currently support all AzOps scenarios. However, the Pull Request procedure slightly deviates from the review process in GitHub. In its default configuration, Azure DevOps starts the build validation process when a Pull Request is created. To support the same AzOps push scenario, the manual review process (approval) has to be completed before the AzOps - Push pipeline will start. Azure DevOps environments support Approvals and checks which we will be leveraged for the Pull Request flow.
