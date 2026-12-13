# Azure Infrastructure Security

## Azure DDoS Protection

Protects Azure resources against distributed denial-of-service attacks at network layers 3 and 4.

Tiers:

- DDoS Network Protection
- DDoS IP Protection


 ***Azure DDoS Protection:***

 Helps keep services available when an attack floods them with traffic from many sources.

---

## Azure Firewall

A managed, cloud-based, stateful firewall that filters network traffic.

Available SKUs:

- Basic
- Standard
- Premium

Azure Firewall Manager provides centralized management.

Azure Firewall can allow outbound web traffic only to approved domain names.

---

## Web Application Firewall (WAF)

Protects web applications against common attacks such as:

- SQL injection
- Cross-site scripting (XSS)

WAF works with services such as Azure Application Gateway and Azure Front Door.

---

## Azure Virtual Networks

Azure Virtual Networks provide private networking and segmentation through:

- **Subnets** divide a virtual network into smaller segments.
- **VNet peering** connects separate virtual networks.
- **NSGs and Azure Firewall** control which traffic is allowed between network segments.
  
Segmentation supports defense-in-depth and Zero Trust.

---

## Network Security Groups

NSGs filter inbound and outbound traffic using rules based on:

- IP address
- Port
- Protocol

NSGs can be applied to a subnet or a network interface. They do not filter traffic by domain name.

Application Security Groups organize virtual machines by application role.

---

## Azure Bastion

Provides secure RDP and SSH access to Azure virtual machines through the Azure portal.

Benefits:

- The target VM does not need a public IP address or RDP/SSH ports exposed directly to the internet.
- Connections are protected using TLS

---

## Azure Key Vault

Securely stores and manages:

- Secrets
- Encryption keys
- Certificates

Access is controlled through Microsoft Entra ID and Azure RBAC.

---

## Key Takeaways

- DDoS Protection defends against network-layer attacks.
- Azure Firewall filters and controls network traffic.
- WAF protects web applications from common exploits.
- VNets and subnets provide network segmentation.
- NSGs filter inbound and outbound traffic.
- Azure Bastion provides secure remote access to virtual machines.
- Key Vault protects secrets, keys and certificates.
- Together, these services provide defense-in-depth.
