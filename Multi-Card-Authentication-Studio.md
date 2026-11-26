# [Guide] Multi-Card Authentication Studio and Identity Architecture

## Overview

Enterprise identity management demands both flexibility and strict security. Rather than forcing organizations into a single identity silo, 👍kanban implements a **Multi-Card Authentication Studio**. Administrators can configure, reorder, test, and enable multiple independent authentication providers simultaneously.

Supported authentication card types:
- **Local Admin:** Built-in argon2id hashed credentials for platform administrators.
- **OAuth2 / OpenID Connect (OIDC):** Enterprise SSO supporting Okta, Google Workspace, GitHub, GitLab, Keycloak, and Authentik.
- **LDAPS / StartTLS:** Active Directory and OpenLDAP directory integration with TLS certificate pinning and nested group sync.
- **WebAuthn / Passkeys:** Hardware security keys (FIDO2/YubiKey) and platform biometrics (Touch ID, Windows Hello) with Relying Party display string `rp.name = "👍kanban"`.
- **TOTP Authenticator:** Time-based one-time password second-factor enforcement.

```mermaid
flowchart TD
    Login["/login Surface (Multi-Card Container)"] --> Cards["Ordered Cards by sort_rank"]
    Cards --> C1["Local Admin - argon2id hash"]
    Cards --> C2["OAuth2 / OIDC - Enterprise SSO and Claims"]
    Cards --> C3["LDAPS / StartTLS - Pinned TLS certs"]
    Cards --> C4["WebAuthn Passkeys - FIDO2 / TouchID / YubiKey"]

    C1 --> Verify["Session Token Minting"]
    C2 --> Verify
    C3 --> Verify
    C4 --> Verify

    Verify --> MFA{"MFA Enforced?"}
    MFA -->|Yes| TOTP["TOTP Second Factor / Recovery Codes"]
    MFA -->|No| Session["AAL1 Session Minted"]
    TOTP --> AAL2["AAL2 Session Minted (Admin-Capable)"]
```

---

## First-Boot Setup Wizard

On initial installation, 👍kanban boots into a secure provisioning state. Until the platform is initialized, all routes redirect to `/setup`.

![First-Boot Setup Wizard](images/01-first-boot-setup.png)

### Bootstrap Security Invariants

1. **Single-Use Bootstrap Token** (`kb_setup_*`): When the container starts for the first time, a cryptographically secure token prefixed with `kb_setup_` is generated and written exclusively to container logs or stdout. Initial account creation requires providing this token.
2. **Pre-Session CSRF Protection:** First-boot requests establish a strict double-submit cookie handshake using `__Host-kb_csrf` (over HTTPS) and `kb_csrf` (fallback) headers to prevent cross-site onboarding attacks.
3. **Atomic Root Workspace Creation:** The wizard provisions the initial Server Administrator, creates the default workspace and project, and immediately invalidates the bootstrap token.

---

## Multi-Card Login Experience

The login screen presents enabled authentication methods as clean, discrete cards sorted in the exact sequence determined by the administrator.

![Multi-Card Login Screen - Desktop Light](images/slice1-desktop-1440x900-light.png)

### Key Features of Multi-Card Login

- **Sort Order Control:** Providers are displayed according to their configured `sort_rank`, allowing primary enterprise SSO cards to take prominent visual priority while preserving fallback admin access.
- **Zero Implicit Email Auto-Merge Invariant:** A critical security flaw in many SaaS systems is the automatic linking of accounts based solely on matching email addresses. In 👍kanban, auto-merging is strictly forbidden. An identity claim from an external provider will only bind to an existing account if the user explicitly authorizes the link through verified secondary credentials.
- **Passkey and Biometric Priority:** Users with registered WebAuthn credentials can authenticate with a single touch, without entering usernames or passwords.

---

## Admin Authentication Studio

Server Administrators configure identity providers through the visual Auth Studio at `/admin/auth`. Access to this studio requires Authenticator Assurance Level 2 (AAL2) credentials.

![Admin Authentication Studio - Desktop Dark](images/slice1-desktop-1440x900-dark.png)
![Admin Authentication Studio - Tablet Landscape](images/slice1-desktop-1024x768.png)
![Admin Authentication Studio - Tablet Portrait](images/slice1-tablet-portrait-768x1024.png)
![Admin Authentication Studio - Mobile Portrait](images/slice1-mobile-portrait-390x844.png)

