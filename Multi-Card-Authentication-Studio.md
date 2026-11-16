# Multi-Card Authentication Studio and Identity Architecture

## Overview

Enterprise identity management demands both flexibility and strict security. Rather than forcing organizations into a single identity silo, 👍kanban implements a **Multi-Card Authentication Studio**. Administrators can configure, reorder, test, and enable multiple independent authentication providers simultaneously.

Supported authentication card types:
- **Local Admin:** Built-in argon2id hashed credentials for platform administrators.
- **OAuth2 / OpenID Connect (OIDC):** Enterprise SSO supporting Okta, Google Workspace, GitHub, GitLab, Keycloak, and Authentik.
- **LDAPS / StartTLS:** Active Directory and OpenLDAP directory integration with TLS certificate pinning.
- **WebAuthn / Passkeys:** Hardware security keys (FIDO2/YubiKey) and platform biometrics (Touch ID, Windows Hello) with Relying Party display string `rp.name = "👍kanban"`.
- **TOTP Authenticator:** Time-based one-time password second-factor enforcement.

---

## First-Boot Setup Wizard (`/setup`)

On initial installation, 👍kanban boots into a secure provisioning state. Until the platform is initialized, all routes redirect to `/setup`.

![First-Boot Setup Wizard](images/01-first-boot-setup.png)

### Bootstrap Security Invariants

1. **Single-Use Bootstrap Token (`kb_setup_*`):** When the container starts for the first time, a cryptographically secure token prefixed with `kb_setup_` is generated and written exclusively to container logs or stdout. Initial account creation requires providing this token.
2. **Pre-Session CSRF Protection:** First-boot requests establish a strict double-submit cookie handshake using `__Host-kb_csrf` (over HTTPS) and `kb_csrf` (fallback) headers to prevent cross-site onboarding attacks.
3. **Atomic Root Workspace Creation:** The wizard provisions the initial Server Administrator, creates the default workspace and project, and immediately invalidates the bootstrap token.

---

## Multi-Card Login Experience (`/login`)

The login screen presents enabled authentication methods as clean, discrete cards sorted in the exact sequence determined by the administrator.

![Multi-Card Login Screen](images/02-multi-card-login.png)

### Key Features of Multi-Card Login

- **Sort Order Control:** Providers are displayed according to their configured `sort_rank`, allowing primary enterprise SSO cards to take prominent visual priority.
- **Zero Implicit Email Auto-Merge Invariant:** A critical security flaw in many SaaS systems is the automatic linking of accounts based solely on matching email addresses. In 👍kanban, auto-merging is strictly forbidden. An identity claim from an external provider will only bind to an existing account if the user explicitly authorizes the link through verified secondary credentials.
- **Passkey and Biometric Priority:** Users with registered WebAuthn credentials can authenticate with a single touch, without entering usernames or passwords.

---

## Admin Authentication Studio (`/admin/auth`)

Server Administrators configure identity providers through the visual Auth Studio at `/admin/auth`. Access to this studio requires Authenticator Assurance Level 2 (AAL2) credentials.

![Admin Authentication Studio](images/03-admin-auth-studio.png)

### Studio Controls and Capabilities

- **Enable / Disable Toggles:** Instantly activate or suspend identity providers without losing configuration settings.
- **Drag-and-Drop Reordering:** Change the display order of cards on the `/login` screen in real time.
- **Write-Only Secrets:** Client secrets, LDAP bind passwords, and private keys are write-only. Once saved, they cannot be read back by client browsers or administrative APIs.
- **Live Handshake Testing:** The `Test Handshake` button validates endpoint connectivity, TLS certificate validation, and credential binding without modifying live user sessions.

### Envelope Encryption (`MASTER_KEK`)

All sensitive authentication secrets stored in the database are encrypted at rest using envelope encryption:
- Secrets are encrypted using an AES-256-GCM data encryption key (DEK).
- The DEK is encrypted using the platform Master Key Encryption Key (`MASTER_KEK`), supplied via environment variable or hardware security module (HSM).

### The `LOCKOUT_PREVENTED` Invariant

To eliminate administrative lockouts:
- The system continuously evaluates the active admin authentication paths.
- If an administrator attempts to disable or delete the sole remaining active admin card (e.g., disabling Local Admin before configuring working SSO), the mutation is rejected with error code `LOCKOUT_PREVENTED`.
- At least one verified administrative authentication path must remain active at all times.
