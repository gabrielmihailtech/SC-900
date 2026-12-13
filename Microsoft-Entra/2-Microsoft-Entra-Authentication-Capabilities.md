# Microsoft Entra Authentication Capabilities

## Authentication Methods

Microsoft Entra ID supports several authentication methods:

- Passwords
- Phone calls and SMS
- OATH tokens
- Windows Hello for Business
- Passkeys (FIDO2)
- Microsoft Authenticator
- Certificate-based authentication

*****Passwordless*** means signing in without a password. It does not automatically mean phishing-resistant.

*****Phishing-resistant methods*** include Windows Hello for Business, FIDO2 passkeys and security keys, and certificate-based authentication.

*****MFA example:*** A password (something you know) plus an Authenticator push approval on a registered phone (something you have). This is MFA, but it is not phishing-resistant.

---

## Multifactor Authentication (MFA)

MFA requires two or more verification factors:

- Something you know — password or PIN
- Something you have — phone or security key
- Something you are — fingerprint or facial recognition

This provides additional protection if one authentication factor is compromised.

---

## Self-Service Password Reset (SSPR)

SSPR allows users to reset their own passwords without contacting IT support.

Benefits:

- Faster account recovery
- Reduced IT workload and costs
- Improved user productivity

*****SSPR:*** Users verify their identity using registered methods allowed by the SSPR policy, then set a new password.

*****High-assurance account recovery:*** A separate process that can use Microsoft Entra Verified ID to verify identity when registered authentication methods are no longer available.

---

## Password Protection

Microsoft Entra Password Protection blocks weak and commonly used passwords through:

- **Global banned password list:** Microsoft maintains it to identify common weak terms.
- **Custom banned password list:** The organization adds terms specific to it, such as its company name.
- **Normalization:** Standardizes the password before comparison, for example by converting it to lowercase.
- **Fuzzy matching:** Detects close variants of a banned term, for example when one letter is missing.

---

## Key Takeaways

- Microsoft Entra ID supports password, passwordless and certificate-based authentication.
- Phishing-resistant methods offer the strongest protection.
- MFA requires multiple verification factors.
- SSPR allows users to reset their own passwords.
- Password Protection blocks weak passwords and their variations.