### Studio Controls and Capabilities

- **Enable / Disable Toggles:** Instantly activate or suspend identity providers without losing configuration settings.
- **Drag-and-Drop Reordering:** Change the display order of cards on the `/login` screen in real time.
- **Write-Only Secrets:** Client secrets, LDAP bind passwords, and private keys are write-only. Once saved, they cannot be read back by client browsers or administrative APIs.
- **Live Handshake Testing:** The `Test Handshake` button validates endpoint connectivity, TLS certificate validation, and credential binding without modifying live user sessions.
  - Draft Cards: `POST /api/v1/admin/auth-cards/test-handshake` validates unsaved drawer parameters before committing to PostgreSQL.
  - Saved Cards: `POST /api/v1/admin/auth-cards/{card_ref}/test-handshake` tests an active or disabled card against live network endpoints.

### Envelope Encryption (`MASTER_KEK`)

All sensitive authentication secrets stored in the database are encrypted at rest using envelope encryption:
- Secrets are encrypted using an AES-256-GCM data encryption key (DEK).
- The DEK is encrypted using the platform Master Key Encryption Key (`MASTER_KEK`), supplied via environment variable or hardware security module (HSM).

---

## Lockout Prevention

To prevent catastrophic platform lockouts where administrators lose all access:
- The system continuously evaluates active administrative authentication pathways before permitting any card modification or deletion.
- If an administrator attempts to disable or delete the sole remaining active admin card (e.g., disabling Local Admin before configuring working SSO), the mutation is rejected with RFC 7807 problem code `409 Conflict` (`LOCKOUT_PREVENTED`).
- Disabling or deleting the local admin card strictly requires that an external provider card has an active administrator account mapping AND has completed a verified interactive `SERVER_ADMIN` login within the last 15 minutes (`handshake_probe_15m` layer, `HANDSHAKE_PROBE_MAX_AGE_SECONDS = 900`, recorded via `record_external_admin_handshake`). Administrative test handshakes (`POST /api/v1/admin/auth-cards/test-handshake` and `POST /api/v1/admin/auth-cards/{card_ref}/test-handshake`) validate endpoint connectivity and health only; they NEVER satisfy `handshake_probe_15m`.

```mermaid
sequenceDiagram
    autonumber
    actor Admin as Server Administrator
    participant UI as Auth Studio (/admin/auth)
    participant API as /api/v1/admin/auth-cards
    participant DB as PostgreSQL (kb_auth)

    Admin->>UI: Toggle Local Admin card to Disabled
    UI->>API: PATCH /api/v1/admin/auth-cards/{id} (is_enabled: false)
    API->>DB: Query active admin cards excluding target card
    alt Remaining Active Admin Cards == 0
        DB-->>API: 0 Active Admin Paths Remain
        API-->>UI: 409 Conflict (LOCKOUT_PREVENTED: sole admin card)
        UI-->>Admin: Show Error Modal: Cannot disable sole remaining admin card
    else External Card Active but No Interactive Login within 15m
        API-->>UI: 409 Conflict (LOCKOUT_PREVENTED: handshake_probe_15m)
        UI-->>Admin: Error: External SERVER_ADMIN login required within 15 minutes (test handshakes do not qualify)
    else External Admin Card Verified via Interactive Login within 15m
        API->>DB: UPDATE auth_provider_cards SET is_enabled = false
        DB-->>API: 200 OK
        API-->>UI: Card disabled successfully
    end
```

---

## AAL2 Step-Up

All administrative surfaces and sensitive mutations require Authenticator Assurance Level 2 (AAL2) step-up authentication (`Depends(require_admin_aal2)`).

![WebSudo Replay Active](images/slice1-websudo-replay-active.png)

### WebSudo Replay Architecture

When an administrator attempts a sensitive action (such as saving a newly configured LDAP card, modifying role bindings, or minting API tokens) after their session has fallen back to AAL1:
1. The backend responds with HTTP 403 `AAL2_REQUIRED`.
2. The frontend intercepts the response, captures the pending mutation in an in-memory queue, and opens the WebSudo elevation modal over the dirty editor drawer.
3. The administrator enters their password, TOTP code, or touches their passkey to elevate to AAL2.
4. Upon successful elevation, the pending mutation is automatically replayed with the newly elevated session credentials. Dirty form inputs are preserved without data loss.
5. The elevated AAL2 session remains active for a sliding window of 900 seconds (15 minutes). Explicit step-down is available via `POST /api/v1/auth/aal2/drop`.

