# aap_saml_authentication

An Ansible role that configures **SAML 2.0 single sign-on** for **Red Hat Ansible
Automation Platform (AAP) 2.5+** through the **platform gateway**. It works with
Okta, Microsoft Entra ID, Keycloak, ADFS and any other SAML 2.0 identity provider.

Starting with AAP 2.5, authentication lives in the platform gateway, not in
automation controller. The role uses the certified `ansible.platform` collection:

| Collection         | Module              | Used for                                         |
|--------------------|---------------------|--------------------------------------------------|
| `ansible.platform` | `authenticator`     | The SAML authenticator itself                    |
| `ansible.platform` | `authenticator_map` | IdP group/attribute → AAP access and RBAC        |
| `ansible.platform` | `organization`, `team` | (optional) create orgs/teams referenced by maps |
| `community.crypto` | `openssl_*`, `x509_certificate` | (optional) generate the SP keypair   |

```text
 Git (config as code) ──► this role ──► ansible.platform ──► Gateway REST API
                                                              │
                                     AAP 2.5+ platform gateway ▼
                                     ├── SAML authenticator
                                     └── Authenticator maps (allow / superuser / org / team / role)
                                                              ▲
                                                   SAML 2.0   │
                          Identity provider: Okta · Entra ID · Keycloak · ADFS · generic
```

## What it automates

- Creates and updates the SAML authenticator. It is created **disabled** by default.
- Generates a self-signed SP certificate and private key (optional), or uses one you supply.
- Imports the IdP signing certificate.
- Configures the SP/IdP entity IDs, the IdP login URL and the user attribute mappings, using presets per IdP.
- Maps IdP groups to AAP organizations, teams and RBAC roles, plus *allowed groups* and *superuser groups* shortcuts.
- Optionally creates the organizations and teams those maps reference.
- Enables or disables SAML authentication.
- Reads back the generated **ACS URL** and **SP metadata XML** so you can register AAP with the IdP.
- Removes the authenticator (`aap_saml_state: absent`).

The role never touches the local database authenticator, so administrators always
keep a break-glass local login.

## Requirements

- AAP **2.5 or later** with the platform gateway. Live-tested on AAP 2.7; field names were checked against the AAP 2.7
  sources (`django-ansible-base` SAML plugin, `ansible.platform` modules).
- ansible-core **2.16+**.
- Collections in [`requirements.yml`](requirements.yml): `ansible.platform` (certified, from
  Automation Hub or a private automation hub), plus `community.crypto` if you want the role to generate the SP keypair.
- A gateway account (or OAuth token) with platform administrator rights.
- If you use `aap_saml_sp_generate_cert`: the Python `cryptography` library on the control node.

## Installation

```bash
ansible-galaxy role install git+https://github.com/mlowcher61/aap_saml_authentication.git
ansible-galaxy collection install -r requirements.yml
```

In an AAP project (configuration as code), reference the role in `roles/requirements.yml`:

```yaml
---
roles:
  - name: aap_saml_authentication
    src: https://github.com/mlowcher61/aap_saml_authentication.git
    scm: git
    version: main
collections:
  - name: ansible.platform
  - name: community.crypto
```

## Quick start: the three-phase workflow

SAML needs both sides to know about each other. AAP only generates the ACS URL
after the authenticator exists, so the role works in phases:

**1. Create the authenticator disabled and collect the SP details**

```yaml
# saml.yml
- name: Configure SAML authentication on AAP
  hosts: localhost
  connection: local
  gather_facts: false
  roles:
    - role: aap_saml_authentication
      vars:
        aap_saml_authenticator_name: Corporate Okta SAML
        aap_saml_idp_type: okta
        aap_saml_idp_url: https://example.okta.com/app/APP_NAME/APP_ID/sso/saml
        aap_saml_idp_entity_id: http://www.okta.com/APP_ID
        aap_saml_idp_cert_file: certs/okta-idp-cert.pem
        aap_saml_sp_generate_cert: true          # or supply aap_saml_sp_cert / aap_saml_sp_private_key
        aap_saml_contact_email: automation@example.com
        aap_saml_sp_metadata_dest: "{{ playbook_dir }}/aap-sp-metadata.xml"
```

