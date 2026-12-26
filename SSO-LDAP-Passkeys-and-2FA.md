# Single Sign-On (SSO), Active Directory / LDAP, Passkeys, and 2FA

Zero SSO tax: Google Workspace, Okta, Microsoft Entra ID, Keycloak, Active Directory / LDAPS group sync, hardware Passkeys (YubiKey, Touch ID, Windows Hello), and TOTP 2FA are all included free under Apache-2.0. Configure, reorder, and test every login provider from one screen, backed by automatic admin lockout protection and 15-minute step-up verification that preserves unsaved form edits.

---

## Supported Login and 2FA Methods

Rather than locking your team into a single identity vendor, 👍kanban lets administrators combine multiple login providers on one clean `/login` screen:

- **OAuth 2.0 / OpenID Connect (OIDC):** Enterprise SSO for Google Workspace, Okta, Microsoft Entra ID, Keycloak, Authentik, GitHub, and GitLab.
- **Active Directory / OpenLDAP (`LDAPS` / `StartTLS`):** Encrypted directory authentication with custom CA certificates, SPKI public-key pinning, and nested group role sync.
- **WebAuthn / Passkeys:** Phishing-resistant hardware keys (YubiKey, Titan) and platform biometrics (Touch ID, Face ID, Windows Hello) with Relying Party display name `👍kanban`.
- **Authenticator App (`TOTP`):** Standard 6-digit RFC 6238 two-factor codes plus 10 single-use backup recovery codes.
- **Local Admin (Break-Glass):** Argon2id-hashed local administrator accounts for initial setup and emergency recovery if external IdPs go offline.

![Multi-Card Login Screen with Passkey, Google Workspace, Active Directory, and Local Admin](images/02-multi-card-login.png)

```mermaid
flowchart TD
    Login["/login Surface (Ordered Provider Cards)"] --> Cards["Cards Sorted by sort_rank"]
    Cards --> C1["Local Admin (Argon2id)"]
    Cards --> C2["OAuth2 / OIDC (Enterprise SSO)"]
    Cards --> C3["LDAPS / StartTLS (Active Directory)"]
    Cards --> C4["WebAuthn Passkeys (FIDO2 / Biometrics)"]

    C1 --> Verify["Verify Credentials"]
    C2 --> Verify
    C3 --> Verify
    C4 --> Verify

    Verify --> MFA{"MFA Required?"}
    MFA -->|Yes| TOTP["TOTP / Passkey / Recovery Code"]
    MFA -->|No| Session["AAL1 Session Issued"]
    TOTP --> AAL2["AAL2 Admin-Capable Session"]
```

From **Administration -> Auth Cards** (`/admin/auth`), administrators manage authentication cards on the **Auth Provider Cards** tab and inspect or provision Users, Groups, and Agent principals on the **Users & Permissions** tab.

![Authentication Studio Managing OIDC, LDAPS, and Local Admin Cards](images/03-admin-auth-studio.png)

![Users and Permissions Principal Management Tabs for Users, Groups, and Agents](images/68-admin-browser-qa.png)

---

## First-Boot Setup Wizard

On a fresh install, 👍kanban boots into a locked provisioning state until you claim the initial Server Administrator account.

![First-Boot Setup Wizard](images/01-first-boot-setup.png)

### Bootstrap Security Invariants

1. **Single-Use Setup Token (`kb_setup_*`):** On first boot, the container writes a one-time setup token strictly to `/run/kanban/setup_token` (redacted from container logs as `[REDACTED:SETUP_TOKEN]`). Retrieve it with `docker exec thumbs-up-kanban cat /run/kanban/setup_token` and open `/setup?token=<TOKEN>`.
2. **Pre-Session CSRF Protection:** Setup requests verify a double-submit CSRF cookie (`__Host-kb_csrf` over HTTPS, `kb_csrf` on local HTTP) so other processes on the network cannot hijack onboarding.
3. **Atomic Initial Setup:** Submitting the wizard creates the initial `SERVER_ADMIN` account, provisions your first workspace and project, and permanently invalidates the setup token.

---

## Multi-Card Login Experience

The `/login` screen presents enabled providers as discrete cards in the exact order set by the administrator.

![Multi-Card Login Experience in Desktop Light Mode](images/slice1-desktop-1440x900-light.png)

### Key Features of Multi-Card Login

- **Custom Card Order (`sort_rank`):** Drag cards in `/admin/auth` to place your primary SSO provider at the top while keeping fallback local admin login tucked cleanly below.
- **No Silent Email Auto-Merge:** Many SaaS tools automatically merge external logins whenever email addresses match, opening an account-takeover path if an external provider skips verification. 👍kanban never auto-merges accounts by email alone; linking an external provider to an existing account requires explicit user authorization with verified credentials.
- **Passkey-First Sign-In:** Users with an enrolled Passkey can click **Sign in with Passkey** to log in with one touch, without typing a username or password.