---

## MFA Enrollment

Multi-factor authentication provides an essential layer of security for all user tiers and is strictly required for Server Administrators.

![TOTP Recovery Codes Generation](images/slice1-totp-recovery-codes.png)
![MFA Provisioning and Recovery Codes](images/34-mfa-recovery-codes.png)

### Supported MFA Mechanisms

- **TOTP (Time-Based One-Time Password):** Standard RFC 6238 TOTP using compatible mobile authenticator applications (Google Authenticator, Microsoft Authenticator, 1Password, Bitwarden).
  - Enrollment endpoint: `POST /api/v1/auth/mfa/totp/enroll` generates base32 secret and QR code URI.
  - Confirmation endpoint: `POST /api/v1/auth/mfa/totp/confirm` validates the first 6-digit code to activate MFA on the account.
  - Verification endpoint: `POST /api/v1/auth/mfa/verify` validates subsequent codes during login and WebSudo step-up.
- **Hardware Security Keys and WebAuthn Passkeys:** Direct FIDO2 browser authentication.
  - Registration: Uses standard browser navigator.credentials.create with Relying Party display name `rp.name = "👍kanban"` and ASCII FQDN `rp.id`.
- **Break-Glass Backup Recovery Codes:** Ten high-entropy single-use recovery codes (`RECOVERY_CODE_COUNT = 10`) generated during MFA enrollment.
  - Stored in PostgreSQL using secure one-way salted hashes.
  - Regenerated via `POST /api/v1/auth/mfa/recovery/regenerate`.
  - Once a code is used, it is permanently consumed and cannot be reused.

---

## Active Directory and LDAPS Integration

The LDAP provider card connects 👍kanban directly to Microsoft Active Directory or OpenLDAP directory trees over secure encrypted channels.

![LDAP Test Draft Handshake Success](images/slice1-ldap-test-draft-success.png)

### Step-by-Step Guide: Connecting Active Directory

1. **Navigate to Auth Studio:** Open `/admin/auth` and click **Add Authentication Card**, then select **LDAP / Active Directory** (or click the **Active Directory** preset).
2. **Configure Server Connection:** Enter the directory connection URL in **Server URL** (e.g., `ldaps://ad.corp.local:636` for direct LDAPS, or `ldap://ad.corp.local:389` with **StartTLS** toggle enabled). Plaintext LDAP without encryption is strictly rejected. Optionally upload a custom PEM **CA Certificate** (`ca_cert_pem`) for private enterprise PKI. Note that SPKI certificate pins (`spki_sha256_pins`, up to 4 lowercase 64-hex SHA-256 digests) are configured via the administrative REST API.
3. **Configure Service Account Bind:** Enter the read-only service account distinguished name in **Bind DN** (`service_bind_dn`, e.g., `CN=KanbanService,OU=ServiceAccounts,DC=corp,DC=example,DC=com`) and provide the **Bind Password** (stored encrypted at rest using AES-256-GCM envelope encryption).
4. **Define User Search Scope:** Specify **Base DN** (`base_dn`, e.g., `OU=Users,DC=corp,DC=example,DC=com`), enter **User Search Filter** (`user_search_filter`) syntax matching `sAMAccountName` or `userPrincipalName` (default `(&(objectClass=person)(uid={username}))`, Active Directory preset `(&(objectCategory=person)(sAMAccountName={username}))`), and configure **Subject Attribute** (default `entryUUID`, Active Directory uses `objectGUID`), **Email Attribute** (`mail`), and **Display Name Attribute** (default `cn`, Active Directory uses `displayName`).
5. **Configure Active Directory Nested Group Sync:** Set **Access Mode** (`any_user` or `group_restricted`, default `any_user`), map **Member Of Attribute** (`memberOf`), and configure **Group DN Map** (`group_dn_map`) utilizing recursive AD token groups to bind AD security groups to 👍kanban roles (`SERVER_ADMIN`, `WORKSPACE_ADMIN`, `PROJECT_ADMIN`, `WORKSPACE_MEMBER`). In `group_restricted` access mode, populate **User Groups** and **Admin Groups** DN allowlists.
6. **Execute Draft Handshake Probe:** Click **Test Handshake** before saving. The backend executes `POST /api/v1/admin/auth-cards/test-handshake` to verify TLS certificate negotiation and directory bind. Once green, click **Create Card**.

