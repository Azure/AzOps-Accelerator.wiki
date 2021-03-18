### In this article

- [Prerequistes](#prerequistes)

---

### Prerequistes

Follow the Getting Started guide for [Azure Pipelines](#./Azure-Pipelines.md)

---

### Move Files

It's recommended to move the `sync.yml` template from to the root of the `.pipelines` directory.

---

### Configure pipeline

Create a new pipeline, selecting the existing files:

- .pipelines/sync.yml

It's recommended to name the pipeline `AzOps - Sync`.

---

### Configure feed

Navigate to Azure Artifacts within the project.

Select the visibility option based upon your organization preference. In the example we're using the project as the scope boundary.

![Create a new feed](./Media/Feeds/New-Feed.png)
