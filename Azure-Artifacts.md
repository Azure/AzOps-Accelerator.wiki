*Coming soon*

### In this article

- [Prerequistes](#prerequistes)
- [Move the file](#move-the-file)
- [Configure the pipeline](#configure-the-pipeline)
- [Configure the feed](#configure-the-feed)

---

## Automated

### Module

The first part of setting up an internal feed for the AzOps-Accelerator is to create an internal PowerShell repository and in this case we're setting up Azure Artifacts which is a NuGet feed.

#### Prerequistes

Follow the Getting Started guide for [Azure Pipelines](#./Azure-Pipelines.md)

---

#### Move the files

It's recommended to move the `sync.yml` template from to the root of the `.pipelines` directory.

---

#### Configure the pipeline

Create a new pipeline, selecting the existing files:

- .pipelines/sync.yml

It's recommended to name the pipeline `AzOps - Sync`.

---

#### Configure the feed

Navigate to Azure Artifacts within the project.

Select the visibility option based upon your organization preference. In the example we're using the project as the scope boundary.

![Create a new feed](./Media/Feeds/New-Feed.png)

### Workflow

## Manual
