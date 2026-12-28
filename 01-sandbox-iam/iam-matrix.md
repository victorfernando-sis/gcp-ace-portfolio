# IAM matrix

Use Workload Identity or direct authenticated gcloud sessions for local
testing. Do not download or commit service-account keys.

| Principal | Role | Scope | Justification | Key/auth posture |
|---|---|---|---|---|
| Project administrator | `roles/owner` or repository/project owner role | One sandbox project | Performs setup and teardown | Interactive SSO/MFA; no local JSON key |
| `sandbox-sa@PROJECT_ID.iam.gserviceaccount.com` | `roles/logging.viewer` | One sandbox project | Reads recent logs for permission validation | No key; impersonation or Workload Identity Federation |
| `viewer@EXAMPLE.com` | `roles/viewer` | One sandbox project | Confirms read-only human access | Interactive Google identity; no key |

## Scope rules

- Grant roles on the project, not the organization or folder, unless inherited
  access is intentionally being tested.
- Remove the viewer and service-account bindings when the exercise ends.
- Do not grant `roles/owner`, `roles/editor`, or `roles/iam.securityAdmin` to
  the service account.
- Review service-account impersonation separately from project role bindings:
  the caller needs `roles/iam.serviceAccountTokenCreator` only when
  impersonation is required.

## Permission verification

```bash
export PROJECT_ID="PROJECT_ID"
export VIEWER="viewer@EXAMPLE.com"
export SANDBOX_SA="sandbox-sa"
export SA_EMAIL="${SANDBOX_SA}@${PROJECT_ID}.iam.gserviceaccount.com"

gcloud projects get-iam-policy "$PROJECT_ID" \
  --flatten="bindings[].members" \
  --filter="bindings.members:(${VIEWER}|${SA_EMAIL})" \
  --format="table(bindings.role,bindings.members)"
```