---

## Admin Authentication Studio

Server Administrators configure login providers, reorder cards, and run live connection checks at `/admin/auth`. Every action in this studio requires an active 15-minute 2FA admin session (AAL2).

![Admin Authentication Studio in Desktop Dark Mode](images/slice1-desktop-1440x900-dark.png)

### Studio Controls and Capabilities

- **Instant Enable / Disable:** Turn any login card on or off without losing its saved settings.
- **Drag-and-Drop Card Order:** Reorder cards on `/login` in real time.
- **Write-Only Secrets:** OIDC client secrets and LDAP bind passwords are write-only; once saved, neither browsers nor admin APIs can read them back in plaintext.
- **Live Handshake Tests (`Test Handshake`):**
  - **Unsaved Drawer Settings:** `POST /api/v1/admin/auth-cards/test-handshake` tests TLS negotiation, OIDC discovery, or LDAP bind credentials before saving.
  - **Saved Cards:** `POST /api/v1/admin/auth-cards/{card_ref}/test-handshake` probes an existing card against your live directory or IdP without touching active sessions.

### Envelope Encryption (`MASTER_KEK`)

Every provider secret stored in PostgreSQL is protected with envelope encryption:
- Each secret is encrypted with a unique AES-256-GCM data encryption key (DEK).
- The DEK is encrypted under the platform's root Master Key Encryption Key (`MASTER_KEK`), stored in `/var/lib/kanban/data/secrets/keyring.json` or injected via Docker secret.

---

## OpenID Connect and Google OAuth SSO

Connect Google Workspace, Okta, Microsoft Entra ID, Keycloak, Authentik, or any OpenID Connect provider with built-in verified-claim enforcement.

![Connected OIDC Account Linked to User Profile](images/slice1-oidc-verified-claim-linked.png)

### Step-by-Step Guide: Configuring Google and Keycloak OIDC

1. **Register Your OAuth Client:** In Google Cloud Console, Okta, Entra ID, or Keycloak, create a Web Application client and add the callback URL `https://<your-domain>/api/v1/auth/oidc/<slug>/callback` (for example, `https://kanban.corp.example.com/api/v1/auth/oidc/google/callback`).
2. **Add an OIDC Card:** Open `/admin/auth`, click **+ Add auth card**, and choose **OpenID Connect (OIDC)** or **Google Workspace**.
3. **Enter Provider Details:**
   - **Card Slug:** Lowercase ASCII identifier used in the callback path (e.g., `google` or `okta-corp`).
   - **Display Name:** Label shown on the login button (e.g., `Sign in with Google Workspace`).
   - **Issuer URL:** Discovery base URL (e.g., `https://accounts.google.com` or `https://keycloak.corp.example.com/realms/main`).
4. **Add Credentials (or Import Google JSON):** Enter **Client ID** and **Client Secret**, or click **Import Google OAuth JSON** to upload the JSON file downloaded from Google Cloud Console.
5. **Enforce Domain Allowlists & Verified Emails:** Set **Scopes** (comma-separated in the drawer, e.g., `openid, email, profile`). 👍kanban strictly checks `email_verified: true` (rejecting unverified claims with HTTP 403 `EMAIL_NOT_VERIFIED`) and enforces any **Allowed Email Domains** you list.
6. **Test and Save:** Click **Test Handshake** to verify OIDC discovery and JWKS reachability, then save and toggle the card on.

---

## Active Directory and LDAPS Integration

Connect directly to Microsoft Active Directory or OpenLDAP over encrypted `ldaps://` (port 636) or `ldap://` with `StartTLS` (port 389). Unencrypted plaintext LDAP is blocked automatically.

![Active Directory LDAPS Draft Handshake Test Succeeding in Auth Studio](images/slice1-ldap-test-draft-success.png)

### Step-by-Step Guide: Connecting Active Directory

