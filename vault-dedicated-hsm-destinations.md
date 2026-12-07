---

copyright:
  years: 2026
lastupdated: "2026-12-07"

keywords: Vault Dedicated, HSM destination, private certificates, PKI engine, Thales Luna HSM, managed keys, dynamic X.509 certificates, Private Path Service, PKCS#11, slot not found, CKR_PIN_INCORRECT, CKR_PIN_EXPIRED, CKR_ENCRYPTED_DATA_INVALID, cloning domain

subcollection: secrets-manager

---

{:codeblock: .codeblock}
{:screen: .screen}
{:download: .download}
{:external: target="_blank" .external}
{:faq: data-hd-content-type='faq'}
{:gif: data-image-type='gif'}
{:important: .important}
{:note: .note}
{:pre: .pre}
{:tip: .tip}
{:preview: .preview}
{:deprecated: .deprecated}
{:beta: .beta}
{:term: .term}
{:shortdesc: .shortdesc}
{:script: data-hd-video='script'}
{:support: data-reuse='support'}
{:table: .aria-labeledby="caption"}
{:troubleshoot: data-hd-content-type='troubleshoot'}
{:help: data-hd-content-type='help'}
{:tsCauses: .tsCauses}
{:tsResolve: .tsResolve}
{:tsSymptoms: .tsSymptoms}
{:video: .video}
{:step: data-tutorial-type='step'}
{:tutorial: data-hd-content-type='tutorial'}
{:api: .ph data-hd-interface='api'}
{:cli: .ph data-hd-interface='cli'}
{:ui: .ph data-hd-interface='ui'}
{:terraform: .ph data-hd-interface="terraform"}
{:curl: .ph data-hd-programlang='curl'}
{:java: .ph data-hd-programlang='java'}
{:ruby: .ph data-hd-programlang='ruby'}
{:c#: .ph data-hd-programlang='c#'}
{:objectc: .ph data-hd-programlang='Objective C'}
{:python: .ph data-hd-programlang='python'}
{:javascript: .ph data-hd-programlang='javascript'}
{:php: .ph data-hd-programlang='PHP'}
{:swift: .ph data-hd-programlang='swift'}
{:curl: .ph data-hd-programlang='curl'}
{:dotnet-standard: .ph data-hd-programlang='dotnet-standard'}
{:go: .ph data-hd-programlang='go'}
{:unity: .ph data-hd-programlang='unity'}
{:release-note: data-hd-content-type='release-note'}
{{site.data.keyword.attribute-definition-list}}

# Generating X.509 certificates with Vault Dedicated HSM keys
{: #vault-dedicated-hsm-destinations}

Generate dynamic X.509 certificates in {{site.data.keyword.secrets-manager_full}} Vault Dedicated by using Thales Luna Hardware Security Module (HSM) keys to automate issuance while protecting private keys.
{: shortdesc}

The Vault Dedicated plan generates dynamic X.509 certificates from a private certificate authority (CA) whose private key remains in a Thales Luna HSM. The HSM is customer managed and deployed on-premises. {{site.data.keyword.secrets-manager_short}} automates certificate issuance, renewal, and revocation while the HSM retains custody of the CA keys.

FIPS compliance depends on the HSM model, firmware version, and operating configuration, which you control. This integration supports Thales Luna Network HSM 7.x or later. If you require FIPS compliance, configure and operate the HSM according to the vendor's FIPS guidance. For more information, see [FIPS compliance for Thales Luna Network HSMs](https://www.thalesdocs.com/gphsm/luna/7/docs/network/Content/compliance/fips.htm){: external}.

First, the HSM is connected to {{site.data.keyword.secrets-manager_short}} by creating an HSM destination. Then, the public key infrastructure (PKI) engine is configured to use keys that are stored in the HSM, and certificates are issued.

HSM destinations are managed by using the `secrets-manager-instance-management` CLI plug-in, the {{site.data.keyword.secrets-manager_short}} Instance Management API, or Terraform. The graphical user interface (GUI) is not supported.
{: note}

On-premises HSM support is available in all regions where Vault Dedicated is supported.
{: note}

## Overview of the certificate generation workflow
{: #hsm-workflow-overview}

To generate dynamic X.509 certificates backed by an external HSM, follow a sequential five-phase deployment process. Each phase builds upon the previous configuration, starting with establishing network connectivity to your HSM appliance and concluding with automated certificate issuance and cryptographic validation.

Complete the following phases in order:

| Phase | Action | Result |
|---|---|---|
| Connect the HSM | Create an HSM destination, provision paths, and activate Mutual Transport Layer Security (mTLS) certificates. | Vault Dedicated connects to the HSM, and the destination health is `healthy`. |
| Create managed keys | Define PKCS#11 managed keys in Vault that reference the HSM partition keys. | Vault Dedicated can perform cryptographic signing operations using HSM keys. |
| Configure the PKI engine | Enable the PKI secrets engine and generate a root CA certificate from the root managed key. | A functioning root CA with its private key secured in the HSM. |
| Create an intermediate CA | Enable the subordinate PKI engine, generate a certificate signing request (CSR), and sign it with the root CA. | An intermediate CA with its own isolated HSM key ready for certificate issuance. |
| Issue certificates | Create an issuance role, request dynamic leaf certificates, and verify the certificate chain. | Working X.509 certificates with a valid cryptographic trust chain. |
{: caption="Workflow overview phases" caption-side="bottom"}

## How HSM-backed certificate generation works
{: #hsm-how-it-works}

When an application requests a certificate, Vault Dedicated offloads the cryptographic signing operations to your external Thales Luna HSM by using the PKCS#11 standard. The private keys for the root and intermediate CAs remain securely stored within the HSM security boundary and never leave the device. Certificates are signed by the HSM-backed CA keys, and only the resulting signed certificates and software-generated leaf private keys are returned to the client application.

![The diagram shows how an application requests an X.509 certificate from the Vault Dedicated PKI engine, which signs it by using the CA private key that stays in the Thales Luna HSM.](/images/CA-keys-genetare.svg){: caption="Certificate generation with HSM-backed CA keys" caption-side="bottom"}

The certificate generation flow in the diagram has the following steps:

1. The application requests a certificate from the Vault Dedicated PKI engine.
2. The PKI engine sends the signing request to the Thales Luna client library by using the PKCS#11 managed key.
3. The Thales Luna client library connects to the HSM by using mTLS over Private Path Service. The CA private key stays in the HSM.
4. The PKI engine returns the X.509 certificate to the application.

The following example CA hierarchy is built in this topic. The key names, mount paths, and domain are examples. You can use different names.

![The diagram shows an example three-level CA hierarchy. The root CA on the pki_ha mount signs the intermediate CA on the pki_int mount, and the intermediate CA signs the leaf certificate. The root and intermediate CA keys are stored in the HSM, and the leaf certificate key is protected in software.](/images/CA-hierarchy.svg){: caption="Example CA hierarchy for HSM-backed certificates" caption-side="bottom"}

The example hierarchy has the following levels:

1. The root CA uses the `luna-ha-key` managed key, which is stored in the HSM, and is mounted at `pki_ha`.
2. The intermediate CA uses the `luna-ha-int-key` managed key, which is stored in the HSM, and is mounted at `pki_int`. The root CA signs the intermediate CA.
3. The leaf certificate, for example `test.example.com`, is signed by the intermediate CA. Its private key is protected in software and returned only once, when the certificate is issued.

An intermediate CA is recommended for production. If you don't create one, the root CA signs leaf certificates directly.

Use two separate HSM keys: one for the root CA and one for the intermediate CA.
{: important}

If the CAs share a key, a single key leak compromises both levels. With separate keys, the intermediate CA can be replaced and the root CA remains trusted.

## Network connectivity architecture for Thales Luna HSM
{: #hsm-connectivity-architecture}

{{site.data.keyword.secrets-manager_short}} connects to the HSM appliances through {{site.data.keyword.cloud_notm}} VPC Private Path Service (PPS) and establishes an mTLS connection to communicate with the HSM by using the PKCS#11 standard interface.

The following architecture diagram illustrates the end-to-end network connectivity from the {{site.data.keyword.secrets-manager_short}} Vault Dedicated cluster through VPC Private Path Service and Direct Link to the customer-managed Thales Luna HSM environment:

![The diagram shows the network path from the Vault Dedicated service instance in the Vault Dedicated VPC, through VPC virtual private endpoints, Private Path services, Private Path network load balancers, and application load balancers in the customer VPC, and across {{site.data.keyword.dl_short}} to two Thales Luna HSMs in the customer data center. The HSMs are configured as a high availability (HA) group.](/images/hsm-connectivity-architecture.svg){: caption="HSM connectivity architecture" caption-side="bottom"}

The numbered steps in the diagram show the connection path:

1. The Vault Dedicated service instance calls the Thales Luna client library, which initiates the mTLS connection.
2. The client library connects to one of two VPC virtual private endpoints (VPEs) in the Vault Dedicated VPC, one for each HSM path.
3. Each VPE connects to a Private Path service.
4. Each Private Path service forwards traffic to a Private Path network load balancer (PPNLB) in the customer VPC.
5. Each PPNLB forwards traffic to an application load balancer (ALB), which performs source network address translation (SNAT).
6. The ALBs send traffic from the customer VPC to {{site.data.keyword.dl_short}}.
7. {{site.data.keyword.dl_short}} routes the traffic to HSM 1 (path 1) and HSM 2 (path 2) in the customer data center or private network. Client IP checking (`ntls ipcheck`) is disabled on both HSMs.
8. The two HSMs are members of an HA group (virtual token) that the customer configures by using the Luna Client Management (LunaCM) utility.

The connectivity architecture is based on the following principles:

- **End-to-end mTLS and Layer-4 pass-through:**
    - The mTLS session originates from the Thales Luna client library that runs inside the {{site.data.keyword.secrets-manager_short}} Vault Dedicated cluster.
    - All intermediary network components operate in Layer-4 (TCP) pass-through mode without TLS termination or decryption. These components include VPC virtual private endpoints (VPEs), Private Path network load balancers (PPNLBs), and application load balancers (ALBs).
    - Cryptographic validation occurs only between the client library and the physical HSM appliances.

- **SNAT and HSM IP check requirement:**
    - In the customer VPC, ALBs perform SNAT when they route TCP traffic across {{site.data.keyword.dl_short}} into the on-premises network.
    - By default, Thales Luna Network HSM verifies that the client IP address presented during the TLS handshake matches the source IP address of the incoming TCP connection. Because SNAT changes the source IP address, this verification must be disabled to allow {{site.data.keyword.secrets-manager_short}} to connect successfully.
    - On each HSM appliance, use the Luna Shell (LunaSH) command-line interface to disable client IP address checking:
      ```text
      lunash:> ntls ipcheck disable
      ```
      {: pre}

- **HA and failover:**
    - HA and failover are managed by the Thales Luna client through its native HA groups (virtual tokens) functionality.
    - An HSM administrator configures an HA group that contains the HSM partitions (for example, HSM 1 and HSM 2) by using the LunaCM utility.
    - The resulting HA group configuration details (`group_label`, `group_serial`, and `member_serials`) must be provided to {{site.data.keyword.secrets-manager_short}} to configure the HSM client profile.

## Before you begin
{: #hsm-before-you-begin}

Ensure that the following prerequisites are in place:

1. Provision a {{site.data.keyword.secrets-manager_short}} instance with the Vault Dedicated plan.
2. Install the CLI plug-in:

   ```sh
   ibmcloud plugin install secrets-manager-instance-management
   ```
   {: codeblock}
   

3. Configure the Thales Luna HSM:
   - Thales Luna Network HSM (7.x or later) appliances with network access enabled (NTLS on TCP port 1792 only).
   - Dedicated HSM partitions that are initialized with Crypto Officer (CO) credentials. The partition PIN is required to create managed keys.
   - Root or intermediate CA certificates that sign the HSM appliance server certificates.
   - IP check disabled. Run `ntls ipcheck disable` on all participating Luna HSM appliances to accommodate ALB SNAT.
   - An HA group. Use LunaCM on the HSM client workstation to create the HA group and to get the group label, group serial, and member partition serials.
4. Set up private connectivity from your {{site.data.keyword.cloud_notm}} account to the on-premises HSMs:
   - Connect the on-premises network that hosts the HSMs to a VPC in your account by using {{site.data.keyword.dl_short}}. For more information, see [Getting started with IBM Cloud Direct Link](/docs/dl?topic=dl-get-started-with-ibm-cloud-dl) and [Adding virtual connections to a direct link](/docs/dl?topic=dl-add-virtual-connection).
   - Make sure that the VPC can route traffic to the HSM IP addresses on TCP port 1792 through the direct link.
5. Configure {{site.data.keyword.cloud_notm}} VPC and Private Path Service (PPS):
   - The VPC and the Private Path service gateway must be in the same region as the {{site.data.keyword.secrets-manager_short}} instance. For example, if the instance is in `eu-gb`, create the Private Path service gateway and the VPC in `eu-gb`. Cross-region connections are not supported, and creating the virtual private endpoint (VPE) fails.
   - A VPC in the account that is connected to the on-premises network through {{site.data.keyword.dl_short}} 2.0.
   - A Private Path service gateway in the VPC that points to the on-premises HSM IP address and port 1792 through the PPNLB and ALB.
   - For the configuration steps, see [Creating a Private Path network load balancer](/docs/vpc?topic=vpc-ppnlb-ui-creating-private-path-network-load-balancer), [Creating a Private Path service](/docs/vpc?topic=vpc-private-path-service-about), and the tutorial [Private Path: Enabling access to on-prem services from a consumer VPC](/docs/vpc?topic=vpc-how-to-expose-by-alb). The tutorial shows how to expose an on-premises service through an ALB and a Private Path NLB.
6. Apply security hardening based on the principle of least privilege:
   - Restrict the infrastructure to allow only the explicit ports that are required for mTLS and HSM traffic, and block all other traffic.
   - On the VPC resources that carry the HSM traffic (the PPNLB and ALB), configure security groups and network ACLs to allow only TCP port 1792 for the mTLS traffic to the HSM. For more information, see [About security groups](/docs/vpc?topic=vpc-using-security-groups), [About network ACLs](/docs/vpc?topic=vpc-using-acls), [Integrating a network load balancer with security groups](/docs/vpc?topic=vpc-nlb-integration-with-security-groups), and [Integrating an application load balancer with security groups](/docs/vpc?topic=vpc-alb-integration-with-security-groups).
   - Deny all other inbound and outbound traffic that is not required for HSM communication.
7. Ensure that the **Manager** platform role is assigned on the {{site.data.keyword.secrets-manager_short}} service instance.
8. Obtain the URL of the Vault Dedicated instance and generate a Vault admin token. The Vault API tasks in this topic (managed keys, PKI engine, and certificates) require the following values:
   - `<vault_url>`: The URL of the Vault Dedicated instance, in the format `https://<instance_id>.<region>.secrets-manager.appdomain.cloud`.
   - `<admin_token>`: A Vault admin token. The token is valid for 1 hour and grants administrative privileges. Generate the token by using the Instance Management API or the CLI. Use the token only for initial setup, and then delete it.
   - `X-Vault-Namespace: admin`: A header that is required on every Vault API request.

### Generating an admin token with the CLI
{: #hsm-before-you-begin-cli}
{: cli}

```sh
ibmcloud secrets-manager-instance-management admin-token-create \
  --instance-id <instance-id>
```
{: codeblock}

The response contains the token in the `token` field, for example `hvs.CAESIC202dQW...`. Use this value as `<admin_token>`.

Because the `X-Vault-Namespace: admin` header is set on every request, paths do not include an `admin/` prefix.
{: note}

### Generating an admin token with the API
{: #hsm-before-you-begin-api}
{: api}

```http
POST /v2/instances/{instance_id}/admintokens HTTP/1.1
Host: {region}.secrets-manager.cloud.ibm.com
Authorization: Bearer <IAM_TOKEN>
Content-Type: application/json
```
{: codeblock}

The response contains the token in the `token` field, for example `hvs.CAESIC202dQW...`. Use this value as `<admin_token>`.

Because the `X-Vault-Namespace: admin` header is set on every request, paths do not include an `admin/` prefix.
{: note}

### Generating an admin token with Terraform
{: #hsm-before-you-begin-terraform}
{: terraform}

```terraform
resource "ibm_sm_admin_token" "sm_admin_token" {
  instance_id = "<instance_id>"
}
```
{: codeblock}

The response contains the token in the `token` field, for example `hvs.CAESIC202dQW...`. Use this value as `<admin_token>`.

Because the `X-Vault-Namespace: admin` header is set on every request, paths do not include an `admin/` prefix.
{: note}

## Connecting the HSM destination to {{site.data.keyword.secrets-manager_short}}
{: #connecting-hsm-to-secrets-manager}

An HSM destination is a control-plane resource in {{site.data.keyword.secrets-manager_short}} that configures and manages the private network connectivity, cryptographic certificates, and high-availability bindings to your Thales Luna HSM appliances. Complete this phase first to establish a healthy connection before creating managed keys or CAs in Vault.

### Supported HSM destination resources and quotas
{: #hsm-destination-resources}

The HSM destination model is composed of five interconnected sub-resources that manage the network topology, cryptographic trust anchors, and failover clustering. The following table describes each resource and its default per-instance quota:

| Resource | Description | Quota |
|---|---|---|
| HSM destination | The top-level resource for the HSM vendor configuration (`thales_luna`) and the account binding for the instance. | 1 per vendor per instance |
| Paths (nodes) | One physical or network HSM appliance. A path manages the VPC Private Path Service (VPE) network connection. | 20 per destination |
| Server CAs | The TLS certificate of the HSM appliance. {{site.data.keyword.secrets-manager_short}} uses it to verify the identity of the HSM. | 10 per path (1 active) |
| Client certificates | The mTLS client identity of the {{site.data.keyword.secrets-manager_short}} instance. {{site.data.keyword.secrets-manager_short}} creates the private key and the certificate signing request (CSR). The CSR is signed with the HSM partition CA. | 10 per destination (1 active) |
| HA groups | A logical group of HSM partition member serials (`VirtualToken`) for high availability, load balancing, and failover. | 20 per destination |
{: caption="HSM destination resources and quotas" caption-side="bottom"}

### HSM connection process
{: #hsm-connection-workflow}

Connecting {{site.data.keyword.secrets-manager_short}} to an external Thales Luna HSM requires coordinating tasks across {{site.data.keyword.secrets-manager_short}}, {{site.data.keyword.cloud_notm}} VPC Private Path Service, and the Luna appliance CLI (LunaSH). Complete each step in sequence to establish mutual authentication, provision private network routes, and verify end-to-end destination health before configuring Vault PKI.

Complete the following tasks in order:

1. Create the HSM destination, and copy the account ID.
2. Configure the account policy in VPC Private Path Service, and obtain the gateway CRN.
3. Add a path by using the gateway CRN. The path state is `pending_server_ca`.
4. Upload and activate the server CA. The path state is `pending_account_policy`.
5. Build the path to provision the VPE. The path state is `completed`.
6. Generate, sign, and activate the client certificate for mTLS.
7. Create the HA group.
8. Apply the configuration to the Vault cluster.
9. Verify the destination health.

### Creating the HSM destination
{: #creating-hsm-destination}

The HSM destination is the parent resource that establishes the vendor binding (such as `thales_luna`) and account association. When created, the response returns an `account_id` that you must authorize in your VPC Private Path Service configuration.

- **Rate limit:** 5 create requests per instance per minute.
- **Quota:** Maximum 1 HSM destination per vendor per instance.

#### Using the CLI
{: #creating-hsm-destination-cli}
{: cli}

```sh
ibmcloud secrets-manager-instance-management hsm-destination-create \
  --instance-id <instance_id> \
  --name prod-hsm-destination \
  --description "Primary Thales Luna HSM destination" \
  --vendor thales_luna
```
{: codeblock}

Record the `account_id` (for example, `a/abc123def456`) and the destination `id` from the response.
{: important}

#### Using the API
{: #creating-hsm-destination-api}
{: api}

```http
POST /v2/instances/{instance_id}/hsm_destinations HTTP/1.1
Host: {region}.secrets-manager.cloud.ibm.com
Authorization: Bearer <IAM_TOKEN>
Content-Type: application/json

{
  "name": "prod-hsm-destination",
  "description": "Primary Thales Luna HSM destination",
  "vendor": "thales_luna"
}
```
{: codeblock}

Record the `account_id` (for example, `a/abc123def456`) and the destination `id` from the response.
{: important}

#### Using Terraform
{: #creating-hsm-destination-terraform}
{: terraform}

```terraform
resource "ibm_sm_hsm_destination" "sm_hsm_destination" {
  instance_id = "<instance_id>"
  name        = "prod-hsm-destination"
  description = "Primary Thales Luna HSM destination"
  vendor      = "thales_luna"
}
```
{: codeblock}

Record the `account_id` (for example, `a/abc123def456`) and the destination `id` from the response.
{: important}

### Configuring the account policy in VPC Private Path Service
{: #configuring-account-policy-pps}

VPC Private Path Service requires explicit authorization before the {{site.data.keyword.secrets-manager_short}} managed service VPC can establish a virtual private endpoint (VPE) connection to your Private Path service gateway.

Complete the following steps to configure the account policy:

1. In the {{site.data.keyword.cloud_notm}} VPC CLI or console, open the Private Path service gateway.
2. Add an account policy by using the `account_id` that was returned when the HSM destination was created.
3. Set the policy action to **Review** or **Permit**.
4. Obtain the CRN of the Private Path service gateway. For example, `crn:v1:bluemix:public:is:us-south:a/123456::private-path-service-gateway:0717-xxxx`.

### Adding HSM node paths
{: #adding-hsm-paths}

A path resource defines the network route to a specific physical or network Thales Luna HSM appliance. Create a separate path for each HSM appliance in your high-availability cluster.

- **Rate limit:** 5 create requests per instance per minute.
- **Quota:** Maximum 20 paths per destination.

#### Using the CLI
{: #adding-hsm-paths-cli}
{: cli}

```sh
ibmcloud secrets-manager-instance-management hsm-path-create \
  --instance-id <instance_id> \
  --destination-id <destination_id> \
  --name hsm-node-1 \
  --description "Primary HSM Node in DC1" \
  --crn "crn:v1:bluemix:public:is:us-south:a/123456::private-path-service-gateway:0717-xxxx"
```
{: codeblock}

The path is created in the `pending_server_ca` state.

#### Using the API
{: #adding-hsm-paths-api}
{: api}

```http
POST /v2/instances/{instance_id}/hsm_destinations/{destination_id}/paths HTTP/1.1
Host: {region}.secrets-manager.cloud.ibm.com
Authorization: Bearer <IAM_TOKEN>
Content-Type: application/json

{
  "name": "hsm-node-1",
  "description": "Primary HSM Node in DC1",
  "crn": "crn:v1:bluemix:public:is:us-south:a/123456::private-path-service-gateway:0717-xxxx"
}
```
{: codeblock}

The path is created in the `pending_server_ca` state.

#### Using Terraform
{: #adding-hsm-paths-terraform}
{: terraform}

```terraform
resource "ibm_sm_hsm_path" "sm_hsm_path" {
  instance_id    = "<instance_id>"
  destination_id = "<destination_id>"
  name           = "hsm-node-1"
  description    = "Primary HSM Node in DC1"
  crn            = "crn:v1:bluemix:public:is:us-south:a/123456::private-path-service-gateway:0717-xxxx"
}
```
{: codeblock}

The path is created in the `pending_server_ca` state.

### Uploading and activating server CA certificates
{: #uploading-activating-server-ca-certificates}

To verify the identity of the HSM appliances during the mutual TLS (NTLS) handshake, upload the root or intermediate CA certificate that signed the HSM appliance server certificates. Each path requires one active server CA certificate.

#### Adding the server CA certificate
{: #adding-server-ca}

Upload the PEM-encoded server CA certificate to the target HSM path resource.

- **Rate limit:** 5 create requests per instance per minute.
- **Quota:** Maximum 10 server CAs per path.

##### Using the CLI
{: #adding-server-ca-cli}
{: cli}

Save the server CA certificate (PEM format) in a file, for example `server-ca.pem`, and pass the file contents to the `--certificate` option. Passing the certificate inline as a string with `\n` escape sequences is not supported by the CLI, because the line breaks are not preserved.

The file must contain the full PEM block, including the `-----BEGIN CERTIFICATE-----` and `-----END CERTIFICATE-----` lines:

```text
-----BEGIN CERTIFICATE-----
MIIDXTCCAkWg...
-----END CERTIFICATE-----
```
{: screen}

Run the command for your operating system. Run it from the directory that contains `server-ca.pem`, or use the full path to the file.

On macOS and Linux (bash or zsh), run the following command:

```sh
ibmcloud secrets-manager-instance-management hsm-server-ca-create \
  --instance-id <instance_id> \
  --destination-id <destination_id> \
  --path-id <path_id> \
  --name "hsm1-server-ca" \
  --certificate "$(cat server-ca.pem)"
```
{: codeblock}

On Windows PowerShell, run the following command:

```powershell
ibmcloud secrets-manager-instance-management hsm-server-ca-create `
  --instance-id <instance_id> `
  --destination-id <destination_id> `
  --path-id <path_id> `
  --name "hsm1-server-ca" `
  --certificate "$(Get-Content -Path .\server-ca.pem -Raw)"
```
{: codeblock}

On Windows Command Prompt, command substitution is not supported. Use PowerShell, or run the following command through PowerShell from Command Prompt:

```bat
powershell -Command "ibmcloud secrets-manager-instance-management hsm-server-ca-create --instance-id <instance_id> --destination-id <destination_id> --path-id <path_id> --name 'hsm1-server-ca' --certificate (Get-Content -Path .\server-ca.pem -Raw)"
```
{: codeblock}

##### Using the API
{: #adding-server-ca-api}
{: api}

```http
POST /v2/instances/{instance_id}/hsm_destinations/{destination_id}/paths/{path_id}/server_cas HTTP/1.1
Host: {region}.secrets-manager.cloud.ibm.com
Authorization: Bearer <IAM_TOKEN>
Content-Type: application/json

{
  "name": "hsm1-server-ca",
  "certificate": "-----BEGIN CERTIFICATE-----\nMIIDXTCCAkWg...\n-----END CERTIFICATE-----"
}
```
{: codeblock}

##### Using Terraform
{: #adding-server-ca-terraform}
{: terraform}

```terraform
resource "ibm_sm_hsm_server_ca" "hsm_server_ca" {
  instance_id    = "<instance_id>"
  destination_id = "<destination_id>"
  path_id        = "<path_id>"
  name           = "hsm1-server-ca"
  certificate    = <<-EOT
    -----BEGIN CERTIFICATE-----
    MIIDXTCCAkWg...
    -----END CERTIFICATE-----
  EOT
}
```
{: codeblock}

#### Activating the server CA certificate
{: #activating-server-ca}

Set the server CA certificate status to active so that {{site.data.keyword.secrets-manager_short}} can use it for TLS validation.

- **Rate limit:** 5 update requests per instance per minute.

##### Using the CLI
{: #activating-server-ca-cli}
{: cli}

```sh
ibmcloud secrets-manager-instance-management hsm-server-ca-update \
  --instance-id <instance_id> \
  --destination-id <destination_id> \
  --path-id <path_id> \
  --server-ca-id <server_ca_id> \
  --server-ca-patch '{"status":"active"}'
```
{: codeblock}

After the server CA is active, the path moves to the `pending_account_policy` state.

##### Using the API
{: #activating-server-ca-api}
{: api}

```http
PATCH /v2/instances/{instance_id}/hsm_destinations/{destination_id}/paths/{path_id}/server_cas/{server_ca_id} HTTP/1.1
Host: {region}.secrets-manager.cloud.ibm.com
Authorization: Bearer <IAM_TOKEN>
Content-Type: application/merge-patch+json

{
  "status": "active"
}
```
{: codeblock}

After the server CA is active, the path moves to the `pending_account_policy` state.

##### Using Terraform
{: #activating-server-ca-terraform}
{: terraform}

```terraform
resource "ibm_sm_hsm_server_ca" "hsm_server_ca" {
  instance_id    = "<instance_id>"
  destination_id = "<destination_id>"
  path_id        = "<path_id>"
  name           = "hsm1-server-ca"
  certificate    = <<-EOT
    -----BEGIN CERTIFICATE-----
    MIIDXTCCAkWg...
    -----END CERTIFICATE-----
  EOT

  # Setting status to "active" activates the Server CA certificate
  status = "active"
}
```
{: codeblock}

After the server CA is active, the path moves to the `pending_account_policy` state.

### Provisioning the VPC virtual private endpoint
{: #building-hsm-path}

After the server CA certificate is active and the account policy is configured, trigger the automated provisioning of the VPC virtual private endpoint (VPE) in the {{site.data.keyword.secrets-manager_short}} service network.

- **Rate limit:** 5 requests per instance per minute.

#### Using the CLI
{: #building-hsm-path-cli}
{: cli}

```sh
ibmcloud secrets-manager-instance-management hsm-path-build \
  --instance-id <instance_id> \
  --destination-id <destination_id> \
  --path-id <path_id>
```
{: codeblock}

The apply operation runs asynchronously and returns `202 Accepted`. Wait for the operation to finish before continuing.
{: note}

If the policy action of the Private Path service is **Review**, approve the pending connection in the VPC console. To check the status, send a `POST /v2/instances/{instance_id}/hsm_destinations/{destination_id}/paths/{path_id}/health_check` request.
{: note}

#### Using the API
{: #building-hsm-path-api}
{: api}

```http
POST /v2/instances/{instance_id}/hsm_destinations/{destination_id}/paths/{path_id}/build HTTP/1.1
Host: {region}.secrets-manager.cloud.ibm.com
Authorization: Bearer <IAM_TOKEN>
```
{: codeblock}

The apply operation runs asynchronously and returns `202 Accepted`. Wait for the operation to finish before continuing.
{: note}

If the policy action of the Private Path service is **Review**, approve the pending connection in the VPC console. To check the status, send a `POST /v2/instances/{instance_id}/hsm_destinations/{destination_id}/paths/{path_id}/health_check` request.
{: note}

#### Using Terraform
{: #building-hsm-path-terraform}
{: terraform}

```terraform
resource "ibm_sm_hsm_path_build" "sm_hsm_path_build" {
  instance_id    = "<instance_id>"
  destination_id = "<destination_id>"
  path_id        = "<path_id>"
}
```
{: codeblock}

The apply operation runs asynchronously and returns `202 Accepted`. Wait for the operation to finish before continuing.
{: note}

If the policy action of the Private Path service is **Review**, approve the pending connection in the VPC console. To check the status, send a `POST /v2/instances/{instance_id}/hsm_destinations/{destination_id}/paths/{path_id}/health_check` request.
{: note}

### Managing mTLS client certificates
{: #generating-uploading-signed-client-certificates}

mTLS authentication requires a client certificate signed by the HSM partition CA. {{site.data.keyword.secrets-manager_short}} generates a private key and Certificate Signing Request (CSR) that you sign with your HSM CA and register on the appliance.

#### Generating the client certificate CSR
{: #generating-hsm-csr}

Request the creation of a new client certificate object to produce a CSR and RSA private key within the service.

- **Rate limit:** 5 create requests per instance per minute.
- **Quota:** Maximum 10 client certificates per destination.

##### Using the CLI
{: #generating-hsm-csr-cli}
{: cli}

```sh
ibmcloud secrets-manager-instance-management hsm-client-certificate-create \
  --instance-id <instance_id> \
  --destination-id <destination_id> \
  --name "sm-hsm-client-cert"
```
{: codeblock}

The response contains the `csr` (PEM string) and `csr_cn`. The certificate is in the `csr_generated` state.

##### Using the API
{: #generating-hsm-csr-api}
{: api}

```http
POST /v2/instances/{instance_id}/hsm_destinations/{destination_id}/client_certificates HTTP/1.1
Host: {region}.secrets-manager.cloud.ibm.com
Authorization: Bearer <IAM_TOKEN>
Content-Type: application/json

{
  "name": "sm-hsm-client-cert"
}
```
{: codeblock}

The response contains the `csr` (PEM string) and `csr_cn`. The certificate is in the `csr_generated` state.

##### Using Terraform
{: #generating-hsm-csr-terraform}
{: terraform}

```terraform
resource "ibm_sm_hsm_client_certificate" "sm_hsm_client_cert" {
  instance_id    = "<instance_id>"
  destination_id = "<destination_id>"
  name           = "sm-hsm-client-cert"
}
```
{: codeblock}

The response contains the `csr` (PEM string) and `csr_cn`. The certificate is in the `csr_generated` state.

#### Signing the CSR and registering the client on the HSM
{: #signing-csr-registering-client-hsm}

Sign the CSR with your HSM partition CA and register the {{site.data.keyword.secrets-manager_short}} instance as an authorized client on each Thales Luna HSM appliance by using the Luna Shell (LunaSH) CLI:

1. Sign the returned CSR with a CA that is registered on the HSM.
2. Register the {{site.data.keyword.secrets-manager_short}} instance as a client on the Thales Luna HSM appliance by using LunaSH. Run the following command on each HSM appliance:
   ```text
   lunash:> client register -client <client_name> -hostname <client_hostname>
   ```
   {: pre}

   | Variable | Description |
   |---|---|
   | `<client_name>` | A unique name that identifies the {{site.data.keyword.secrets-manager_short}} client on the HSM. |
   | `<client_hostname>` | The {{site.data.keyword.secrets-manager_short}} instance ID. |
   {: caption="Client registration variables" caption-side="bottom"}

3. Disable IP address verification. This step is required because of Source NAT (SNAT). Then, restart the NTLS service so that the change takes effect:
   ```text
   lunash:> ntls ipcheck disable
   lunash:> service restart ntls
   ```
   {: pre}

4. Assign the HSM partition to the client:
   ```text
   lunash:> client assignPartition -client <client_name> -partition <partition_name>
   ```
   {: pre}

   | Variable | Description |
   |---|---|
   | `<client_name>` | The client name that was specified when the client was registered. |
   | `<partition_name>` | The name of the HSM partition that holds the CA keys. |
   {: caption="Partition assignment variables" caption-side="bottom"}

#### Uploading and activating the signed client certificate
{: #uploading-activating-signed-client-cert}

Upload the signed client certificate back to {{site.data.keyword.secrets-manager_short}} and activate it to enable mTLS client authentication.

- **Rate limit:** 5 update requests per instance per minute.

##### Using the CLI
{: #uploading-activating-signed-client-cert-cli}
{: cli}

```sh
ibmcloud secrets-manager-instance-management hsm-client-certificate-update \
  --instance-id <instance_id> \
  --destination-id <destination_id> \
  --cert-id <client_cert_id> \
  --client-certificate-patch='{"name":"hsm-client-cert-renamed","signed_cert":"-----BEGIN CERTIFICATE-----\nMIIDXTCCAkWg...\n-----END CERTIFICATE-----","status":"active"}'
```
{: codeblock}

##### Using the API
{: #uploading-activating-signed-client-cert-api}
{: api}

```http
PATCH /v2/instances/{instance_id}/hsm_destinations/{destination_id}/client_certificates/{client_cert_id} HTTP/1.1
Host: {region}.secrets-manager.cloud.ibm.com
Authorization: Bearer <IAM_TOKEN>
Content-Type: application/merge-patch+json

{
  "signed_cert": "-----BEGIN CERTIFICATE-----\nMIIDXTCCAkWg...\n-----END CERTIFICATE-----",
  "status": "active"
}
```
{: codeblock}

##### Using Terraform
{: #uploading-activating-signed-client-cert-terraform}
{: terraform}

```terraform
resource "ibm_sm_hsm_client_certificate" "sm_hsm_client_cert" {
  instance_id    = "<instance_id>"
  destination_id = "<destination_id>"
  name           = "sm-hsm-client-cert"

  signed_cert = <<-EOT
    -----BEGIN CERTIFICATE-----
    MIIDXTCCAkWg...
    -----END CERTIFICATE-----
  EOT
  status      = "active"
}
```
{: codeblock}

### Creating HA groups
{: #creating-hsm-ha-groups}

A HA group combines multiple HSM partition serials into a virtual token (`VirtualToken`) for seamless failover across appliances. This allows the Thales Luna client library to balance cryptographic signing requests and automatically fail over across appliances. Record the `group_label` because it is used as the `token_label` when managed keys are created.

- **Rate limit:** 5 create requests per instance per minute.
- **Quota:** Maximum 20 HA groups per destination.

#### Using the CLI
{: #creating-hsm-ha-groups-cli}
{: cli}

```sh
ibmcloud secrets-manager-instance-management hsm-ha-group-create \
  --instance-id <instance_id> \
  --destination-id <destination_id> \
  --name "prod-ha-group" \
  --group-label "prod_virtual_token" \
  --group-serial "<group_serial>" \
  --member-serials '["<serial_1>", "<serial_2>"]'
```
{: codeblock}

#### Using the API
{: #creating-hsm-ha-groups-api}
{: api}

```http
POST /v2/instances/{instance_id}/hsm_destinations/{destination_id}/ha_groups HTTP/1.1
Host: {region}.secrets-manager.cloud.ibm.com
Authorization: Bearer <IAM_TOKEN>
Content-Type: application/json

{
  "name": "prod-ha-group",
  "group_label": "prod_virtual_token",
  "group_serial": "<group_serial>",
  "member_serials": [
    "<serial_1>",
    "<serial_2>"
  ]
}
```
{: codeblock}

#### Using Terraform
{: #creating-hsm-ha-groups-terraform}
{: terraform}

```terraform
resource "ibm_sm_hsm_ha_group" "sm_hsm_ha_group" {
  instance_id    = "<instance_id>"
  destination_id = "<destination_id>"
  name           = "prod-ha-group"
  group_label    = "prod_virtual_token"
  group_serial   = "<group_serial>"
  member_serials = [
    "<serial_1>",
    "<serial_2>"
  ]
}
```
{: codeblock}

### Applying the configuration to the Vault Dedicated cluster
{: #applying-hsm-configuration}

After configuring the destination, paths, certificates, and HA groups, apply the configuration to push the HSM profile to the dedicated Vault cluster. When the operation finishes, an automatic health check verifies the connectivity.

- **Rate limit:** 5 apply requests per instance per minute.

#### Using the CLI
{: #applying-hsm-configuration-cli}
{: cli}

```sh
ibmcloud secrets-manager-instance-management hsm-destination-apply \
  --instance-id <instance_id> \
  --destination-id <destination_id>
```
{: codeblock}

The apply operation runs asynchronously and returns `202 Accepted`. Wait for the operation to finish before continuing.
{: note}

#### Using the API
{: #applying-hsm-configuration-api}
{: api}

```http
POST /v2/instances/{instance_id}/hsm_destinations/{destination_id}/apply HTTP/1.1
Host: {region}.secrets-manager.cloud.ibm.com
Authorization: Bearer <IAM_TOKEN>
```
{: codeblock}

The apply operation runs asynchronously and returns `202 Accepted`. Wait for the operation to finish before continuing.
{: note}

#### Using Terraform
{: #applying-hsm-configuration-terraform}
{: terraform}

```terraform
resource "ibm_sm_hsm_destination_apply" "destination_apply" {
  instance_id    = "<instance_id>"
  destination_id = "<destination_id>"
}
```
{: codeblock}

The apply operation runs asynchronously and returns `202 Accepted`. Wait for the operation to finish before continuing.
{: note}

### Verifying the HSM destination health status
{: #verifying-destination-health}

Retrieve the live health status of all paths, server CAs, client certificates, and HA groups to confirm that the Vault Dedicated cluster can communicate with your HSM appliances.

- **Rate limit:** 100 get requests per instance per minute.

#### Using the CLI
{: #verifying-destination-health-cli}
{: cli}

```sh
ibmcloud secrets-manager-instance-management hsm-destination-health-get \
  --instance-id <instance_id> \
  --destination-id <destination_id>
```
{: codeblock}

The following JSON shows an example health response:

```json
{
  "destination_id": "b49ad385-0cb7-3694-a71c-2579d6e94b02",
  "health_state": "healthy",
  "health_as_of": "2026-11-04T12:00:00Z",
  "client_certificates": [
    {
      "id": "cert-abc123",
      "name": "sm-hsm-client-cert",
      "health_state": "valid"
    }
  ],
  "ha_groups": [
    {
      "id": "ee52ebb6-1728-4580-8ede-13f6504e3ae0",
      "name": "prod-ha-group",
      "health_state": "healthy"
    }
  ],
  "paths": [
    {
      "id": "fa3d1234-0000-0000-0000-000000000001",
      "name": "hsm-node-1",
      "health_state": "healthy",
      "server_cas": [
        {
          "id": "sca-abc123",
          "name": "hsm1-server-ca",
          "health_state": "valid"
        }
      ]
    }
  ]
}
```
{: codeblock}

When `health_state` is `healthy`, the HSM connection is ready. Continue to creating HSM-backed managed keys.

#### Using the API
{: #verifying-destination-health-api}
{: api}

```http
GET /v2/instances/{instance_id}/hsm_destinations/{destination_id}/health HTTP/1.1
Host: {region}.secrets-manager.cloud.ibm.com
Authorization: Bearer <IAM_TOKEN>
```
{: codeblock}

The following JSON shows an example health response:

```json
{
  "destination_id": "b49ad385-0cb7-3694-a71c-2579d6e94b02",
  "health_state": "healthy",
  "health_as_of": "2026-11-04T12:00:00Z",
  "client_certificates": [
    {
      "id": "cert-abc123",
      "name": "sm-hsm-client-cert",
      "health_state": "valid"
    }
  ],
  "ha_groups": [
    {
      "id": "ee52ebb6-1728-4580-8ede-13f6504e3ae0",
      "name": "prod-ha-group",
      "health_state": "healthy"
    }
  ],
  "paths": [
    {
      "id": "fa3d1234-0000-0000-0000-000000000001",
      "name": "hsm-node-1",
      "health_state": "healthy",
      "server_cas": [
        {
          "id": "sca-abc123",
          "name": "hsm1-server-ca",
          "health_state": "valid"
        }
      ]
    }
  ]
}
```
{: codeblock}

When `health_state` is `healthy`, the HSM connection is ready. Continue to creating HSM-backed managed keys.

#### Using Terraform
{: #verifying-destination-health-terraform}
{: terraform}

```terraform
data "ibm_sm_hsm_destination_health" "sm_hsm_destination_health" {
  instance_id    = "<instance_id>"
  destination_id = "<destination_id>"
}
```
{: codeblock}

The following JSON shows an example health response:

```json
{
  "destination_id": "b49ad385-0cb7-3694-a71c-2579d6e94b02",
  "health_state": "healthy",
  "health_as_of": "2026-11-04T12:00:00Z",
  "client_certificates": [
    {
      "id": "cert-abc123",
      "name": "sm-hsm-client-cert",
      "health_state": "valid"
    }
  ],
  "ha_groups": [
    {
      "id": "ee52ebb6-1728-4580-8ede-13f6504e3ae0",
      "name": "prod-ha-group",
      "health_state": "healthy"
    }
  ],
  "paths": [
    {
      "id": "fa3d1234-0000-0000-0000-000000000001",
      "name": "hsm-node-1",
      "health_state": "healthy",
      "server_cas": [
        {
          "id": "sca-abc123",
          "name": "hsm1-server-ca",
          "health_state": "valid"
        }
      ]
    }
  ]
}
```
{: codeblock}

When `health_state` is `healthy`, the HSM connection is ready. Continue to creating HSM-backed managed keys.

## Creating HSM-backed managed keys in Vault
{: #creating-hsm-backed-managed-keys}

A managed key in Vault defines a reference to an encryption or signing key stored inside a PKCS#11 hardware security module. Vault communicates with the HSM using the configured token label and credentials, but never accesses or extracts the private key material. Create one managed key for the root CA, and a second managed key for the intermediate CA.

### Creating the root CA managed key
{: #creating-root-managed-key}
{: api}

Create a managed key object in Vault that points to the root CA key inside the Thales Luna HSM HA group. The key is generated within the HSM on first use.

```sh
curl -s -X POST "<vault_url>/v1/sys/managed-keys/pkcs11/luna-ha-key" \
  -H "X-Vault-Token: <admin_token>" \
  -H "X-Vault-Namespace: admin" \
  -H "Content-Type: application/json" \
  -d '{
    "library": "luna",
    "token_label": "prod_virtual_token",
    "pin": "<partition_pin>",
    "key_label": "luna-ha-key",
    "key_bits": 4096,
    "mechanism": "0x0001",
    "allow_generate_key": true,
    "allow_store_key": true,
    "any_mount": false
  }'
```
{: codeblock}

| Field | Description |
|---|---|
| `library` | The name of the Luna PKCS#11 library that is configured in Vault. Use `luna`. |
| `token_label` | The `group_label` of the HA group. |
| `pin` | The PIN of the HSM partition (Crypto Officer). The API never returns the PIN. |
| `key_label` | The label of the key in the HSM. |
| `mechanism` | `0x0001` for RSA. For an EC key, use `0x1041`, add `"curve": "P-256"`, and omit `key_bits`. |
| `allow_generate_key` | Set to `true` to create the key in the HSM on first use. To reuse an existing HSM key, set to `false` and set `key_label` to the label of that key. |
| `any_mount` | When `false`, a mount must list this key in `allowed_managed_keys` before the mount can use it. |
{: caption="Managed key parameters" caption-side="bottom"}

A successful request returns `HTTP 204` with an empty body. The request saves the key configuration only. The key itself is generated in the HSM on first use.

#### Testing key signing capability
{: #testing-key-can-sign}
{: api}

Verify that Vault can successfully connect to the HSM, authenticate to the partition, and perform a test signing operation using the configured managed key. This step is optional.

```sh
curl -s -X POST "<vault_url>/v1/sys/managed-keys/pkcs11/luna-ha-key/test/sign" \
  -H "X-Vault-Token: <admin_token>" \
  -H "X-Vault-Namespace: admin"
```
{: codeblock}

`HTTP 204` indicates that Vault connected to the HSM, authenticated, and completed a signing operation. The request can take 10 - 35 seconds because it communicates with the HSM. To list the managed keys, send a `GET <vault_url>/v1/sys/managed-keys/pkcs11?list=true` request.

If the request fails immediately with `slot not found; available slots are []` or `CKR_TOKEN_NOT_PRESENT`, Vault cannot connect to the HSM. Verify the destination health.
{: tip}

## Configuring the PKI secrets engine and creating a root CA
{: #configuring-pki-engine-root-ca}

The Vault PKI secrets engine automates the generation and lifecycle management of X.509 certificates. In this phase, you mount the PKI engine, associate it with the HSM root managed key, and generate a self-signed root CA certificate. The steps use the Vault HTTP API. For more information about the PKI secrets engine and its API, see the [Vault PKI secrets engine documentation](https://developer.hashicorp.com/vault/docs/secrets/pki){: external} and the [Vault API documentation](https://developer.hashicorp.com/vault/api-docs){: external}.

### Enabling the PKI secrets engine
{: #enabling-pki-engine}
{: api}

Enable the PKI secrets engine at a dedicated mount path (for example, `pki_ha`) in your Vault Dedicated instance.

```sh
curl -s -X POST "<vault_url>/v1/sys/mounts/pki_ha" \
  -H "X-Vault-Token: <admin_token>" \
  -H "X-Vault-Namespace: admin" \
  -H "Content-Type: application/json" \
  -d '{"type": "pki"}'
```
{: codeblock}

### Permitting the PKI mount to use the managed key
{: #allowing-mount-to-use-managed-key}
{: api}

Tune the PKI mount configuration to allow it to use the `luna-ha-key` managed key and set the maximum lease time-to-live (TTL) for issued certificates.

```sh
curl -s -X POST "<vault_url>/v1/sys/mounts/pki_ha/tune" \
  -H "X-Vault-Token: <admin_token>" \
  -H "X-Vault-Namespace: admin" \
  -H "Content-Type: application/json" \
  -d '{"max_lease_ttl": "87600h", "allowed_managed_keys": ["luna-ha-key"]}'
```
{: codeblock}

- `allowed_managed_keys` controls which keys the mount can use. If the key is not listed, generating the root CA is refused.
- `max_lease_ttl` of `87600h` (10 years) is the longest certificate lifetime that this mount can issue.

### Generating the root CA certificate from the HSM key
{: #generating-root-ca-from-hsm-key}
{: api}

Generate the root CA certificate by using the HSM managed key. Vault issues the generation request to the HSM, and the HSM creates the private key internally and returns the public certificate.

```sh
curl -s -X POST "<vault_url>/v1/pki_ha/root/generate/kms" \
  -H "X-Vault-Token: <admin_token>" \
  -H "X-Vault-Namespace: admin" \
  -H "Content-Type: application/json" \
  -d '{"common_name": "root-ca", "managed_key_name": "luna-ha-key", "ttl": "87600h"}'
```
{: codeblock}

- The request takes approximately 35 seconds. If the key does not yet exist in the HSM, the key is created during this request.
- The response includes `data.certificate`, `data.issuer_id`, and `data.key_id`. The response does not include a private key because the key is in the HSM.
- A warning about missing AIA information is expected until the CA and CRL URLs are set.

Run this task only once. Each request creates a new root issuer.
{: important}

### Exporting the root CA certificate
{: #reading-root-certificate}
{: api}

Export the public root CA certificate to distribute as the trust anchor for your applications and clients.

```sh
curl -s "<vault_url>/v1/pki_ha/ca/pem" \
  -H "X-Vault-Namespace: admin" > root.crt
```
{: codeblock}

The root certificate is the public trust anchor and does not require protected storage. If an intermediate CA is not created, go to [Issuing and verifying certificates](#issuing-and-verifying-certificates) and replace `pki_int` with `pki_ha` in the paths.

## Creating an intermediate CA
{: #creating-intermediate-ca}

In production environments, best security practices recommend using an intermediate CA to sign and issue leaf certificates while keeping the root CA offline or reserved strictly for signing subordinate CAs. In this phase, you create a separate intermediate CA backed by its own dedicated HSM key. For more information about the PKI secrets engine and its API, see the [Vault PKI secrets engine documentation](https://developer.hashicorp.com/vault/docs/secrets/pki){: external} and the [Vault API documentation](https://developer.hashicorp.com/vault/api-docs){: external}.

### Creating the intermediate CA managed key
{: #creating-intermediate-managed-key}
{: api}

Use the same request as for the root managed key, but with a different name and `key_label`. Do not reuse the root key.

```sh
curl -s -X POST "<vault_url>/v1/sys/managed-keys/pkcs11/luna-ha-int-key" \
  -H "X-Vault-Token: <admin_token>" \
  -H "X-Vault-Namespace: admin" \
  -H "Content-Type: application/json" \
  -d '{
    "library": "luna",
    "token_label": "prod_virtual_token",
    "pin": "<partition_pin>",
    "key_label": "luna-ha-int-key",
    "key_bits": 4096,
    "mechanism": "0x0001",
    "allow_generate_key": true,
    "allow_store_key": true,
    "any_mount": false
  }'
```
{: codeblock}

### Enabling and tuning the intermediate PKI mount
{: #enabling-tuning-intermediate-mount}
{: api}

Mount the intermediate PKI secrets engine at `pki_int` and configure its allowed managed keys and maximum lease TTL.

```sh
curl -s -X POST "<vault_url>/v1/sys/mounts/pki_int" \
  -H "X-Vault-Token: <admin_token>" \
  -H "X-Vault-Namespace: admin" \
  -H "Content-Type: application/json" \
  -d '{"type": "pki"}'

curl -s -X POST "<vault_url>/v1/sys/mounts/pki_int/tune" \
  -H "X-Vault-Token: <admin_token>" \
  -H "X-Vault-Namespace: admin" \
  -H "Content-Type: application/json" \
  -d '{"max_lease_ttl": "43800h", "allowed_managed_keys": ["luna-ha-int-key"]}'
```
{: codeblock}

The intermediate TTL (`43800h`, 5 years) must not exceed the root TTL. List only `luna-ha-int-key` in `allowed_managed_keys`.

### Generating the intermediate CA CSR
{: #generating-intermediate-csr}
{: api}

Generate a Certificate Signing Request (CSR) for the intermediate CA using the intermediate HSM managed key.

```sh
curl -s -X POST "<vault_url>/v1/pki_int/intermediate/generate/kms" \
  -H "X-Vault-Token: <admin_token>" \
  -H "X-Vault-Namespace: admin" \
  -H "Content-Type: application/json" \
  -d '{"common_name": "intermediate-ca", "managed_key_name": "luna-ha-int-key"}'
```
{: codeblock}

The response contains `data.csr`.

### Signing the intermediate CSR with the root CA
{: #signing-csr-with-root-ca}
{: api}

Submit the intermediate CSR to the root CA mount (`pki_ha`) to sign the intermediate certificate by using the root key stored in the HSM.

Send this request to the root mount, `pki_ha`. The root key signs inside the HSM.

```sh
curl -s -X POST "<vault_url>/v1/pki_ha/root/sign-intermediate" \
  -H "X-Vault-Token: <admin_token>" \
  -H "X-Vault-Namespace: admin" \
  -H "Content-Type: application/json" \
  -d '{"csr": "<data.csr from the previous task>", "common_name": "intermediate-ca", "ttl": "43800h"}'
```
{: codeblock}

The response contains `data.certificate` (the intermediate certificate) and `data.issuing_ca` (the root certificate).

### Importing the signed intermediate CA certificate
{: #importing-signed-intermediate-certificate}
{: api}

Import the signed certificate back into the intermediate PKI mount (`pki_int`) to complete the intermediate CA setup.

```sh
curl -s -X POST "<vault_url>/v1/pki_int/intermediate/set-signed" \
  -H "X-Vault-Token: <admin_token>" \
  -H "X-Vault-Namespace: admin" \
  -H "Content-Type: application/json" \
  -d '{"certificate": "<data.certificate from the previous task>"}'
```
{: codeblock}

The `pki_int` mount is a functioning CA with its key stored in the HSM. If Vault cannot locate the parent of the issuer, send the intermediate certificate followed by the root certificate in `certificate`.

## Issuing and verifying X.509 certificates
{: #issuing-and-verifying-certificates}
{: api}

After configuring the CA hierarchy, you can configure issuance endpoints, define role-based access rules, issue dynamic leaf certificates on demand, and cryptographically verify the certificate trust chain.

### Configuring CA and CRL URLs
{: #setting-ca-and-crl-urls}
{: api}

Set the URLs before issuing certificates because the URLs are written into each certificate when it is issued:

```sh
curl -s -X POST "<vault_url>/v1/pki_int/config/urls" \
  -H "X-Vault-Token: <admin_token>" \
  -H "X-Vault-Namespace: admin" \
  -H "Content-Type: application/json" \
  -d '{
    "issuing_certificates": "<vault_url>/v1/admin/pki_int/ca",
    "crl_distribution_points": "<vault_url>/v1/admin/pki_int/crl"
  }'
```
{: codeblock}

Use the `/v1/admin/...` form. Clients that retrieve these links do not send the namespace header, so the namespace must be part of the path.
{: note}

### Creating a PKI issuance role
{: #creating-a-role}
{: api}

A role defines the rules for the certificates that can be issued.

```sh
curl -s -X POST "<vault_url>/v1/pki_int/roles/example-dot-com" \
  -H "X-Vault-Token: <admin_token>" \
  -H "X-Vault-Namespace: admin" \
  -H "Content-Type: application/json" \
  -d '{"allowed_domains": "example.com", "allow_subdomains": true, "max_ttl": "720h"}'
```
{: codeblock}

This role allows `example.com` and `*.example.com` for up to 30 days. A request for any other domain is refused.

### Issuing a dynamic X.509 certificate
{: #issuing-a-certificate}
{: api}

Issue a certificate for your application against the configured role. The intermediate CA signs the request by using its key in the HSM, and the generated certificate, private key, and CA chain are returned:

```sh
curl -s -X POST "<vault_url>/v1/pki_int/issue/example-dot-com" \
  -H "X-Vault-Token: <admin_token>" \
  -H "X-Vault-Namespace: admin" \
  -H "Content-Type: application/json" \
  -d '{"common_name": "test.example.com", "ttl": "24h"}' | tee leaf.json | jq '.data | {serial_number, expiration}'

jq -r .data.certificate leaf.json > test.example.com.crt
jq -r .data.private_key leaf.json > test.example.com.key
jq -r '.data.ca_chain[]' leaf.json > ca-chain.crt
```
{: codeblock}

- Each issuance request takes approximately 6 seconds because the CA signing operation is performed in the HSM.
- Use short-lived certificates, such as 24 hours, to reduce the need for revocation.

Save `data.private_key` immediately. The private key of the certificate is generated in software and returned only once. Vault does not store it.
{: important}

### Verifying the X.509 certificate chain
{: #verifying-certificate-chain}
{: api}

Verify that the issued leaf certificate links cryptographically to the intermediate and root CA certificates.

```sh
openssl verify -CAfile root.crt -untrusted ca-chain.crt test.example.com.crt
openssl x509 -in test.example.com.crt -noout -subject -issuer
```
{: codeblock}

The following output shows a successful verification:

```text
test.example.com.crt: OK
subject=CN=test.example.com
issuer=CN=intermediate-ca
```
{: screen}

`OK` means that the leaf, intermediate, and root certificates link correctly. Distribute only `root.crt` as the trust anchor. Servers present the leaf certificate and the intermediate certificate.

## Managing the HSM destination lifecycle
{: #managing-hsm-destination}

After your HSM destination is operational, perform regular lifecycle management tasks such as rotating server and client certificates, resetting failed connection paths, or deprovisioning unused resources.

### Rotating server CA certificates
{: #rotating-server-cas}

Rotate the CA certificate of the HSM appliance before it expires, or when replacing server trust certificates:

- **Rate limit:** 5 create, update, and apply requests per instance per minute. For more information, see [Rate limits](#hsm-rate-limits).

1. Add the new CA certificate by using `POST .../server_cas`.
2. Activate the new CA by using `PATCH .../server_cas/{id}` with `{"status": "active"}`. The previous CA is set to inactive.
3. Apply the configuration again by using `POST .../apply`.

### Rotating mTLS client certificates
{: #rotating-client-certificates}

Periodically rotate the mTLS client certificate used by {{site.data.keyword.secrets-manager_short}} to authenticate to your HSM appliances.

- **Rate limit:** 5 create, update, and apply requests per instance per minute. For more information, see [Rate limits](#hsm-rate-limits).

1. Create a client certificate and CSR by using `POST .../client_certificates`.
2. Sign the CSR with a CA that is registered on the HSM, and register the new client on the HSM.
3. Upload the signed certificate and activate it by using `PATCH .../client_certificates/{id}` with `{"signed_cert": "...", "status": "active"}`.
4. Apply the configuration again by using `POST .../apply`.

### Resetting a path
{: #resetting-hsm-path}

If a path enters the `approval_declined`, `crn_already_in_use`, or `vpe_provisioning_failed` state, reset the path to `pending_account_policy` and retry the provisioning.

- **Rate limit:** 5 requests per instance per minute.

#### Using the CLI
{: #resetting-hsm-path-cli}
{: cli}

```sh
ibmcloud secrets-manager-instance-management hsm-path-reset \
  --instance-id <instance_id> \
  --destination-id <destination_id> \
  --path-id <path_id>
```
{: codeblock}

#### Using the API
{: #resetting-hsm-path-api}
{: api}

```http
POST /v2/instances/{instance_id}/hsm_destinations/{destination_id}/paths/{path_id}/reset
```
{: codeblock}

#### Using Terraform
{: #resetting-hsm-path-terraform}
{: terraform}

```terraform
resource "ibm_sm_hsm_path_reset" "path_reset" {
  instance_id    = "<instance_id>"
  destination_id = "<destination_id>"
  path_id        = "<path_id>"
}
```
{: codeblock}

### Deleting HSM destination resources
{: #deleting-hsm-resources}

- **Rate limit:** 5 delete requests per instance per minute.

All delete operations in the HSM destination API are permanent. Records are permanently removed from the database, and the associated infrastructure is deprovisioned.
{: important}

### HSM destination API rate limits
{: #hsm-rate-limits}
{: api}

The {{site.data.keyword.secrets-manager_short}} Instance Management API enforces rate limits on HSM destination operations to prevent resource exhaustion and ensure consistent service performance across instances. If a rate limit is exceeded, the API returns HTTP 429; wait for the next minute before retrying the request.

| Request type | Requests | Rate limit |
|---|---|---|
| Apply | `POST .../apply` | 5 requests per instance per minute |
| Create, update, build, reset, and health check | All `POST` and `PATCH` requests | 5 requests per instance per minute |
| Delete | All `DELETE` requests | 5 requests per instance per minute |
| List and get | All `GET` requests, including retrieving the destination health | 100 requests per instance per minute |
{: caption="HSM destination API rate limits" caption-side="bottom"}

For the number of resources that are allowed for each destination, see [HSM destination resources](#hsm-destination-resources).

## Reference for path lifecycle and health states
{: #path-lifecycle-and-health-states}

Use the following reference tables to understand the provisioning states of HSM paths and the overall operational health states of your HSM destination.

### Path provisioning lifecycle states
{: #path-lifecycle-states}

The `provisioning_state` field of a path can have the following values:

| State | Description |
|---|---|
| `pending_server_ca` | The path is created. It is waiting for a server CA certificate to be uploaded and activated. |
| `pending_account_policy` | The server CA is active. The path is waiting for authorization of the {{site.data.keyword.secrets-manager_short}} account ID in VPC Private Path Service. |
| `provisioning` | The VPE provisioning job is running. |
| `pending_approval` | The VPE connection is created in the VPC and is waiting for approval on the Private Path service gateway. |
| `completed` | The VPE is connected and stable. The path is ready for traffic. |
| `approval_declined` | The connection was rejected in VPC Private Path Service. Use `POST /reset` to retry. |
| `crn_already_in_use` | The CRN of the Private Path service gateway is already bound to another {{site.data.keyword.secrets-manager_short}} instance in the same region. CRNs cannot be shared across instances. Provision a Private Path service gateway in the VPC, update the `crn` of this path by using `PATCH`, and then send a `POST /reset` request to retry. |
| `vpe_provisioning_failed` | The infrastructure provisioning failed. Use `POST /reset` to retry. |
{: caption="Path provisioning lifecycle states" caption-side="bottom"}

### HSM destination health states
{: #hsm-health-states}

The destination health state aggregates the health of all associated client certificates, server CAs, network paths, and HA groups.

The `health_state` field can have the following values:

| State | Description |
|---|---|
| `healthy` | All active components are reachable and responsive. |
| `degraded` | At least one HA member is reachable, but one or more secondary paths or nodes failed. |
| `unhealthy` | The destination is configured, but all HA groups (excluding groups in the `not_configured` state) are unhealthy or unknown. |
| `not_configured` | The required prerequisites (active client certificate, active server CA, and path VPE) are incomplete. |
| `evaluating` | A live health check (`POST /health`) is running. |
| `in_progress` | A configuration apply (`POST /apply`) is running. |
| `unknown` | The initial state before the first health check, or the state after an unrecoverable failure. |
{: caption="Destination health states" caption-side="bottom"}

## IAM permissions and Activity Tracker events
{: #iam-actions-and-activity-tracker-events}

Manage access to HSM destination resources by using {{site.data.keyword.iamlong}} roles, and audit operational activity by using {{site.data.keyword.atracker_full_notm}} events.

All HSM destination operations require the **Manager** service role on the {{site.data.keyword.secrets-manager_short}} instance. The operation that you run determines which {{site.data.keyword.atracker_full_notm}} event is generated, as shown in the following table. All HSM resources (destinations, paths, server CAs, client certificates, and HA groups) use the same actions.

| Operation | Required IAM role | Activity Tracker action name |
|---|---|---|
| Create an HSM resource: destination, path, server CA, client certificate, or HA group | Manager | `secrets-manager.hsm-destination.create` |
| Apply the configuration, run a destination health check, build a path, run a path health check, or reset a path (all `POST` requests) | Manager | `secrets-manager.hsm-destination.create` |
| Get a single HSM resource, or get the destination health snapshot (`GET`) | Manager | `secrets-manager.hsm-destination.read` |
| Update an HSM resource, including activating a server CA or client certificate (`PATCH`) | Manager | `secrets-manager.hsm-destination.update` |
| Delete an HSM resource (`DELETE`) | Manager | `secrets-manager.hsm-destination.delete` |
| List HSM destinations, paths, server CAs, client certificates, or HA groups | Manager | `secrets-manager.hsm-destinations.list` |
{: caption="IAM roles and Activity Tracker events for HSM destinations" caption-side="bottom"}

## Troubleshooting HSM destinations and managed keys
{: #hsm-troubleshooting}

You try to configure or use an HSM destination or managed key in a {{site.data.keyword.secrets-manager_full}} (Vault Dedicated plan) instance, but connection or cryptographic signing operations fail.

When you attempt to connect your {{site.data.keyword.secrets-manager_short}} Vault Dedicated instance to your Hardware Security Module (HSM), create an HSM-backed certificate authority, or sign certificates, the HSM destination shows an unhealthy or degraded state, or operations fail with errors such as:

```plaintext
slot not found
CKR_PIN_INCORRECT
PrivateKey doesn't match parent's PublicKey
```
{: screen}

In the Vault Dedicated plan, your managed Vault Enterprise cluster connects to your customer-hosted Luna HSM over a Private Path Network Load Balancer (PPNLB). This issue can occur for any of the following reasons:

- The PPNLB listener port or firewall rules are misconfigured.
- The Luna client cannot discover HSM slots or find matching HA group token labels.
- The partition Crypto Officer (CO) PIN is incorrect or its initial password flag has expired.
- Member partitions in an HA group were initialized with different cloning domains.
- An active certificate authority (CA) in the PKI secrets engine was configured with one HSM key, but the managed key was rotated or overwritten on the HSM.

Review the specific error or symptom that you are encountering, and follow the corresponding resolution steps.

1. [HSM shows unreachable or reports `slot not found; available slots are []`](#hsm-troubleshooting-slots-empty)
2. [Error reports `slot not found; available slots are [0]`](#hsm-troubleshooting-slot-zero)
3. [Authentication fails with `pkcs11: 0xA0: CKR_PIN_INCORRECT`](#hsm-troubleshooting-pin-incorrect)
4. [Authentication fails with `pkcs11: 0xA3: CKR_PIN_EXPIRED`](#hsm-troubleshooting-pin-expired)
5. [HA replication fails with `0x40: CKR_ENCRYPTED_DATA_INVALID`](#hsm-troubleshooting-cloning-domain)
6. [Certificate signing fails with `PrivateKey doesn't match parent's PublicKey`](#hsm-troubleshooting-key-mismatch)

### HSM shows unreachable or reports slot not found; available slots are []
{: #hsm-troubleshooting-slots-empty}

The error `slot not found; available slots are []` means that the Luna client in the Vault cluster cannot connect to the HSM, so no slots are discovered.

1. Check the destination health. For more information, see [Verifying the HSM destination health status](#verifying-destination-health).
2. Verify that the path is in the `completed` state, and that the server CA and the client certificate are active.
3. Verify that the PPNLB listener and the Private Path service gateway use TCP port 1792, and that the HSM has network access (NTLS) enabled on that port.
4. Verify that the security groups and network ACLs on the PPNLB and ALB allow TCP port 1792 traffic to the HSM.
5. Verify that the {{site.data.keyword.secrets-manager_short}} client certificate is registered on the HSM.
6. After you correct the configuration, apply the configuration to the Vault Dedicated cluster again, and then check the destination health.

### Error reports slot not found; available slots are [0]
{: #hsm-troubleshooting-slot-zero}

The error `slot not found; available slots are [0]` means that the Luna client connected to the HSM, but it cannot find a slot or token that matches the label that you specified.

1. Verify that the `token_label` of the managed key exactly matches the `group_label` of the HA group. The label is case-sensitive.
2. Verify that the HA group exists, that it contains the correct member serials, and that the configuration was applied to the cluster after you created the HA group.
3. Verify on the HSM that the partition is assigned to the {{site.data.keyword.secrets-manager_short}} client.
4. If you changed the HA group, apply the configuration again, and then retry the operation.

### Authentication fails with pkcs11: 0xA0: CKR_PIN_INCORRECT
{: #hsm-troubleshooting-pin-incorrect}

The `pin` value that is used by the managed key does not match the Crypto Officer (CO) PIN of the HSM partition.

1. Verify the CO PIN of the partition on the HSM.
2. Update the managed key with the correct `pin`.
3. Retry the operation.

Repeated attempts with an incorrect PIN might lock the partition on the HSM. Verify the PIN before you retry.
{: important}

### Authentication fails with pkcs11: 0xA3: CKR_PIN_EXPIRED
{: #hsm-troubleshooting-pin-expired}

The CO password of the partition is still the initial password, which must be changed before the partition can be used for cryptographic operations.

1. On the HSM, change the CO password of the partition by using the Luna administration tools. For more information, see the documentation for your Thales Luna HSM.
2. Update the managed key with the new `pin`.
3. Retry the operation.

### HA replication fails with 0x40: CKR_ENCRYPTED_DATA_INVALID
{: #hsm-troubleshooting-cloning-domain}

The member partitions of the HA group were initialized with different cloning domains. Key material can be replicated between HA group members only if all partitions share the same cloning domain.

1. Verify the cloning domain of each member partition on the HSM.
2. Initialize the member partitions with the same cloning domain.

    Initializing a partition erases its contents. Back up any keys that you need before you initialize a partition.
    {: important}

3. Recreate the HA group with the member serials, and apply the configuration to the cluster again.
4. Retry the operation.

### Certificate signing fails with PrivateKey doesn't match parent's PublicKey
{: #hsm-troubleshooting-key-mismatch}

The active CA in the PKI secrets engine was configured with one HSM key, but the managed key on the HSM was rotated or overwritten. The key that is now on the HSM no longer matches the public key in the CA certificate.

1. If you have a backup of the original key, restore it on the HSM.
2. If the original key cannot be restored, create a new managed key and a new CA, and then issue new certificates from the new CA. For more information, see [Creating HSM-backed managed keys in Vault](#creating-hsm-backed-managed-keys).
3. Retry the signing operation.

To prevent this issue, do not rotate or overwrite a key on the HSM while a CA that uses it is active.
{: tip}

If the problem persists, contact {{site.data.keyword.cloud_notm}} support.
