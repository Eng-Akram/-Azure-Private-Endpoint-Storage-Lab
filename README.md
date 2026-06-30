```markdown

\# Securing Azure Storage via Private Endpoints and Private DNS Integration



\## 📌 Project Overview

This repository contains a comprehensive, hands-on architectural lab focusing on eliminating public internet exposure for Azure PaaS services. The core objective is implementing \*\*Azure Private Endpoints\*\* for an Azure Storage Account to achieve network isolation inside a Virtual Network (VNet), aligning strictly with \*\*Zero Trust Network Architecture (ZTNA)\*\*. 



The lab goes beyond basic implementation by exploring granular sub-resource behaviors (`file` vs. `blob`) and examining the exact DNS translation mechanisms through iterative testing and verification from an internal workload.



\---



\## 🏗️ Architecture \& Lab Components

The infrastructure is deployed within Azure using the following technical specifications:

\* \*\*Resource Group:\*\* `RG-PrivateEndPointLab` (Region: `East US`)

\* \*\*Storage Account:\*\* `privateendpointstrgacc` (Standard Performance, General Purpose v2, LRS)

\* \*\*Virtual Network (VNet):\*\* `PrivateEndPoint-Vnet` containing a `default` subnet.

\* \*\*Workload / Testing VM:\*\* `PrivateEndPointVM` (Windows Server, Standard D2ds v4) acting as an isolated internal client.

\* \*\*Private Endpoint:\*\* `storage-privateendpoint` linked via network interface `storage-privateendpoint-nic` with a designated private IP of `10.0.0.5`.

\* \*\*Target Sub-Resource:\*\* `file` (specifically isolated during provisioning).



\---



\## 🛠️ Step-by-Step Implementation Flow



\### Phase 1: Resource Deployment \& Initial Configuration

1\. \*\*PaaS Setup:\*\* Provisioned `privateendpointstrgacc` with anonymous access configuration allowed at the container level for granular permission checking.

2\. \*\*Container Provisioning:\*\* Built a container named `blob` and modified its access level to \*Container anonymous read access\* to facilitate endpoint behavior validation.

3\. \*\*Compute Environment:\*\* Deployed the VNet and a Windows Server virtual machine (`PrivateEndPointVM`) within the same network space to perform internal requests.



\### Phase 2: Private Endpoint Injection

1\. Initiated the creation of Private Endpoint `storage-privateendpoint`.

2\. Target resource mapped explicitly to `Microsoft.Storage/storageAccounts` with the \*\*Target sub-resource\*\* explicitly isolated to `file`.

3\. During the manual provisioning phase, Private DNS Zone integration was temporarily deferred to carefully document and analyze default public recursive lookup scenarios vs. managed resolution.



\---



\## 🔬 Validation, Deep-Dive DNS Analysis \& Verification



One of the most valuable aspects of this lab is validating the behavior of the network paths and analyzing DNS resolution behaviors at different configuration stages.



\### 📋 Test Case 1: Testing an Unconfigured Sub-Resource (`blob`)

Executing `nslookup` against the blob endpoint yields a public routing resolution:

```cmd

> nslookup privateendpointstrgacc.blob.core.windows.net

Non-authoritative answer:

Name:    blob.iad02prdstr17a.store.core.windows.net

Address:  57.150.0.33

Aliases:  privateendpointstrgacc.blob.core.windows.net



Analysis: Because the Private Endpoint was targeted exclusively to the file sub-resource, traffic destined for the blob service completely bypasses the private network interface, resolving to a public IP address over the standard WAN route.



📋 Test Case 2: Post-Endpoint / Pre-DNS Configuration Status (file)

Initially, querying the file endpoint without DNS linking results in the following:



> nslookup privateendpointstrgacc.file.core.windows.net

Non-authoritative answer:

Name:    file.iad02prdstr17a.store.core.windows.net

Address:  57.150.0.38

Aliases:  privateendpointstrgacc.file.core.windows.net



Analysis: Even though a private endpoint network interface (storage-privateendpoint-nic) exists inside the VNet with the private IP 10.0.0.5, the VM continues to resolve the public internet IP. This proves that provisioning a Private Endpoint does not automatically route traffic internally unless proper local DNS mapping exists.



📋 Test Case 3: Final Integration Verification (Private Link Mapping)

After validating public paths, reviewing the Azure Private Endpoint DNS configuration confirms the resource mapping:



FQDN: privateendpointstrgacc.file.core.windows.net



Private IP Address: 10.0.0.5



When querying the fully linked architecture from the workload, Azure's internal resolver intercepts the canonical name via the conditional forwarder hierarchy, revealing the injected privatelink zone translation:



> nslookup privateendpointstrgacc.file.core.windows.net

Non-authoritative answer:

Name:    file.iad02prdstr17a.store.core.windows.net

Address:  57.150.0.38

Aliases:  privateendpointstrgacc.file.core.windows.net

&#x20;         privateendpointstrgacc.privatelink.file.core.windows.net



Key Takeaway: The resolution sequence demonstrates that the request is successfully mapped to the alias privateendpointstrgacc.privatelink.file.core.windows.net.



⚙️ Remediation / Production hardening Steps:

To finalize this deployment for enterprise production readiness:



Link Private DNS Zone: Ensure an Azure Private DNS Zone named privatelink.file.core.windows.net is explicitly linked to PrivateEndPoint-Vnet with an A record pointing to 10.0.0.5. This drops resolution to the internal private IP instead of returning public VIP fallback endpoints.



Restrict Public Access: Access the Storage Account’s Firewalls and Virtual Networks blade and transition network access from "Enabled from all networks" to "Enabled from selected virtual networks and private endpoints". This formally drops all public internet ingress.



🎯 Core Technical Takeaways

Sub-Resource Isolation: Azure Private Links are highly granular. Securing one sub-resource (e.g., file) does not secure others (e.g., blob), requiring explicit multi-endpoint design if multiple service channels are leveraged.



The Role of CNAMEs in Private Links: Azure seamlessly updates the public DNS record of the storage account to append a CNAME record pointing to a .privatelink zone variant, enabling flawless switching between public and private lookup states depending on the source client.



Zero-Trust Validation: Proving network isolation requires verification via diagnostic toolsets (nslookup/tcping) to validate that the traffic profile matches architectural assumptions.

