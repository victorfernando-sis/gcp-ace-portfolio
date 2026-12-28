# Teardown

Run cleanup in this order. Replace the placeholder values before running the
commands.

```bash
export PROJECT_ID="PROJECT_ID"
export SANDBOX_SA="sandbox-sa"
export VIEWER="viewer@EXAMPLE.com"
export SA_EMAIL="${SANDBOX_SA}@${PROJECT_ID}.iam.gserviceaccount.com"

gcloud config set project "$PROJECT_ID"

# Remove experiment bindings; never delete a project owner's inherited admin role.
gcloud projects remove-iam-policy-binding "$PROJECT_ID" \
  --member="user:${VIEWER}" \
  --role="roles/viewer"

gcloud projects remove-iam-policy-binding "$PROJECT_ID" \
  --member="serviceAccount:${SA_EMAIL}" \
  --role="roles/logging.viewer"

# Remove optional impersonation grant if it was created.
gcloud iam service-accounts remove-iam-policy-binding "$SA_EMAIL" \
  --member="user:${VIEWER}" \
  --role="roles/iam.serviceAccountTokenCreator" \
  2>/dev/null || true

# Delete the service account only after all project bindings are removed.
gcloud iam service-accounts delete "$SA_EMAIL" \
  --quiet
```

## Final zero-billables check

Run these checks after cleanup. `ZERO=0` for each command is the expected
result.

```bash
gcloud compute instances list --project="$PROJECT_ID" --format="value(name)"
gcloud compute disks list --project="$PROJECT_ID" --format="value(name)"
gcloud compute addresses list --project="$PROJECT_ID" --format="value(name)"
gcloud sql instances list --project="$PROJECT_ID" --format="value(name)"
gcloud container clusters list --project="$PROJECT_ID" --format="value(name)"

gcloud projects get-iam-policy "$PROJECT_ID" \
  --flatten="bindings[].members" \
  --filter="bindings.members:(${VIEWER}|${SA_EMAIL}|${SANDBOX_SA})" \
  --format="table(bindings.role,bindings.members)"
```

Pass criteria:

- Every compute/address/database/Kubernetes list returns no rows.
- The IAM filter returns no experiment principal or role.
- No external IP, persistent disk, SQL instance, GKE cluster, or local JSON key
  remains.
- The project has no billable resources created by this exercise.
