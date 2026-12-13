Microsoft Entra Identity Governance and Protection

## Identity Governance

Microsoft Entra ID Governance helps organizations manage and control identities throughout their lifecycle.

Main capabilities:

- Identity lifecycle management
- Access reviews
- Entitlement management
- Privileged Identity Management (PIM)

These capabilities support Zero Trust and the principle of least privilege.

---
## Lifecycle Workflows

Lifecycle Workflows automate tasks when employees join, move within,
or leave an organization (Joiner, Mover, Leaver).

Examples: add a new employee to a standard group during onboarding
or remove group memberships during offboarding.

---
## Access Reviews

Access reviews regularly verify whether users still require access to:

- Applications
- Groups
- Teams
- Privileged roles

Unnecessary access can then be removed.

---

## Entitlement Management

Entitlement management automates how users request, receive and lose access to organizational resources.

An access package bundles resources such as groups, applications,
and SharePoint sites.

Entitlement Management manages access packages. A policy can define
who can request the package, who approves the request, and when
access expires.

---

## Privileged Identity Management (PIM)

PIM controls access to privileged roles.

It provides:

- Just-in-time access
- Time-limited role activation
- Approval requirements
- MFA requirements
- Activity monitoring
  
PIM supports least privilege by letting users activate a privileged
role only when needed and for a limited time.
---

## Identity Protection

Microsoft Entra ID Protection detects, investigates and remediates identity-related risks.

- ***User risk:*** The likelihood that the account itself is compromised.
 
  Example: The user's credentials are found in a leak.
  
- ***Sign-in risk:*** The likelihood that a specific sign-in was not made by the legitimate user.

  Example: A sign-in has unfamiliar properties.
  
- ***ID Protection detects and evaluates the risk. Conditional Access uses that risk to enforce a policy***, such as requiring MFA for a risky sign-in.

---

## Microsoft Entra Verified ID

Verified ID enables privacy-protected verification of digital credentials.

It can also support high-assurance account recovery.

---

## AI Agent Identity Governance

Microsoft Entra Agent ID extends identity governance controls to AI agent identities.

It helps organizations manage and control how AI agents access resources.

---

## Microsoft Security Copilot Integration

Microsoft Entra integrates with Microsoft Security Copilot through:

- Standalone experiences
- Embedded experiences
- Specialized security agents

This helps security teams investigate identity risks and manage security operations.

---

## Key Takeaways

- Identity Governance manages identities and access throughout their lifecycle.
- Access reviews check whether existing access is still needed. Access can be removed based on the review results.
- Entitlement management automates access requests and assignments.
- PIM provides controlled, temporary privileged access.
- Identity Protection detects and remediates identity risks.
- Verified ID provides secure and privacy-protected credential verification.
- Entra Agent ID applies governance controls to AI agents.
- Security Copilot assists with identity security and investigations.
```