1. **Open the Auth Card Drawer:** Navigate to `/admin/auth`, click **+ Add auth card**, and select **LDAP / Active Directory**.
2. **Set the Directory Server URL:** Enter `ldaps://ad.corp.local:636` (or `ldap://ad.corp.local:389` with **StartTLS** enabled). Under **Optional & Advanced Settings**, upload your internal root **CA Certificate** (`ca_cert_pem`) if using private enterprise PKI. To pin exact public keys (`spki_sha256_pins`, up to 4 SHA-256 hex digests), configure pins via the admin REST API.
3. **Enter Service Account Credentials:** Provide a read-only **Bind DN** (`service_bind_dn`, e.g., `CN=KanbanService,OU=ServiceAccounts,DC=corp,DC=example,DC=com`) and **Bind DN Password** (stored write-only via AES-256-GCM envelope encryption).
4. **Configure User Lookup:** Enter **Base DN** (`base_dn`, e.g., `OU=Users,DC=corp,DC=example,DC=com`) and **User Search Filter** (default `(&(objectClass=person)(uid={username}))`; Active Directory preset `(&(objectCategory=person)(sAMAccountName={username}))`), plus attribute mappings (`subject_attribute`: `objectGUID` for AD or `entryUUID` for OpenLDAP; `email_attribute`: `mail`; `display_name_attribute`: `displayName` or `cn`).
5. **Map AD Security Groups:** Set **Access Mode** (`any_user` or `group_restricted`), confirm **Member Of Attribute** (`memberOf`), and map group DNs in `group_dn_map` to 👍kanban roles (`SERVER_ADMIN`, `WORKSPACE_ADMIN`, `PROJECT_ADMIN`, `WORKSPACE_MEMBER`). In `group_restricted` mode, populate **User Groups** and **Admin Groups** allowlists.
6. **Verify Before Saving:** Click **Test Handshake** (`POST /api/v1/admin/auth-cards/test-handshake`) to confirm TLS negotiation and bind credentials succeed, then click **Save Changes**.

---

## WebAuthn Passkeys and TOTP Enrollment

Protect accounts against credential stuffing and phishing with hardware security keys (YubiKey, Titan), platform biometrics (Touch ID, Face ID, Windows Hello), and mobile authenticator apps.

![Registered YubiKey Passkey and Two-Factor Authentication Controls in Personal Settings](images/slice1-passkey-webauthn-registered.png)

### Step-by-Step Guide: Enrolling Passkeys and TOTP

1. Open **Personal Settings** (`/settings/profile`) and scroll to **Passkeys & Security Keys** and **Two-Factor Authentication (2FA)**.
2. **Add a Passkey or Security Key:** Click **+ Add Passkey** (for Touch ID / Windows Hello / device passkeys) or **+ Add FIDO2 Security Key** (for USB/NFC hardware keys). Give the key a recognizable name (`MacBook Pro Touch ID`, `YubiKey 5C NFC`). Once added, use **Test Key**, **Rename**, or **Remove** directly from the table.
3. **Add an Authenticator App (TOTP):** Enroll an RFC 6238 authenticator app (1Password, Bitwarden, Google Authenticator, Aegis) by scanning the QR code and entering the current 6-digit code.
4. **Save Your 10 One-Time Recovery Codes:** Immediately copy or store the 10 generated recovery codes in your password manager. Each code works once if you ever lose your phone or security key.

![One-Time MFA Recovery Codes Modal](images/34-mfa-recovery-codes.png)

---

## MFA Enrollment

Multi-factor authentication is available to all users and mandatory for Server Administrators before opening any `/admin/*` configuration studio:

- **TOTP Endpoints:**
  - `POST /api/v1/auth/mfa/totp/enroll` generates the base32 secret and QR URI.
  - `POST /api/v1/auth/mfa/totp/confirm` verifies the initial 6-digit code and activates TOTP.
  - `POST /api/v1/auth/mfa/verify` validates 6-digit codes during sign-in or admin step-up.
- **WebAuthn Passkeys:** Registered via `navigator.credentials.create` using Relying Party display name `rp.name = "👍kanban"` and strict ASCII FQDN `rp.id`.
- **Break-Glass Recovery Codes:** Ten single-use codes (`RECOVERY_CODE_COUNT = 10`) stored as salted one-way hashes. Regenerate them anytime via `POST /api/v1/auth/mfa/recovery/regenerate` (which invalidates all previous unused codes).

![Two-Factor Recovery Codes Confirmation Dialog](images/slice1-totp-recovery-codes.png)

---

## Lockout Prevention

Disabling your local admin password before verifying SSO can lock everyone out of a platform. 👍kanban enforces automatic multi-layer lockout protection (`LOCKOUT_PREVENTED`, HTTP `409 Conflict`):

- **Sole Admin Card Protection:** You can never disable or delete the last remaining active administrator login card.
- **15-Minute Verified External Admin Login (`handshake_probe_15m`):** Before disabling or deleting the `LOCAL_ADMIN` card, an external SSO or LDAP card must have an active `SERVER_ADMIN` mapping **and** have completed an interactive `SERVER_ADMIN` login within the past 15 minutes (`HANDSHAKE_PROBE_MAX_AGE_SECONDS = 900`). Running **Test Handshake** in the drawer checks network connectivity only and never bypasses this requirement.