```bash
ansible-playbook saml.yml -e @vault.yml --ask-vault-pass
```

The role prints the **SP Entity ID**, the **ACS URL** (for example
`https://aap.example.com/api/gateway/social/complete/<slug>/`), the SP metadata
URL and, if `aap_saml_sp_metadata_dest` is set, writes the metadata XML to that path.

**2. Configure the IdP application** with the SP Entity ID and ACS URL (or upload
the metadata XML), add the attribute statements from the
[identity provider setup](#identity-provider-setup) table, and assign users/groups.

**3. Enable SAML**

```bash
ansible-playbook saml.yml -e @vault.yml --ask-vault-pass -e aap_saml_enabled=true
```

Test the login in a private browser window while keeping a local admin session open.

Ready-made variable files are in [`examples/vars`](examples/vars) (`okta.yml`,
`entra_id.yml`, `keycloak.yml`, `adfs.yml`, `authenticator_maps.yml`,
`vault.yml.example`) and playbooks in [`examples/`](examples).

## Connection variables

The role reads the same variables and environment variables as the rest of the
AAP config-as-code ecosystem, so it drops into an existing repository:

| Role variable             | Falls back to                                                              |
|---------------------------|-----------------------------------------------------------------------------|
| `aap_saml_hostname`       | `aap_hostname` → `AAP_HOSTNAME` / `GATEWAY_HOSTNAME` / `CONTROLLER_HOST`     |
| `aap_saml_token`          | `aap_token` → `AAP_TOKEN` / `GATEWAY_API_TOKEN` / `CONTROLLER_OAUTH_TOKEN`   |
| `aap_saml_username`       | `aap_username` → `AAP_USERNAME` / `GATEWAY_USERNAME` / `CONTROLLER_USERNAME` |
| `aap_saml_password`       | `aap_password` → `AAP_PASSWORD` / `GATEWAY_PASSWORD` / `CONTROLLER_PASSWORD` |
| `aap_saml_validate_certs` | `aap_validate_certs` → `AAP_VALIDATE_CERTS` / `GATEWAY_VERIFY_SSL` / `CONTROLLER_VERIFY_SSL` → `true` |

A token is preferred. If no token is set, username and password are used.

When the role runs from an **AAP job template**, attach the built-in *Red Hat
Ansible Automation Platform* credential. It injects the `CONTROLLER_*` variables
above, so you don't need any connection variables.

## Role variables

All variables are validated by [`meta/argument_specs.yml`](meta/argument_specs.yml)
and documented in [`defaults/main.yml`](defaults/main.yml). The most important ones:

### Behaviour and authenticator

| Variable | Default | Description |
|---|---|---|
| `aap_saml_state` | `present` | `present` or `absent`. `absent` deletes the authenticator, and the gateway deletes its maps with it. |
| `aap_saml_authenticator_name` | `SAML` | Authenticator name. It is also the label on the AAP login button. |
| `aap_saml_authenticator_slug` | `""` | Immutable slug and part of the ACS URL. Auto-generated if empty; pin it for a predictable ACS URL. |
| `aap_saml_enabled` | `false` | Enable SAML login. Leave it `false` until the IdP side is done. |
| `aap_saml_create_objects` | `true` | Let SAML logins create users, organizations and teams. |
| `aap_saml_remove_users` | `false` | Remove users from previously assigned teams/organizations on login. |
| `aap_saml_force_update` | `false` | Push the authenticator even when no drift is detected (see [Idempotency](#idempotency)). |
| `aap_saml_no_log` | `true` | Hide the SP private key and credentials in output. |

### Identity provider

| Variable | Default | Description |
|---|---|---|
| `aap_saml_idp_type` | `generic` | `generic`, `okta`, `entra_id`, `keycloak` or `adfs`. Selects the attribute-name preset. |
| `aap_saml_idp_url` | — | IdP SSO (login) URL. **Required.** |
| `aap_saml_idp_entity_id` | — | IdP entity ID / issuer. **Required.** |
| `aap_saml_idp_cert` / `aap_saml_idp_cert_file` | — | IdP signing certificate (PEM content or control-node path). **One is required.** |
| `aap_saml_attr_username`, `_email`, `_first_name`, `_last_name`, `_user_permanent_id`, `_groups` | preset | Override individual assertion attribute names. |

### Service provider (AAP)

| Variable | Default | Description |
|---|---|---|
| `aap_saml_sp_entity_id` | gateway URL | SP entity ID (audience). |
| `aap_saml_sp_cert` / `aap_saml_sp_cert_file` | — | SP certificate (PEM content or path). |
| `aap_saml_sp_private_key` / `aap_saml_sp_private_key_file` | — | SP private key (PEM content or path). **Keep it in Vault.** |
| `aap_saml_sp_generate_cert` | `false` | Generate a self-signed keypair in `aap_saml_sp_cert_dir` if none is supplied. |
| `aap_saml_sp_cert_dir` | `{{ playbook_dir }}/saml_sp_certs` | Where generated keys live. Existing files are reused. |
| `aap_saml_sp_cert_valid_days` / `aap_saml_sp_key_size` | `3650` / `4096` | Settings for the generated certificate. |
| `aap_saml_contact_email` | — | Technical/support contact email published in SP metadata. **Required.** |
| `aap_saml_contact_name` | `AAP Administrators` | Contact name. Override `aap_saml_technical_contact` / `aap_saml_support_contact` for full control. |
| `aap_saml_org_info` | derived | SP organization info (`en-US: {url, name, displayname}`). |
| `aap_saml_security_config` | `{}` | python-saml security settings (`wantAssertionsSigned`, `authnRequestsSigned`, …). |
| `aap_saml_sp_extra` | `{requestedAuthnContext: false}` | Extra python-saml SP settings. |
| `aap_saml_extra_data` | `[]` | IdP attributes to store as user extra data. |
| `aap_saml_callback_url` | `""` | Override the ACS URL, for example behind a load balancer with a different public name. |
| `aap_saml_configuration_overrides` | `{}` | Escape hatch, recursively merged over the generated configuration. |

### Authenticator maps

| Variable | Default | Description |
|---|---|---|
| `aap_saml_allowed_groups` | `[]` | Only members of these groups may log in through SAML. An empty list removes the map. |
| `aap_saml_superuser_groups` | `[]` | Members of these groups become platform superusers. An empty list removes the map. |
| `aap_saml_authenticator_maps` | `[]` | Organization, team and role maps (see below). |
| `aap_saml_map_revoke_default` | `true` | Default `revoke` for maps that don't set it. |
| `aap_saml_manage_organizations_and_teams` | `false` | Create the organizations/teams referenced by maps if they are missing. |

### Output

| Variable | Default | Description |
|---|---|---|
| `aap_saml_retrieve_sp_info` | `true` | Read back the ACS URL and SP metadata and print next steps. |
| `aap_saml_sp_metadata_dest` | `""` | Write the SP metadata XML to this control-node path. |

After a run the role sets these facts: `aap_saml_acs_url`, `aap_saml_sp_metadata_url`,
`aap_saml_sp_metadata`, `aap_saml_authenticator_id` and `aap_saml_authenticator_slug_actual`.

## Mapping IdP groups to AAP access

```yaml
aap_saml_allowed_groups: [AAP-Users, AAP-Platform-Admins]
aap_saml_superuser_groups: [AAP-Platform-Admins]
aap_saml_manage_organizations_and_teams: true

aap_saml_authenticator_maps:
  - name: Infrastructure Members
    map_type: organization
    organization: Infrastructure
    groups: [AAP-Linux-Admins, AAP-Windows-Admins]   # role defaults to "Organization Member"

  - name: Linux Administrators
    map_type: team
    organization: Infrastructure
    team: Linux
    role: Team Admin                                 # defaults to "Team Member"
    groups: [AAP-Linux-Admins]                       # shorthand for triggers.groups.has_or

  - name: Security Operations
    map_type: team
    organization: Security
    team: Security Operations
    triggers:                                        # full trigger syntax
      attributes:
        join_condition: or
        department:
          equals: SecOps
```

- **`map_type`** is one of `allow`, `is_superuser`, `team`, `organization` or `role`.
  `role` maps take any RBAC role definition together with `organization` and/or `team`.
- **`groups`** is shorthand for `triggers: {groups: {has_or: [...]}}`. For other trigger
  types (`has_and`, `has_not`, `attributes`, `always`, `never`), use `triggers` directly.
- **`revoke: true`** (the default here) takes the permission away when a user no longer
  matches. On an `allow` map it **denies login** to anyone who doesn't match.
- **`order`**: lower numbers run first. The built-in allowed-groups and superusers maps use
  `0` and `1`. When several `allow` maps match, the last one wins.
- Set **`state: absent`** on a map to remove it while keeping the authenticator.

## Identity provider setup

The `aap_saml_idp_type` preset sets the attribute names AAP expects. Configure the
IdP to send them, or override any `aap_saml_attr_*` variable.

| Attribute | `okta` | `keycloak` | `entra_id` | `adfs` | `generic` |
|---|---|---|---|---|---|
| username | `username` (user.login) | `username` | `…/claims/name` | `…/claims/upn` | `username` |
| email | `email` | `email` | `…/claims/emailaddress` | `…/claims/emailaddress` | `email` |
| first name | `firstName` | `firstName` | `…/claims/givenname` | `…/claims/givenname` | `firstName` |
| last name | `lastName` | `lastName` | `…/claims/surname` | `…/claims/surname` | `lastName` |
| permanent ID | `userId` (user.id) | `name_id` | `…/identity/claims/objectidentifier` | `name_id` | `name_id` |
| groups | `groups` | `groups` | `…/claims/groups` | `http://schemas.xmlsoap.org/claims/Group` | `groups` |

`name_id` means the SAML NameID. The permanent ID must never be reassigned to a
different person.

- **Okta**: set *Single sign-on URL* to the ACS URL and *Audience URI* to the SP Entity ID.
  Add attribute statements `username`, `email`, `firstName`, `lastName` and `userId`
  (= `user.id`), and a group attribute statement `groups` with a filter (for example
  *Starts with* `AAP-`). From the app's *View SAML setup instructions*, the *IdP SSO URL*
  goes in `aap_saml_idp_url`, the *IdP Issuer* in `aap_saml_idp_entity_id`, and the
  certificate in `aap_saml_idp_cert`.
- **Microsoft Entra ID**: set *Identifier (Entity ID)* to the SP Entity ID and *Reply URL*
  to the ACS URL. Add a group claim. By default Entra sends group **object IDs**, so
  triggers must use those IDs unless you emit `sAMAccountName` for synced groups. The
  login URL is `https://login.microsoftonline.com/<tenant>/saml2` and the entity ID is
  `https://sts.windows.net/<tenant>/`. Download the *Certificate (Base64)*.
- **Keycloak**: create a SAML client whose *Client ID* is the SP Entity ID. Set the ACS URL
  as a valid redirect URI and as the *Assertion Consumer Service POST Binding URL*. Set
  *Name ID format* to `persistent`. Add *User Property* mappers (`username`, `email`,
  `firstName`, `lastName`) and a *Group list* mapper `groups` with *Full group path* off.
  The login URL is `https://<keycloak>/realms/<realm>/protocol/saml`.
- **ADFS**: create a relying party trust from the SP metadata XML, or enter the SP Entity ID
  and ACS URL by hand. Issue UPN, E-Mail-Addresses, Given-Name, Surname and Token-Groups
  (unqualified names) claims, plus a NameID transform rule. The login URL is
  `https://<adfs>/adfs/ls/`.

## Running from AAP

1. Create a project that points at your config-as-code repository, with this role in
   `roles/requirements.yml`.
2. Use an execution environment that includes `ansible.platform` (and `community.crypto`
   if you generate keys), such as the supported *ee-supported* image.
3. Create a job template with the playbook. Attach a *Red Hat Ansible Automation Platform*
   credential (gateway URL plus token or user) and a *Vault* credential for the SP key.
4. Optionally add a survey or extra var for `aap_saml_enabled`, and chain the template into
   a workflow that configures newly deployed AAP environments.

Files written inside an execution environment don't persist. Generate the SP keypair
once on a workstation (or in a first run that you capture), then store it in Vault
and pass it with `aap_saml_sp_cert` / `aap_saml_sp_private_key`.

## Idempotency

`ansible.platform.authenticator` compares the whole `configuration` dict, and the
gateway always returns `SP_PRIVATE_KEY` as `$encrypted$` (plus a generated
`CALLBACK_URL`). On its own, the module would therefore report a change on every
run. To avoid that, the role reads the authenticator first and compares every field
except those two, and only calls the module when something is different. This is
safe because the gateway rejects an SP certificate that doesn't match the key, so
rotating the key always changes the certificate too. Set `aap_saml_force_update: true`
to push regardless.

## Removing SAML

```bash
ansible-playbook examples/remove_saml.yml -e aap_saml_authenticator_name="Corporate Okta SAML"
```

This deletes the authenticator and its maps. Users created through SAML, and
organizations and teams, are left in place.

## Testing

```bash
# Lint (ansible-lint production profile)
ANSIBLE_ROLES_PATH=.. ansible-lint

# Offline test: input validation, SP keypair generation, config building and drift
# detection, without a gateway
ANSIBLE_ROLES_PATH=.. ansible-playbook tests/test_offline.yml \
  --tags aap_saml_preflight,aap_saml_certificates,aap_saml_build,test
```

### Live integration test

[`tests/test_live.yml`](tests/test_live.yml) runs the role against a real gateway.
It never enables SAML and always cleans up after itself. The test:

1. Creates a **disabled** authenticator `zz-aap-saml-role-test` that points at a stand-in IdP,
   along with 4 maps and a test team in `Default`.
2. Checks the ACS URL, the SP metadata URL and the SP metadata XML.
3. Re-runs and checks that nothing changes.
4. Changes one setting and checks that the role corrects it, confirming through the API.
5. Always removes the authenticator, its maps and the team, then confirms they are gone.

```bash
# creds.yml: aap_hostname plus aap_token (or aap_username / aap_password)
ANSIBLE_ROLES_PATH=.. ansible-playbook tests/test_live.yml -e @creds.yml
```

Verified against AAP 2.7 (`ansible.platform` 2.7.20260930).

Task tags: `aap_saml_preflight`, `aap_saml_certificates`, `aap_saml_authenticator`,
`aap_saml_maps`, `aap_saml_info` and `aap_saml_remove`. Every task also carries
`aap_saml`.

## Safety notes

- SAML is created **disabled** by default, and local authentication is never changed.
- Keep a local platform administrator account. Test SSO in a private window before
  closing your admin session.
- Store the gateway token and SP private key in Ansible Vault or an external secrets
  manager. Never commit `*.pem` or `*.key` files; `.gitignore` already excludes them.
- `revoke: true` on an `allow` map denies login to everyone who doesn't match. Check
  group names carefully, especially Entra ID group object IDs.

## License

MIT
