---
name: data-storage
description: Remote storage for large files, datasets, documents, presentations, reports, and other non-code projects, using GCS by default. Use when choosing a storage location or setting up data access and sync.
user-invocable: true
disable-model-invocation: false
---

# Data storage and curation

Git holds code, configuration, text-based project documentation, and small results.
Use remote storage for large files and non-code projects such as documents,
presentations, and reports. This skill uses GCS by default, but remote storage
can use Box, Dropbox, Google Drive, iCloud storage, or another service.

Follow the user's or project's chosen service. Record the remote location,
access requirements, and sync or recovery procedure in the project skill or docs.
For another service, use its supported tools and storage layout; GCP setup is
not required. The bucket rules, local mirror layout, and commands below describe
the default GCS workflow.

For GCS, all data buckets must belong to the user's designated GCP project.
Local directories are derived working copies, not the source of truth.

## Default GCS storage rules

Use a data bucket in the designated GCP project for datasets, checkpoints,
embeddings, caches, and other large artifacts. Record the bucket and resource
prefix in the owning repository and experiment README. Confirm bucket ownership
before using an existing bucket; selecting a project in gcloud does not change
which project owns a bucket. Manage new buckets and their permissions through
the project's infrastructure configuration. Do not use a Terraform state bucket
for application or research data.

- Nothing over a few KB goes in git. The only data committed is source files,
  configs, small JSON libraries and manifests, and the small result figures or
  tables a document renders.
- Retained large artifacts belong in the bucket. Being regenerable does not by
  itself justify archival: experiment products are the protocol and top-level
  results, with enough documentation to rerun them. Keep intermediates only for
  a concrete evidence or rerun-cost reason.
- The repo must be reproducible. Required inputs must be committed, pullable, or
  regenerable through documented commands. Preserve code/data revisions and
  configuration; do not require a full experiment database or every candidate
  artifact merely to close out a session.

Deciding where a retained file goes: it belongs in the bucket if it is large (more than a
few MB) or regenerable from code; it belongs in the repo if it is a source file,
a small config or library, or a result the document or figure renders. When
unsure, keep the repo lean and put it in the bucket.

## GCS local mirror per machine

Export exactly one WORKSPACE_DATA_DIR for the machine. All projects and worktrees
reuse it. Its immediate children are GCS bucket names. Never create a separate
data root for a task or run. If the machine root is unknown, establish it before
preparing data rather than inventing a project-local directory. Do not load .env
implicitly. Reuse a project's existing canonical data-home variable when it has one.

```sh
export WORKSPACE_DATA_DIR="$HOME/.workspace-data"
```

```text
$WORKSPACE_DATA_DIR/
  <bucket-name>/
    <project>/<resource>/
```

Maintained experiment code, plotting scripts, and documentation belong in the
owning repo. Sync selected experimental plots and result data to GCS. Exact source
snapshots attached to runs are provenance evidence; do not back up duplicate code
bundles, environments, caches, or live databases. Workspace scratch is for session
notes, not the durable mirror.

Name experiment directories YYYY-MM-DD-short-description, using the start date
and a concise free-form topic. Keep the identifier stable and related runs inside
it. For imported work with no known start date, use the import date and note that
choice in its README. Each README should support review through purpose, status,
findings, and reproduction links, without imposing a task, method, or results schema.
One experiment can span multiple tasks. The experiment chooses its internal layout.

## GCS access and sync

Install the [Google Cloud CLI](https://docs.cloud.google.com/sdk/docs/install).
Use your own account and an existing bucket you are authorized to access. Replace
the example values below with the project ID and bucket recorded by the project.

```sh
gcloud auth login
export GCP_PROJECT_ID='your-gcp-project'
export DATA_BUCKET='your-data-bucket'
gcloud storage buckets describe "gs://$DATA_BUCKET" --project="$GCP_PROJECT_ID"
```

Check the reported owning project and bucket settings. Keep research buckets
private and enable versioning through the project's infrastructure configuration
before publishing retained artifacts. CLI login and application-default login are
separate: use the project's documented application-default credentials or workload
identity setup when running client-library code. See
[Cloud Storage authentication](https://docs.cloud.google.com/storage/docs/authentication).

Follow the project's documented CLI and environment contract first. Versioned
assets can require a release publisher that verifies manifests and refuses
overwrites; generic rsync must not bypass that boundary.

For ordinary directory transfers with no managed publication protocol, set a
resource prefix and preview a download:

```sh
export DATA_PREFIX='your-project/your-resource'
mkdir -p "$WORKSPACE_DATA_DIR/$DATA_BUCKET/$DATA_PREFIX"
gcloud storage rsync "gs://$DATA_BUCKET/$DATA_PREFIX" "$WORKSPACE_DATA_DIR/$DATA_BUCKET/$DATA_PREFIX" --recursive --dry-run
```

Inspect the proposed changes, then repeat without --dry-run to download. To
preview publishing changes back to the same prefix:

```sh
gcloud storage rsync "$WORKSPACE_DATA_DIR/$DATA_BUCKET/$DATA_PREFIX" "gs://$DATA_BUCKET/$DATA_PREFIX" --recursive --dry-run
```

Check the destination and changed files before repeating without --dry-run.
Rsync is directional and can overwrite changed destination objects; resolve
conflicting edits before transfer. Do not add deletion flags or sync the entire
machine data root. See the
[rsync reference](https://docs.cloud.google.com/sdk/gcloud/reference/storage/rsync).

After transfer, inspect a new dry run and verify the project's expected files and
hashes. Record the data prefix, relevant object generations or manifest hashes,
and code revision in the experiment README or session evidence. A successful
command alone is not evidence that the right data was published.
