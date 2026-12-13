SC-900 - Part 1: Security, Compliance & Identity Concepts
-----
## Shared Responsibility Model


Responsibility for security is shared between the customer and the cloud provider as follow:

- On-Premises: Customer responsible for everything. (physical infrastructure, network, OS, apps, ID & access, Data)

- IaaS: The provider manages the physical infrastructure. The customer manages the guest OS, including patching, and configures network controls, apps, identities, access, and data.

- PaaS: The provider also manages the OS and runtime. The customer manages their application code and configuration, identities, access, and data.

- SaaS: The provider manages the application and underlying infrastructure. The customer still manages their data, identities, access, and the settings available to them.

-----
## Defense in Depth


Layered security approach designed to protect systems and data.

Common layers:

- Physical Security

- Identity & Access

- Network Security

- Applications

- Data Protection

- Perimeter

- Compute

-----
## CIA Triad


Three core security objectives:

- Confidentiality → protect information from unauthorized access.

- Integrity → ensure information remains accurate and unmodified.

- Availability → ensure systems and data remain accessible.

-----
## Zero Trust


Security model based on principle:
Never trust, always verify.

Three principles:

- Verify Explicitly

- Use Least Privilege

- Assume Breach

 *****Zero Trust pillars:***
 
 Identities, endpoints, applications, data, infrastructure, networks, and visibility, automation, and orchestration.

----
## Encryption vs Hashing


**Encryption: Protects confidentiality. Encrypted data can be decrypted with the appropriate key.

- Reversible process.

- Protects data at rest and in transit.

- Uses keys.

**Hashing: Produces a one-way digest. Compare a file's hash with a trusted reference hash to check integrity. Passwords should be stored using a salted password hash, not as plaintext.

- One-way process.

- Used for password storage.

- Commonly combined with salting.

**Data states: At rest = stored; in transit = moving between systems; in use = being processed.

----
## Governance, Risk & Compliance (GRC)


**Governance:

- Policies and security direction of an organization

**Risk Management:

- Identify, assess and reduce risks.

**Compliance:

- Meeting legal, regulatory and industry requirements.

*****Data residency:*** 

- Where data is geographically stored or processed.

*****Data sovereignty:*** 

- Which jurisdiction's laws apply to the data.

*****Data privacy:*** 

- How personal data is collected, used, shared, and protected.

----
## Key Takeaways:

Security responsibility changes between On-Prem, IaaS, PaaS and SaaS.

Defense in Depth uses multiple security layers.

CIA Triad is the foundation of information security.

Zero Trust = Never Trust, Always Verify.

Encryption protects data, hashing protects passwords.

GRC helps organizations manage security and compliance requirements.

