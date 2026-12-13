# Microsoft Entra Access Management

## Conditional Access

Conditional Access is Microsoft’s Zero Trust policy engine.

It uses signals such as:

- User identity
- Device
- Location
- Application
- Risk level

Based on these signals, Microsoft Entra ID decides whether to allow, block or restrict access.

### Authentication strengths

- ***Conditional Access***: evaluates signals and can block access or require controls such as MFA or a compliant device.
- ***Require MFA***: requires multifactor authentication.
- ***Require authentication strength***: specifies which authentication methods or combinations are acceptable. For example, select **Phishing-resistant MFA** for a sensitive app.

---

## Global Secure Access

Global Secure Access provides identity-aware network security through:

- ***Microsoft Entra Internet Access:*** Secures access to the public internet and SaaS apps.
- ***Internet Access for Microsoft services:*** Secures traffic to supported Microsoft services, such as Microsoft 365.
- ***Microsoft Entra Private Access:*** Provides secure access to private apps and resources, such as an internal company portal.

It protects access to the internet, Microsoft 365 and private corporate resources.

---

## Role-Based Access Control (RBAC)

Microsoft Entra ID uses built-in and custom roles to control administrative permissions.

- **Microsoft Entra RBAC** controls access to identity-related resources.

  Example: allow a help desk technician to reset user passwords.
  
- **Azure RBAC** controls access to Azure resources.

  Example: allow a technician to restart a virtual machine.

---

## Key Takeaways

- Conditional Access makes access decisions using identity, device, location and risk signals.
- Authentication strengths require approved authentication methods.
- Global Secure Access protects internet, Microsoft 365 and private access.
- Entra roles determine administrative permissions.
- Entra RBAC manages identities; Azure RBAC manages Azure resources.
