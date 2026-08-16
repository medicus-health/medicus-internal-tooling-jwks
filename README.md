# medicus-claude-jwks

Hosts the public key (JWKS) for the "Medicus Claude Workflows" Transactional
API app, registered in the `medicus` repo's
`backend/config/third-party/applications/medicus-claude-workflows.xml`.

Only the public key lives here, safe to be public, that's what a JWKS is for.
The matching private key is a GitHub Actions secret on `medicus-claude`,
used only by the `create-transactional-api-draft` workflow.

Served at:
https://raw.githubusercontent.com/medicus-health/medicus-claude-jwks/main/jwks.json
