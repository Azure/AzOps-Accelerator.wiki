Create the following repository secrets:

- ARM_CLIENT_ID
- ARM_CLIENT_SECRET
- ARM_TENANT_ID
- ARM_SUBSCRIPTION_ID

Run either the `bash` or `powershell` script blocks from within the root of repository.

```bash
# Create workflows directory
mkdir .github/workflows

# Copy actions templates
cp -R .github/templates/simple/ .github/workflows/

# Remove pipelines artefacts
rm -rf .pipelines/
```

```powershell
# Create workflows directory
New-Item -Path ./ -Name ".github/workflows" -ItemType Directory

# Copy actions templates
Copy-Item -Path ./.github/templates/simple/* -Destination ./.github/workflows/ -Recurse

# Remove pipelines
Remove-Item -Path ./.pipelines/ -Recurse -Force
```