```mermaid
sequenceDiagram
    autonumber
    actor Admin as Server Administrator
    participant UI as Auth Studio (/admin/auth)
    participant API as /api/v1/admin/auth-cards
    participant DB as PostgreSQL (kb_auth)

    Admin->>UI: Disable Local Admin card
    UI->>API: PATCH /api/v1/admin/auth-cards/{id} (is_enabled false)
    API->>DB: Check remaining active admin cards
    alt No other active admin cards
        DB-->>API: 0 active admin cards remain
        API-->>UI: 409 Conflict (LOCKOUT_PREVENTED)
        UI-->>Admin: Blocked: Cannot disable sole remaining admin card
    else External card active but no interactive login within 15m
        API-->>UI: 409 Conflict (LOCKOUT_PREVENTED handshake_probe_15m)
        UI-->>Admin: Blocked: Interactive external SERVER_ADMIN login required within 15m
    else External SERVER_ADMIN interactive login verified within 15m
        API->>DB: UPDATE auth_provider_cards SET is_enabled = false
        DB-->>API: 200 OK
        API-->>UI: Local Admin card disabled
    end
```

---

## AAL2 Step-Up

All administrative routes (`/api/v1/admin/*`) require Authenticator Assurance Level 2 (`Depends(require_admin_aal2)`), valid for a 15-minute (900-second) sliding window. Look for the green `Sudo 14:52 | Lock` indicator in the admin header to see remaining time or click **Lock** (`POST /api/v1/auth/aal2/drop`) to step down immediately.

![Admin Verification Required AAL2 Step-Up Modal Preserving Edits](images/slice1-websudo-replay-active.png)

### WebSudo Replay Architecture

If your 15-minute AAL2 window expires while you are editing an LDAP card, workflow hook, or role matrix, you do not lose your unsaved changes:
1. Submitting the form receives HTTP `403 AAL2_REQUIRED`.
2. The UI queues the pending request in memory and opens the **Admin Verification Required (AAL2)** dialog right over your open drawer.
3. Verify with your **Passkey** or **Authenticator code**.
4. The frontend automatically replays the queued request with the fresh AAL2 session, keeping every unsaved field intact.

---

## Password Security

For accounts using local passwords or break-glass `LOCAL_ADMIN` access:
- **Minimum Length:** 12 characters for standard users; 14 characters for Server Administrators.
- **Argon2id + Server Pepper:** Passwords are salted and hashed with Argon2id (65,536 KiB memory, 3 iterations, parallelism 4) combined with `KB_AUTH_PEPPER`.
- **Break-Glass Access:** Keeping Local Admin enabled behind a strong 14+ character password plus Passkey/TOTP ensures administrators can always recover the instance even if upstream SSO is down.

---

## WebAuthn Multi-Origin `rp_id`

When an instance serves multiple domains (`KB_PUBLIC_ORIGIN` plus `KB_EXTRA_PUBLIC_ORIGINS` or Admin-Authorized Extra Public Origins in `/admin/auth?tab=passkey-policy` and `/admin/diagnostics`), WebAuthn enforces strict per-domain Relying Party (`rp_id`) rules:

1. **Allow vs. Deny Multi-Origin Policy:**
   - **Deny (Default without `KB_EXTRA_PUBLIC_ORIGINS`):** Only `KB_PUBLIC_ORIGIN` is permitted for WebAuthn registration and login; requests from unlisted hosts return HTTP `403 WEBAUTHN_ORIGIN_NOT_ALLOWED`.
   - **Allow:** Explicitly configured `KB_EXTRA_PUBLIC_ORIGINS` and Admin-Authorized `https://` FQDNs derive their own canonical ASCII `rp_id` (or share a configured parent `KB_WEBAUTHN_RP_ID` suffix) and update CSRF, OIDC, WebSocket, and CSP `connect-src` rules together.
2. **Per-Domain Passkey Binding:** Browsers bind passkeys to the `rp_id` where they were enrolled. Keys registered on a primary domain display `(this domain)` there and `(other domain)` when viewed from a secondary domain in `/settings/profile`.
3. **Cross-Domain AAL2 Elevation:** Enrolling a new passkey on a second domain when you already have MFA requires an AAL2 step-up via TOTP or recovery code (`403 AAL2_REQUIRED`) before binding the new domain's passkey.
4. **Hardened Proxy Origin Checks:** `X-Forwarded-Proto` and `X-Forwarded-Host` are trusted only from `KB_TRUSTED_PROXIES`; raw IP addresses, wildcards, and non-localhost `http://` origins are rejected with `WEBAUTHN_ORIGIN_NOT_ALLOWED`.

### Responsive Auth Studio Views

![Admin Authentication Studio Tablet Landscape](images/slice1-desktop-1024x768.png)
![Admin Authentication Studio Tablet Portrait](images/slice1-tablet-portrait-768x1024.png)
![Admin Authentication Studio Mobile Portrait](images/slice1-mobile-portrait-390x844.png)