---

## OpenID Connect and Google OAuth SSO

👍kanban supports OpenID Connect (OIDC) identity providers including Google Workspace, Microsoft Entra ID (Azure AD), Okta, Keycloak, and Authentik.

![OIDC Verified Claim Linked](images/slice1-oidc-verified-claim-linked.png)

### Step-by-Step Guide: Configuring Google and Keycloak OIDC

1. **Register OAuth Client:** In Google Cloud Console or Keycloak Admin Console, create an OAuth 2.0 Web Application client and set Authorized Redirect URI to `https://your-domain.example.com/api/v1/auth/oidc/{slug}/callback` (e.g., `https://kanban.corp.example.com/api/v1/auth/oidc/google/callback`).
2. **Open Auth Studio:** Navigate to `/admin/auth`, click **Add Authentication Card**, and select **OpenID Connect (OIDC)** or **Google Workspace**.
3. **Configure Core Parameters:** Enter a lowercase ASCII identifier in **Card Slug** (e.g., `google` or `keycloak-corp`), user-facing label in **Display Name** (e.g., `Google Workspace SSO`), and discovery endpoint in **Issuer URL** (e.g., `https://accounts.google.com`).
4. **Enter Credentials or Import JSON:** Input **Client ID** and **Client Secret** (AES-256-GCM encrypted), or click **Import Google OAuth JSON** in the drawer to upload downloaded client secret JSON directly.
5. **Enforce Verified Claims and Domain Allowlist:** Specify requested scopes in **Scopes** (comma-separated in the drawer UI, e.g., `openid, email, profile`, transmitted as `list[str]` in the API). The backend strictly enforces `email_verified: true` (rejecting unverified claims with HTTP 403 `EMAIL_NOT_VERIFIED`). Configure corporate domains in **Allowed Email Domains** (e.g., `corp.example.com`).
6. **Test Handshake and Enable:** Click **Test Handshake** to verify discovery document retrieval and endpoint reachability. Save the card and toggle **Enabled**.

---

## WebAuthn Passkeys and TOTP Enrollment

WebAuthn Passkeys offer cryptographic, phishing-resistant authentication backed by hardware security chips (Apple Secure Enclave, Google Titan, YubiKey).

![Passkey WebAuthn Registered Successfully](images/slice1-passkey-webauthn-registered.png)

### Step-by-Step Guide: Enrolling Passkeys and TOTP

1. **Open Personal Settings:** Navigate to `/settings/profile` and select the **Security** tab.
2. **Enroll Hardware Passkey:** Click **Register Passkey / Security Key** and complete platform biometrics or FIDO2 YubiKey touch. Relying Party parameters (`rp.name = "👍kanban"`, strict ASCII FQDN `rp.id`) protect against phishing. Assign a recognizable label (e.g., `MacBook Pro Touch ID` or `Backup YubiKey 5C`).
3. **Enroll Authenticator App (TOTP):** Click **Enroll Authenticator App**, scan the rendered QR code with your authenticator application or copy the base32 secret key, and enter the current 6-digit verification code to confirm setup.
4. **Store Break-Glass Recovery Codes:** Upon confirming MFA, the platform displays 10 single-use backup recovery codes. Store these codes in an encrypted password manager or secure physical safe. If your hardware key or phone is lost, recovery codes allow emergency account access.
5. **Emergency Account Recovery:** In the event that your primary and second factors are lost, enter a single-use recovery code at the MFA prompt to restore account access and immediately regenerate your recovery set.

---

## Password Security

For users authenticating via the Local Admin card or local credentials:
- **Minimum Entropy Standards:** Passwords must be at least 12 characters in length (14 characters for Server Administrators).
- **Cryptographic Hashing:** Passwords are never stored in cleartext. Credentials are hashed using state-of-the-art Argon2id with memory cost 65536 KiB, time cost 3 iterations, and parallelism 4.
- **Break-Glass Emergency Access:** In the event that all external identity providers are unreachable, the local administrator card ensures immediate platform recovery.
