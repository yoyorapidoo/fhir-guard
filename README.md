# FHIR Guard — Access Control & Monitoring for Health Records

> 🚧 **Work in progress** — this lab is being built step by step. See the roadmap below.

FHIR Guard is a healthcare security lab built around an **HL7 FHIR** server filled with **synthetic patient records**.
It shows how to restrict access to health data by clinical role and how to detect abusive access to patient records.
No real patient data is ever used.

## Goals

- Run a FHIR server populated with realistic synthetic patients (**Synthea**).
- Protect it with **OAuth2 / OpenID Connect** and **SMART on FHIR** scopes through **Keycloak**.
- Enforce **role-based access** per clinical function (doctor, nurse, admin staff, billing).
- Centralize FHIR **audit logs** in a SIEM.
- Write **detection rules** for abusive access: bulk exports, out-of-scope record access, off-hours activity, break-the-glass misuse.

## Architecture (target)

```
 Clinician apps / scripts
        │  OAuth2 token (SMART on FHIR scopes)
        ▼
 Keycloak (identity provider) ──► role & scope checks
        │
        ▼
 HAPI FHIR server  ◄── synthetic patients (Synthea)
        │  AuditEvent / access logs
        ▼
 Wazuh (SIEM) ──► detection rules ──► alerts dashboard
```

## Tech stack

| Area | Tools |
|---|---|
| Health data standard | HL7 FHIR R4, HAPI FHIR |
| Synthetic data | Synthea |
| Identity & access | Keycloak, OAuth2 / OIDC, SMART on FHIR |
| Monitoring & detection | Wazuh |
| Scripting | Python |
| Deployment | Docker, Docker Compose |

## Roadmap

- [ ] **Phase 1 — Data**: HAPI FHIR server + Synthea synthetic patients
- [ ] **Phase 2 — Identity**: Keycloak realm, clients, SMART on FHIR scopes
- [ ] **Phase 3 — Access control**: role-based rules per clinical function
- [ ] **Phase 4 — Logging**: FHIR audit events shipped to Wazuh
- [ ] **Phase 5 — Detection**: rules for abusive access scenarios
- [ ] **Phase 6 — Documentation**: threat model, results, demo video

## Repository structure

```
fhir-guard/
├── docs/          Architecture, threat model, results
├── fhir-server/   HAPI FHIR configuration, Synthea data loading
├── identity/      Keycloak realm, roles, SMART scopes
├── audit-logs/    Log collection and shipping
├── detection/     Wazuh detection rules
└── attacks/       Abusive-access simulation scripts (lab only)
```

## Safety & ethics

All patient data is **synthetic**. Everything runs in an isolated lab environment.
