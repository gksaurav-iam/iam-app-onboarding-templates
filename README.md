# iam-app-onboarding-templates

Practical templates and reference guides for onboarding enterprise applications into IAM platforms using SAML 2.0, OpenID Connect (OIDC), and SCIM 2.0.

Built from real-world experience integrating 20+ enterprise applications across SailPoint IdentityNow and PingOne environments.

---

## 📁 Contents

```
iam-app-onboarding-templates/
│
├── saml/
│   ├── saml-sp-config-template.md        # SP-initiated SSO config checklist
│   ├── attribute-mapping-guide.md        # Common attribute mappings reference
│   └── saml-troubleshooting-guide.md     # Common SAML errors and fixes
│
├── oidc/
│   ├── oidc-app-registration-template.md # OIDC app registration checklist
│   ├── scopes-and-claims-reference.md    # Standard scopes and claims guide
│   └── oidc-troubleshooting-guide.md     # Common OIDC errors and fixes
│
├── scim/
│   ├── scim-provisioning-template.md     # SCIM connector setup checklist
│   ├── attribute-schema-mapping.md       # SCIM attribute schema reference
│   └── scim-troubleshooting-guide.md     # Common SCIM provisioning issues
│
├── governance/
│   ├── access-profile-naming-convention.md   # Naming standards for access profiles
│   ├── role-design-template.md               # Role design and RBAC structure
│   └── entitlement-structure-guide.md        # Entitlement modelling approach
│
└── onboarding-checklist.md               # End-to-end app onboarding master checklist
```

---

## 🔐 SAML 2.0 — Quick Reference

| Field | Description |
|---|---|
| Entity ID | Unique identifier for the SP — usually the app URL |
| ACS URL | Assertion Consumer Service URL — where SAML response is posted |
| NameID Format | Usually `emailAddress` or `persistent` |
| Signing | Always enable request and response signing in production |
| Attribute Statements | Map IdP attributes to SP-expected attributes |

**Common Attributes Mapped:**
```
email           → user.email
firstName       → user.firstname
lastName        → user.lastname
displayName     → user.displayname
groups          → user.groups (for authorization)
```

---

## 🔑 OIDC — Quick Reference

| Field | Description |
|---|---|
| Client ID | Issued by IdP on app registration |
| Client Secret | Keep in secrets manager — never hardcode |
| Redirect URI | Must exactly match registered URI |
| Grant Type | Authorization Code (web apps) / Client Credentials (M2M) |
| Scopes | `openid profile email` as baseline |

**Standard Claims:**
```
sub      → Unique user identifier
email    → User email address
name     → Full display name
groups   → Group memberships (custom claim)
```

---

## 🔄 SCIM 2.0 — Quick Reference

| Field | Description |
|---|---|
| SCIM Endpoint | Target app's SCIM base URL |
| Auth Method | Bearer token or OAuth2 |
| Supported Resources | Users, Groups (check app docs) |
| Provisioning Actions | Create, Update, Deactivate, Delete |

**Core User Schema Attributes:**
```
userName        → Unique login identifier
name.formatted  → Full name
emails          → Primary email
active          → Account enabled/disabled status
groups          → Group membership
```

---

## ✅ Master Onboarding Checklist (Summary)

- [ ] Gather app requirements — protocol, attribute needs, provisioning scope
- [ ] Register application in IdP (PingOne / SailPoint IDN)
- [ ] Configure SSO — SAML / OIDC settings
- [ ] Map attributes — IdP attributes → App expected attributes
- [ ] Configure provisioning — SCIM or REST API connector
- [ ] Define access profiles and entitlement structure
- [ ] Test SSO and provisioning in non-production
- [ ] Conduct UAT with application owner
- [ ] Document integration — runbook and attribute mapping sheet
- [ ] Promote to production with change management approval
- [ ] Post-go-live monitoring — check aggregation, provisioning logs

---

## 📄 Reference

- [SAML 2.0 Specification](http://docs.oasis-open.org/security/saml/Post2.0/sstc-saml-tech-overview-2.0.html)
- [OpenID Connect Specification](https://openid.net/connect/)
- [SCIM 2.0 RFC 7644](https://datatracker.ietf.org/doc/html/rfc7644)
- [SailPoint IDN App Onboarding Docs](https://documentation.sailpoint.com)

---

*Templates are generic and sanitized. Adapt to your specific platform and security requirements.*
