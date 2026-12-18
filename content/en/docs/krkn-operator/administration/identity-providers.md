---
title: Identity Providers (OIDC)
description: Configure Keycloak or Dex login, group mappings, and external account controls
weight: 9
---

# Identity Providers (OIDC)

The operator supports **OpenID Connect (OIDC)** login through **Keycloak** or **Dex**, alongside local accounts and Bearer JWTs. Users sign in with their existing identity provider account; on first login the operator auto-provisions a user record, and permissions come from group mappings you define.

{{% notice info %}}
Neither the operator nor the console sets up or manages the Keycloak/Dex server itself — provision and configure the identity provider on your side. This integration is currently a proof of concept: production identity deployments have not been exercised, so review your security requirements before enabling it.
{{% /notice %}}

---

## Rollout Order

Enable providers in this order to avoid locking yourself out:

1. **Deploy the console** with OIDC login — it falls back gracefully to local login while the operator returns 404 for provider discovery
2. **Deploy the operator**, then create the provider with **enabled: false**
3. **Enable the provider** only once the console and operator share an origin (scheme, host, and port must match — cross-origin redirects are rejected)

Every enable or disable rotates the session epoch, so all users must log in again.

---

## Managing Providers (Admin)

Provider configuration lives under **User Management**, with tabs for **Providers**, **Group mapping**, **Users**, **Blacklist**, and **Accounts**:

| Setting | Detail |
|---------|--------|
| Provider type | Keycloak or Dex |
| Issuer URL | Cannot be changed after creation |
| Client ID / secret | OIDC client credentials |
| Callback URL | The operator's redirect URL |
| Admin client credentials | Keycloak only — powers remote group discovery; removable without touching the login client |
| CA cert / skip TLS verify | For providers serving private CAs |
| Enabled | Off by default at creation |

Provider configuration is stored as Kubernetes Secrets in the operator namespace.

Deleting a provider disables it, clears its group mappings, and records a tombstone; providers created from legacy environment variables (`KEYCLOAK_*`) return 409 on delete. Deleted and re-created providers get new identities — users must log in again.

---

## Login and Sessions

- Login uses the Authorization Code flow with PKCE; the browser never receives the identity provider's tokens
- Verified users get an HttpOnly session cookie (8 hours, signed with the operator's JWT key); CSRF tokens are required for non-GET browser requests
- The login page shows a button per **enabled** provider alongside local login
- Existing Bearer JWT authentication continues to work unchanged

---

## Groups and Permissions

External users get permissions exclusively through **group mappings** defined on local groups:

- Mappings match a provider and an **exact group claim value** — for Keycloak, full paths such as `/Engineering/Ops`
- The ID token's `groups` claim must contain full group paths; unmapped groups grant nothing
- Membership changes take effect on the next login
- Keycloak supports browsing remote groups in the **Group mapping** tab via admin credentials; with **Dex**, enter group claim values manually (Dex connectors don't expose a group directory)

---

## Account Controls (Admin)

From the **Users** and **Blacklist** tabs you can:

- **Deactivate** an account (login refused, sessions end)
- **Delete** an account — a new login creates a fresh record; existing sessions die
- **Blacklist** an identity — blocks are keyed to provider, issuer, and subject, and are re-checked at WebSocket handshake, before each message, and periodically on log streams

Provider configuration and identity blocks are included in [Backup and Restore](backup-restore/).

{{% notice info %}}
A legacy environment-variable configuration (`KEYCLOAK_ISSUER_URL`, `KEYCLOAK_OIDC_CLIENT_ID`, etc., typically wired through Helm `operator.extraEnv`) creates a read-only provider with ID `keycloak`. A Secret-backed provider with the same ID takes precedence.
{{% /notice %}}
