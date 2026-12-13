# SC-900 -  Identity Concepts

## Authentication vs Authorization

### Authentication
Verifies a user's identity.

Examples:
- Password
- Multi-Factor Authentication (MFA)
- Passwordless Authentication

### Authorization
Determines what an authenticated user is allowed to access and perform.

---

## Identity as the Security Perimeter

Identity is considered one of the most important elements of modern cybersecurity because users access cloud services, 
applications and data from multiple locations and devices.

Identity management is based on:

- **Administration:** Creates, updates, and removes identities and manages access assignments.
- **Authentication:** Verifies who the user is.
- **Authorization:** Determines what the user is allowed to access or do.
- **Auditing:** Records and reviews sign-ins and access activity.

---

## Identity Providers

Identity providers (IdP) centralize authentication and identity management.

Examples:
- Microsoft Entra ID


Functions:
- Authenticate users
- Manage identities
- Issue security tokens
- Enable Single Sign-On (SSO)

After authentication, an identity provider can issue a security token that an application trusts, so the application does not need to verify the user's password itself.

---

## Single Sign-On (SSO)

Allows users to sign in once and access multiple applications using a single identity.

Benefits:
- Better user experience
- Fewer passwords
- Simplified identity management

---

## Directory Services

### Active Directory Domain Services (AD DS)
Traditional on-premises directory service used for managing users, groups and devices.

Examples:
- Active Directory Domain Services (AD DS)

### Microsoft Entra ID
Cloud-based identity and access management platform.

**Note:** This module introduces Entra ID. A dedicated Microsoft Entra learning path follows later in SC-900.

---

## Federation

Federation allows users to access resources across trusted organizations without needing a separate password from the resource organization.
Federation is a trust relationship that lets one organization accept authentication from another organization's identity provider.

Example: A supplier signs in with their own work account to access a partner's application.

---

## Key Takeaways

- Authentication verifies identity.
- Authorization controls access.
- Identity is a primary security boundary.
- Identity providers centralize authentication.
- SSO allows access to multiple services with one sign-in.
- Active Directory is primarily on-premises.
- Microsoft Entra ID extends identity management to the cloud.
- Federation enables trusted cross-organization access.
