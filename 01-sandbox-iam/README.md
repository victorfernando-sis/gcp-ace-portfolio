# Sandbox IAM

This exercise creates a least-privilege IAM sandbox with one project, one
restricted service account, and one read-only human principal. The project
holder remains the principal for administration; delegated work runs under the
service account and never uses an interactive user key.

## Hierarchy and scope

```text
Organization or folder (optional)
└── Project: sandbox project
    ├── Project-level roles
    │   ├── viewer human: read-only validation
    │   └── no roles on the project owner account
    └── Service account
        └── Project resource role: log viewer or custom role
```

Prefer project-level grants for this one-project sandbox. Organization and
folder grants are inheritance boundaries and should not be used unless the
exercise explicitly needs cross-project access.

## Trade-offs

1. Viewer gives broad read access, but it is least exposure for a validation principal.
2. A service account is more auditable than a user key, and Workload Identity avoids a JSON key.
3. Project scope is isolated but requires repeated setup for each new project.
4. Basic roles are easier to demonstrate, but predefined or custom roles provide finer control.
5. This exercise creates no VM, disk, database, cluster, or public IP, so it should remain bill-free.

## Commands used

```bash
export PROJECT_ID="PROJECT_ID"
export SANDBOX_SA="sandbox-sa"

gcloud config set project "$PROJECT_ID"
gcloud projects describe "$PROJECT_ID" --format="value(projectId)"
gcloud iam service-accounts create "$SANDBOX_SA" \
  --display-name="Sandbox service account"

gcloud projects add-iam-policy-binding "$PROJECT_ID" \
  --member="serviceAccount:${SANDBOX_SA}@${PROJECT_ID}.iam.gserviceaccount.com" \
  --role="roles/logging.viewer"
gcloud projects get-iam-policy "$PROJECT_ID" \
  --flatten="bindings[].members" \
  --filter="bindings.role:roles/logging.viewer"
```
