---
name: add-oidc-client
description: >-
  Registers or updates an OpenID Connect (OIDC) client in home-lab/authelia across
  clients.yaml, tracked secret placeholders, docker-compose.yml, .gitlab-ci.yml, and
  shared GitLab CI/CD variables. Use when onboarding an OIDC relying party to Authelia SSO.
---

# Onboard OIDC Client (`home-lab/authelia`)

Use Authelia's official **[OpenID Connect 1.0 Relying Party Client Integrations](https://www.authelia.com/integration/openid-connect/clients/)** directory as the primary reference for application-specific settings (`redirect_uris`, `scopes`, `claims_policy`, `token_endpoint_auth_method`, PKCE, and public vs confidential mode). When a service uses proxy SSO instead of OIDC, follow **[Traefik Proxy Integration](https://www.authelia.com/integration/proxies/traefik/)** (`forwardAuth` middleware in the consuming repository — no `clients.yaml` entry needed).

## 1. Client Wiring in `src/authelia-config/clients.yaml`
- Append the client under `identity_providers.oidc.clients` (`<service>` lowercase slug, `<SERVICE>` uppercase snake_case) using the upstream guide plus local conventions:
  - `client_secret: '{{ secret "/run/secrets/<SERVICE>_OAUTH_CLIENT_SECRET" }}'` (for confidential clients; rendered via Authelia's Go `template` filter — the backing GitLab variable in `home-lab/authelia` MUST store a `$pbkdf2-sha512$310000$...` or `$argon2id$...` digest rather than plaintext)
  - `authorization_policy: "two_factor"` and `consent_mode: "implicit"`
- **Authelia 4.39+ ID Token Claims (`claims_policies`)**: Authelia 4.39+ omits `email`, `name`, `groups`, and `preferred_username` from `id_token` by default (serving them from `/api/oidc/userinfo`). Whenever an app reads profile, group, or custom claims directly from `id_token`, define `identity_providers.oidc.claims_policies.<service>` and set `claims_policy: "<service>"` on the client.
- **CORS (`src/authelia-config/identity_providers.yaml`)**: `allowed_origins_from_client_redirect_uris: true` authorizes redirect origins automatically; add to `cors.allowed_origins` only for separate SPA origins.

## 2. Local 4-File Secret Plumbing & Provisioning
1. **Placeholder (`src/secrets/services/<SERVICE>_OAUTH_CLIENT_SECRET`)**: Write `PLACEHOLDER` so local Compose validation resolves the file path.
2. **Compose (`src/docker-compose.yml`)**: Append `"<SERVICE>_OAUTH_CLIENT_SECRET"` to `services.authelia.secrets` and add `<SERVICE>_OAUTH_CLIENT_SECRET: { file: ./secrets/services/<SERVICE>_OAUTH_CLIENT_SECRET }` under top-level `secrets:`.
3. **CI Artifact Overlay (`.gitlab-ci.yml`)**: Under `setup:generate-build-artifacts` (`# services`), append a single-quoted item:
   ```yaml
   - 'printf "%s\n" "${<SERVICE>_OAUTH_CLIENT_SECRET:?<SERVICE>_OAUTH_CLIENT_SECRET is not set}" > $BUILD_ARTIFACTS_DIR/secrets/services/<SERVICE>_OAUTH_CLIENT_SECRET'
   ```
4. **Asymmetric OIDC Secret Provisioning**: Idempotently provision `<SERVICE>_OAUTH_CLIENT_SECRET` (`home-lab/authelia` digest + `<project_path>` hex plaintext) via `agents/homelab/scripts/provision-oidc-secret.sh`:
   ```bash
   provision-oidc-secret.sh "<project_path>" "<SERVICE>_OAUTH_CLIENT_SECRET"
   ```

## 3. Validation & Verification
- Validate modified YAML files via `validate-yaml.py` and `.gitlab-ci.yml` via `lint-gitlab-ci.sh` (`agents/homelab/scripts/`).
- Use branch `feat/<service>-oidc` (or `chore/<service>-oidc`) and Conventional Commit `feat(oidc): register <service> oidc client` (merge before deploying the consuming service).
- Verify CI job `test:authelia:validate-config` passes and inspect its log trace to confirm zero `option 'client_secret' is plaintext` warnings for `<service>`.
