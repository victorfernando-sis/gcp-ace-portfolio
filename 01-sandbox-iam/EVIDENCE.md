# Evidence

All project IDs, email addresses, account names, IP addresses, request IDs,
and tokens below are sanitized.

## 403 failure

```text
ERROR: (gcloud) HTTP request failed.
Forbidden: 403
The caller does not have permission
required for method `logging.logEntries.list`.
Required IAM permission: logging.logEntries.list
```

**Root cause:** the test principal had not been granted
`roles/logging.viewer`, or a stale impersonation credential was still using a
different service account. The command below distinguishes the permission
from the credential by checking both policy and active identity.

## Fix command

```bash
export PROJECT_ID="PROJECT_ID"
export SANDBOX_SA="sandbox-sa"
export SA_EMAIL="${SANDBOX_SA}@${PROJECT_ID}.iam.gserviceaccount.com"

gcloud auth list --filter=status:ACTIVE
gcloud iam service-accounts get-iam-policy "$SA_EMAIL"

gcloud projects add-iam-policy-binding "$PROJECT_ID" \
  --member="serviceAccount:${SA_EMAIL}" \
  --role="roles/logging.viewer"

gcloud projects get-iam-policy "$PROJECT_ID" \
  --flatten="bindings[].members" \
  --filter="bindings.members:${SA_EMAIL}"
```

## Pass output

```text
bindings.members: serviceAccount:sandbox-sa@PROJECT_ID.iam.gserviceaccount.com
bindings.role: roles/logging.viewer
```

Validation should then return a 0 exit code and no 403 response:

```bash
gcloud logging read 'timestamp >= "-5m"' \
  --project="$PROJECT_ID" \
  --limit=5
echo "exit=$?"
```
