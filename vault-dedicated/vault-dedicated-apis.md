---

copyright:
  years: 2026
lastupdated: "2026-12-07"

keywords: Secrets Manager, Vault Dedicated, API, CLI, Terraform, admin tokens, instance details, wrapped token, destinations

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

# Instance Management API reference
{: #vault-dedicated-apis}

Use the {{site.data.keyword.secrets-manager_full}} instance management API, CLI, or Terraform to manage Vault Dedicated plan instances. For Vault runtime operations, use the HashiCorp Vault API, CLI, or Terraform provider.
{: shortdesc}

For the interactive API reference with SDK examples, see the [Instance Management API reference](https://{DomainName}/docs/apis/secrets-manager-instance-management/secrets-manager-instance-management-v2){: external}.
{: tip}

## {{site.data.keyword.secrets-manager_short}} Instance Management API
{: #ibm-cloud-instance-management-api}

The {{site.data.keyword.secrets-manager_short}} instance management API provides control plane operations for managing your Vault Dedicated service instances. These APIs allow you to retrieve instance metadata, manage admin tokens, manage outbound connectivity destinations, and configure instance settings.

### Authentication
{: #api-authentication}

All API requests require authentication using an {{site.data.keyword.cloud_notm}} IAM token. Include your IAM token in the `Authorization` header of each request:

```sh
Authorization: Bearer {iam_token}
```
{: codeblock}

For information on generating IAM tokens, see [Creating an IAM access token for a user or service ID](/docs/iam?topic=iam-iamtoken_from_apikey).

### Base URL
{: #api-base-url}

The base URL for the Instance Management API is the control plane service endpoint for your instance. You can find this endpoint in the **Endpoints** page of your Secrets Manager service dashboard.

```
https://{region}.secrets-manager.cloud.ibm.com
```
{: codeblock}

Replace `{region}` with the region where your instance is deployed (for example, `us-south`, `eu-de`).

### Getting instance details from the CLI
{: #get-instance-details-cli}
{: cli}

To retrieve the details of your Vault Dedicated instance by using the {{site.data.keyword.cloud_notm}} CLI, run the following command.

```sh
ibmcloud secrets-manager-instance-management instance-details --id {instance_id}
```
{: pre}

### Getting instance details with the API
{: #get-instance-details-api}
{: api}

Retrieve detailed information about your Vault Dedicated instance.

#### Request
{: #get-instance-request}

```sh
GET /v2/instances/{id}
```
{: codeblock}

#### Example request
{: #get-instance-example-request}

```sh
curl -X GET \
  -H "Authorization: Bearer {iam_token}" \
  -H "Accept: application/json" \
  "https://{region}.secrets-manager.cloud.ibm.com/v2/instances/{id}"
```
{: codeblock}

#### Response
{: #get-instance-response}

The response includes the following information:

- **id**: The instance ID (UUID)
- **name**: The instance name
- **instance_crn**: The instance CRN identifier
- **plan**: The instance plan name (`dedicated`)
- **vault_cluster**: Vault cluster information, including `status` (`healthy`, `sealed`, or `not_initialized`) and `version`
- **endpoints**: Public and private endpoint URLs, each containing `vault_api` and `vault_ui` fields
- **encryption**: Key management service configuration, including `mode` (`service_managed` or `customer_managed`), and optionally `provider` and `key_crn` for customer-managed encryption

#### Example response
{: #get-instance-example-response}

```json
{
  "id": "bfc50c2e-d66d-4f37-9ccf-9713f8325b39",
  "name": "my-vault-dedicated-instance",
  "instance_crn": "crn:v1:bluemix:public:secrets-manager:us-south:a/...:bfc50c2e-d66d-4f37-9ccf-9713f8325b39::",
  "plan": "dedicated",
  "vault_cluster": {
    "status": "healthy",
    "version": "2.0.4"
  },
  "endpoints": {
    "public": {
      "vault_api": "https://bfc50c2e-d66d-4f37-9ccf-9713f8325b39.us-south.secrets-manager.appdomain.cloud",
      "vault_ui": "https://bfc50c2e-d66d-4f37-9ccf-9713f8325b39.us-south.secrets-manager.appdomain.cloud/ui"
    },
    "private": {
      "vault_api": "https://private.bfc50c2e-d66d-4f37-9ccf-9713f8325b39.us-south.secrets-manager.appdomain.cloud",
      "vault_ui": "https://private.bfc50c2e-d66d-4f37-9ccf-9713f8325b39.us-south.secrets-manager.appdomain.cloud/ui"
    }
  },
  "encryption": {
    "mode": "service_managed"
  },
  "href": "https://us-south.secrets-manager.cloud.ibm.com/v2/instances/bfc50c2e-d66d-4f37-9ccf-9713f8325b39"
}
```
{: codeblock}

### Getting instance details with Terraform
{: #instance-details-terraform}
{: terraform}

To get the details of a Vault Dedicated instance with Terraform, use the `ibm_sm_instance` data source.

```terraform
data "ibm_sm_instance" "sm_instance" {
  instance_id = "bfc50c2e-d66d-4f37-9ccf-9713f8325b39"
}
```
{: codeblock}

After your data source is created, you can reference its attributes. For example, to get the public Vault API endpoint:

```
data.ibm_sm_instance.sm_instance.endpoints.0.public.0.vault_api
```
{: codeblock}

### Generating an admin token from the CLI
{: #generate-admin-token-cli}
{: cli}

#### Plain admin token
{: #generate-plain-admin-token-cli}

Generate a plain Vault admin token by using the {{site.data.keyword.cloud_notm}} CLI.

```sh
ibmcloud secrets-manager-instance-management admin-token-create --id {instance_id}
```
{: pre}

The command returns the Vault admin token. The token is valid for an hour and is non-renewable. Store it securely and revoke it as soon as you no longer need it.

#### Wrapped admin token (for Vault Web UI login)
{: #generate-wrapped-admin-token-cli}

Generate a response-wrapped token. For example, to open the Vault Web UI from a script or automated workflow without exposing the real admin token, pass the `--response-wrapping` flag.

```sh
ibmcloud secrets-manager-instance-management admin-token-create \
  --id {instance_id} \
  --response-wrapping true
```
{: pre}

The command returns a short-lived wrapping token (valid for 30 seconds) instead of the real admin token. To open the Vault Web UI with this token, navigate to the following URL in your browser:

```
https://{vault_ui_endpoint}/ui/vault/auth?wrapped_token={wrapping_token}
```
{: codeblock}

Replace `{vault_ui_endpoint}` with the `vault_ui` value from your instance endpoints and `{wrapping_token}` with the value returned by the command. The Vault UI automatically unwraps the token and establishes an authenticated session. The wrapping token is single-use and expires after 30 seconds.

The Vault session is backed by a 1-hour, non-renewable admin token. The Vault Web UI automatically logs you out when this token expires. To start a new session, generate a new wrapped token and navigate to the URL again.
{: note}

### Generating an admin token with the API
{: #generate-admin-token-api}
{: api}

The `POST /v2/instances/{id}/admintokens` endpoint supports two modes controlled by the optional `response_wrapping` field in the request body.

#### Request
{: #generate-token-request}

```sh
POST /v2/instances/{id}/admintokens
```
{: codeblock}

#### Plain admin token
{: #generate-plain-admin-token-api}

Omit the request body, send an empty object `{}`, or set `response_wrapping` to `false` to receive the plain admin token. The token is valid for an hour and is non-renewable.

**Example request**

```sh
curl -X POST \
  -H "Authorization: Bearer {iam_token}" \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -d '{}' \
  "https://{region}.secrets-manager.cloud.ibm.com/v2/instances/{id}/admintokens"
```
{: codeblock}

**Example response**

A successful request returns HTTP `201 Created`:

```json
{
  "token": "hvs.CAESIJ..."
}
```
{: codeblock}

#### Wrapped admin token (for Vault Web UI login)
{: #generate-wrapped-admin-token-api}

Set `response_wrapping` to `true` to receive a response-wrapped token instead of the plain admin token. The wrapping token is single-use and expires after 30 seconds.

**Example request**

```sh
curl -X POST \
  -H "Authorization: Bearer {iam_token}" \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -d '{"response_wrapping": true}' \
  "https://{region}.secrets-manager.cloud.ibm.com/v2/instances/{id}/admintokens"
```
{: codeblock}

**Example response**

A successful request returns HTTP `201 Created`:

```json
{
  "wrapped_token": "hvs.yyy..."
}
```
{: codeblock}

To open the Vault Web UI with this token, navigate to the following URL:

```
https://{vault_ui_endpoint}/ui/vault/auth?wrapped_token={wrapped_token}
```
{: codeblock}

The Vault UI automatically calls `POST /v1/sys/wrapping/unwrap`, exchanges the wrapping token for the real admin token, and establishes an authenticated session. The wrapping token is consumed on first use.

The Vault session is backed by a 1-hour, non-renewable admin token. The Vault Web UI automatically logs you out when this token expires. To start a new session, request a new wrapped token and navigate to the URL again.
{: note}

### Generating an admin token with Terraform
{: #generate-admin-token-terraform}
{: terraform}

To generate a Vault admin token with Terraform, use the `ibm_sm_admin_token` resource. The token is valid for 1 hour, and is automatically refreshed when it is close to expiry.

```terraform
resource "ibm_sm_admin_token" "sm_admin_token" {
  instance_id = "bfc50c2e-d66d-4f37-9ccf-9713f8325b39"
}
```
{: codeblock}

After the resource is created, the token is available in the `token` attribute.

**Using the admin token**

Use the `vault_api` endpoint from the instance details response to authenticate Vault API calls:

```sh
curl -X GET \
  -H "X-Vault-Token: hvs.CAESIJ..." \
  "{vault_api_endpoint}/v1/sys/health"
```
{: codeblock}

### Revoking all admin tokens from the CLI
{: #revoke-admin-tokens-cli}
{: cli}

To revoke all active Vault admin tokens by using the {{site.data.keyword.cloud_notm}} CLI, run the following command.

```sh
ibmcloud secrets-manager-instance-management admin-tokens-delete --id {instance_id}
```
{: pre}

This operation immediately invalidates all admin tokens, requiring new tokens to be generated for future administrative access.

### Revoking all admin tokens with the API
{: #revoke-admin-tokens-api}
{: api}

Revoke all active Vault admin tokens for your instance. This operation immediately invalidates all admin tokens, requiring new tokens to be generated for future administrative access.

#### Request
{: #revoke-tokens-request}

```sh
DELETE /v2/instances/{id}/admintokens
```
{: codeblock}

#### Example request
{: #revoke-tokens-example-request}

```sh
curl -X DELETE \
  -H "Authorization: Bearer {iam_token}" \
  "https://{region}.secrets-manager.cloud.ibm.com/v2/instances/{id}/admintokens"
```
{: codeblock}

#### Response
{: #revoke-tokens-response}

A successful revocation returns a `204 No Content` status code.

### Managing destinations from the CLI
{: #manage-destinations-cli}
{: cli}

Destinations enable outbound connectivity from your Vault Dedicated instance to a supported {{site.data.keyword.cloud_notm}} Databases instance. For concepts, prerequisites, and limitations, see [Configuring outbound connectivity destinations](/docs/secrets-manager?topic=secrets-manager-vault-dedicated-destinations).

Use the following commands to manage destinations. For all command options, see the [Instance Management CLI reference](/docs/secrets-manager?topic=secrets-manager-secrets-manager-management-cli#secrets-manager-instance-management-destinations-cli).

Create a destination:

```sh
ibmcloud secrets-manager-instance-management destination-create \
  --id {instance_id} \
  --name my-postgres \
  --type ibm_cloud_database \
  --crn {database_instance_crn}
```
{: pre}

List destinations. To filter the list, add the `--state` option.

```sh
ibmcloud secrets-manager-instance-management destinations-list --id {instance_id}
```
{: pre}

Get the details and state of a destination:

```sh
ibmcloud secrets-manager-instance-management destination-details \
  --id {instance_id} \
  --destination-id {destination_id}
```
{: pre}

Update the name or description of a destination:

```sh
ibmcloud secrets-manager-instance-management destination-update \
  --id {instance_id} \
  --destination-id {destination_id} \
  --name my-postgres-updated
```
{: pre}

Delete a destination:

```sh
ibmcloud secrets-manager-instance-management destination-delete \
  --id {instance_id} \
  --destination-id {destination_id}
```
{: pre}

### Managing destinations with the API
{: #manage-destinations-api}
{: api}

Destinations enable outbound connectivity from your Vault Dedicated instance to a supported {{site.data.keyword.cloud_notm}} Databases instance. For concepts, prerequisites, and limitations, see [Configuring outbound connectivity destinations](/docs/secrets-manager?topic=secrets-manager-vault-dedicated-destinations).

The following table lists the destination operations.

| Operation | Method and path | Success response |
|---|---|---|
| Create a destination | `POST /v2/instances/{instance_id}/destinations` | `202 Accepted` |
| List destinations | `GET /v2/instances/{instance_id}/destinations` | `200 OK` |
| Get a destination | `GET /v2/instances/{instance_id}/destinations/{destination_id}` | `200 OK` |
| Update a destination | `PATCH /v2/instances/{instance_id}/destinations/{destination_id}` | `200 OK` |
| Delete a destination | `DELETE /v2/instances/{instance_id}/destinations/{destination_id}` | `202 Accepted` |
{: caption="Destination API operations" caption-side="bottom"}

To filter the list of destinations by state, add the `state` query parameter, for example `?state=failed`.

#### Creating a destination
{: #manage-destinations-api-create}

The request body requires `name`, `type` (`ibm_cloud_database`), and `crn`. The `description` field is optional.

```sh
curl -X POST \
  -H "Authorization: Bearer {iam_token}" \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "my-postgres",
    "type": "ibm_cloud_database",
    "description": "Production PostgreSQL database",
    "crn": "{database_instance_crn}"
  }' \
  "https://{region}.secrets-manager.cloud.ibm.com/v2/instances/{instance_id}/destinations"
```
{: pre}

The API returns a `202 Accepted` response and sets the destination state to `not_started` or `provisioning`. Creating a destination is asynchronous. To track progress, get the destination until the state changes to `succeeded` or `failed`.

#### Getting a destination
{: #manage-destinations-api-get}

```sh
curl -X GET \
  -H "Authorization: Bearer {iam_token}" \
  -H "Accept: application/json" \
  "https://{region}.secrets-manager.cloud.ibm.com/v2/instances/{instance_id}/destinations/{destination_id}"
```
{: pre}

#### Updating a destination
{: #manage-destinations-api-update}

Only the `name` and `description` fields can be updated. The request body is JSON Merge-Patch content.

```sh
curl -X PATCH \
  -H "Authorization: Bearer {iam_token}" \
  -H "Accept: application/json" \
  -H "Content-Type: application/merge-patch+json" \
  -d '{"name": "my-postgres-updated"}' \
  "https://{region}.secrets-manager.cloud.ibm.com/v2/instances/{instance_id}/destinations/{destination_id}"
```
{: pre}

#### Deleting a destination
{: #manage-destinations-api-delete}

```sh
curl -X DELETE \
  -H "Authorization: Bearer {iam_token}" \
  "https://{region}.secrets-manager.cloud.ibm.com/v2/instances/{instance_id}/destinations/{destination_id}"
```
{: pre}

The API returns a `202 Accepted` response and sets the destination state to `deleting`.

### Managing destinations with Terraform
{: #manage-destinations-terraform}
{: terraform}

Destinations enable outbound connectivity from your Vault Dedicated instance to a supported {{site.data.keyword.cloud_notm}} Databases instance. For concepts, prerequisites, and limitations, see [Configuring outbound connectivity destinations](/docs/secrets-manager?topic=secrets-manager-vault-dedicated-destinations).

To create, update, and delete a destination, use the `ibm_sm_destination` resource.

```terraform
resource "ibm_sm_destination" "sm_destination_instance" {
  instance_id = "bfc50c2e-d66d-4f37-9ccf-9713f8325b39"
  name        = "my-postgres"
  type        = "ibm_cloud_database"
  description = "Production PostgreSQL database"
  crn         = "<database_instance_crn>"
}
```
{: codeblock}

The `instance_id` and `crn` arguments are immutable. If you change either value, Terraform replaces the destination.

To read a single destination, use the `ibm_sm_destination` data source. To list destinations, use the `ibm_sm_destinations` data source. You can filter the list with the optional `state` argument.

```terraform
data "ibm_sm_destinations" "sm_destinations" {
  instance_id = "bfc50c2e-d66d-4f37-9ccf-9713f8325b39"
  state       = "failed"
}
```
{: codeblock}

For the full list of arguments and attributes, see the Terraform registry documentation for the [`ibm_sm_destination` resource](https://registry.terraform.io/providers/IBM-Cloud/ibm/latest/docs/resources/sm_destination){: external}, the [`ibm_sm_destination` data source](https://registry.terraform.io/providers/IBM-Cloud/ibm/latest/docs/data-sources/sm_destination){: external}, and the [`ibm_sm_destinations` data source](https://registry.terraform.io/providers/IBM-Cloud/ibm/latest/docs/data-sources/sm_destinations){: external}.

### Managing HSM destinations from the CLI
{: #manage-hsm-destinations-cli}
{: cli}

An HSM destination connects your Vault Dedicated instance to Thales Luna hardware security module (HSM) appliances over a private network link. An HSM destination has the following sub-resources: paths, server CAs, client certificates, and HA groups. For the complete setup workflow, see [Generating X.509 certificates with Vault Dedicated HSM keys](/docs/secrets-manager?topic=secrets-manager-vault-dedicated-hsm-destinations).

The following table lists the `ibmcloud secrets-manager-instance-management` commands that manage an HSM destination.

| Task | Command |
|---|---|
| Create an HSM destination | `hsm-destination-create` |
| Add a path for an HSM appliance | `hsm-path-create` |
| Upload a server CA certificate | `hsm-server-ca-create` |
| Activate a server CA certificate | `hsm-server-ca-update` |
| Provision the virtual private endpoint for a path | `hsm-path-build` |
| Reset a failed path | `hsm-path-reset` |
| Generate a client certificate and CSR | `hsm-client-certificate-create` |
| Upload and activate the signed client certificate | `hsm-client-certificate-update` |
| Create an HA group | `hsm-ha-group-create` |
| Apply the configuration to the Vault cluster | `hsm-destination-apply` |
| Get the health of an HSM destination | `hsm-destination-health-get` |
{: caption="HSM destination CLI commands" caption-side="bottom"}

#### Creating an HSM destination
{: #create-hsm-destination-cli}
{: cli}

The response contains the `account_id` that you authorize in VPC Private Path Service.

```sh
ibmcloud secrets-manager-instance-management hsm-destination-create \
  --instance-id <instance_id> \
  --name prod-hsm-destination \
  --description "Primary Thales Luna HSM destination" \
  --vendor thales_luna
```
{: pre}

#### Adding a path for an HSM appliance
{: #add-path-hsm-appliance-cli}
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

#### Uploading a server CA certificate
{: #upload-server-hsm-cli}
{: cli}

```sh
ibmcloud secrets-manager-instance-management hsm-server-ca-create \
  --instance-id <instance_id> \
  --destination-id <destination_id> \
  --path-id <path_id> \
  --name "hsm1-server-ca" \
  --certificate "$(cat server-ca.pem)"
```
{: codeblock}

#### Uploading a server CA certificate using Windows (Powershell)
{: #upload-server-hsm-windows-powershell-cli}
{: cli}

```sh
ibmcloud secrets-manager-instance-management hsm-server-ca-create `
  --instance-id <instance_id> `
  --destination-id <destination_id> `
  --path-id <path_id> `
  --name "hsm1-server-ca" `
  --certificate "$(Get-Content -Path .\server-ca.pem -Raw)"
```
{: codeblock}

#### Activating a server CA certificate
{: #activate-server-hsm-certificate-cli}
{: cli}

```sh
ibmcloud secrets-manager-instance-management hsm-server-ca-update \
  --instance-id <instance_id> \
  --destination-id <destination_id> \
  --path-id <path_id> \
  --id <server_ca_id> \
  --status active
```
{: cloudblock}

#### Provisioning the virtual private endpoint for a path
{: #provision-virtual-private-endpoint-cli}
{: cli}

```sh
ibmcloud secrets-manager-instance-management hsm-path-build \
  --instance-id <instance_id> \
  --destination-id <destination_id> \
  --path-id <path_id>
```
{: codeblock}

#### Resetting a failed path
{: #reset-failed-path-cli}
{: cli}

```sh
ibmcloud secrets-manager-instance-management hsm-path-reset \
  --instance-id <instance_id> \
  --destination-id <destination_id> \
  --path-id <path_id>
```
{: codeblock}

#### Generating a client certificate and CSR
{: #generate-client-certificate-cli}
{: cli}

```sh
ibmcloud secrets-manager-instance-management hsm-client-certificate-create \
  --instance-id <instance_id> \
  --destination-id <destination_id> \
  --name "sm-hsm-client-cert"
```
{: codeblock}

#### Uploading and activating the signed client certificate
{: #upload-activate-client-certificate-cli}
{: cli}

```sh
ibmcloud secrets-manager-instance-management hsm-client-certificate-update \
  --instance-id <instance_id> \
  --destination-id <destination_id> \
  --id <client_cert_id> \
  --signed-cert "-----BEGIN CERTIFICATE-----\nMIIDXTCCAkWg...\n-----END CERTIFICATE-----" \
  --status active
```
{: codeblock}

#### Creating an HA group
{: #create-HA-group-cli}
{: cli}

```sh
ibmcloud secrets-manager-instance-management hsm-ha-group-create \
  --instance-id <instance_id> \
  --destination-id <destination_id> \
  --name "prod-ha-group" \
  --group-label "prod_virtual_token" \
  --group-serial "11323465009866" \
  --member-serials '["123456", "123457"]'
```
{: codeblock}

#### Applying the configuration to the Vault cluster
{: #apply-configure-vault-cluster-cli}
{: cli}

```sh
ibmcloud secrets-manager-instance-management hsm-destination-apply \
  --instance-id <instance_id> \
  --id <destination_id>
```
{: codeblock}

#### Getting the health of an HSM destination
{: #generate-health-hsm-destination}
{: cli}

```sh
ibmcloud secrets-manager-instance-management hsm-destination-health-get \
  --instance-id <instance_id> \
  --id <destination_id>
```
{: codeblock}

### Managing HSM destinations with the API
{: #manage-hsm-destinations-api}
{: api}

An HSM destination connects your Vault Dedicated instance to Thales Luna hardware security module (HSM) appliances over a private network link. An HSM destination has the following sub-resources: paths, server CAs, client certificates, and HA groups. For the complete setup workflow, see [Generating X.509 certificates with Vault Dedicated HSM keys](/docs/secrets-manager?topic=secrets-manager-vault-dedicated-hsm-destinations).

The following table lists the HSM destination operations. All paths start with `/v2/instances/{instance_id}`.

| Task | Method and path |
|---|---|
| Create an HSM destination | `POST /hsm_destinations` |
| Add a path | `POST /hsm_destinations/{destination_id}/paths` |
| Upload a server CA certificate | `POST /hsm_destinations/{destination_id}/paths/{path_id}/server_cas` |
| Activate a server CA certificate | `PATCH /hsm_destinations/{destination_id}/paths/{path_id}/server_cas/{server_ca_id}` |
| Provision the virtual private endpoint | `POST /hsm_destinations/{destination_id}/paths/{path_id}/build` |
| Check the health of a path | `POST /hsm_destinations/{destination_id}/paths/{path_id}/health_check` |
| Reset a failed path | `POST /hsm_destinations/{destination_id}/paths/{path_id}/reset` |
| Generate a client certificate and CSR | `POST /hsm_destinations/{destination_id}/client_certificates` |
| Upload and activate the signed client certificate | `PATCH /hsm_destinations/{destination_id}/client_certificates/{client_cert_id}` |
| Create an HA group | `POST /hsm_destinations/{destination_id}/ha_groups` |
| Apply the configuration to the Vault cluster | `POST /hsm_destinations/{destination_id}/apply` |
| Get the health of an HSM destination | `GET /hsm_destinations/{destination_id}/health` |
{: caption="HSM destination API operations" caption-side="bottom"}

Create, update, build, reset, health check, and apply requests are limited to 5 requests per instance per minute. Get and list requests are limited to 100 requests per instance per minute. The apply operation is asynchronous and returns `202 Accepted`.
#### Creating an HSM destination
{: #create-hsm-destination-api}
{: api}

```sh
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

#### Adding a path for an HSM appliance
{: #add-path-hsm-applicance-api}
{: api}

```sh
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

#### Uploading a server CA certificate
{: #upload-server-certificate-api}
{: api}

```sh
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

#### Activating a server CA certificate
{: #activate-server-certificate-api}
{: api}

```sh
PATCH /v2/instances/{instance_id}/hsm_destinations/{destination_id}/paths/{path_id}/server_cas/{server_ca_id} HTTP/1.1
Host: {region}.secrets-manager.cloud.ibm.com
Authorization: Bearer <IAM_TOKEN>
Content-Type: application/merge-patch+json

{
  "status": "active"
}
```
{: codeblock}

#### Provisioning the virtual private endpoint for a path
{: #provision-virtual-private-endpoints-api}
{: api}

```sh
POST /v2/instances/{instance_id}/hsm_destinations/{destination_id}/paths/{path_id}/build HTTP/1.1
Host: {region}.secrets-manager.cloud.ibm.com
Authorization: Bearer <IAM_TOKEN>
```
{: codeblock}

#### Resetting a failed path
{: #reset-failed-path-api}
{: api}

```sh
POST /v2/instances/{instance_id}/hsm_destinations/{destination_id}/paths/{path_id}/reset HTTP/1.1
Host: {region}.secrets-manager.cloud.ibm.com
Authorization: Bearer <IAM_TOKEN>
```
{: codeblock}

#### Generating a client certificate and CSR
{: #generate-client-certificate-api}
{: api}

```sh
POST /v2/instances/{instance_id}/hsm_destinations/{destination_id}/client_certificates HTTP/1.1
Host: {region}.secrets-manager.cloud.ibm.com
Authorization: Bearer <IAM_TOKEN>
Content-Type: application/json

{
  "name": "sm-hsm-client-cert"
}
```
{: codeblock}

#### Uploading and activating the signed client certificate
{: #upload-activate-signed-certificate-api}
{: api}

```sh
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

#### Creating an HA group
{: #create-ha-group-api}
{: api}

```sh
POST /v2/instances/{instance_id}/hsm_destinations/{destination_id}/ha_groups HTTP/1.1
Host: {region}.secrets-manager.cloud.ibm.com
Authorization: Bearer <IAM_TOKEN>
Content-Type: application/json

{
  "name": "prod-ha-group",
  "group_label": "prod_virtual_token",
  "group_serial": "11323465009866",
  "member_serials": [
    "123456",
    "123457"
  ]
}
```
{: codeblock}

#### Applying the configuration to the Vault cluster
{: #apply-configuration-vault-cluster-api}
{: api}

```sh
POST /v2/instances/{instance_id}/hsm_destinations/{destination_id}/apply HTTP/1.1
Host: {region}.secrets-manager.cloud.ibm.com
Authorization: Bearer <IAM_TOKEN>
```
{: codeblock}

#### Getting the health of an HSM destination
{: #get-health-hsm-destination-api}
{: api}

```sh
GET /v2/instances/{instance_id}/hsm_destinations/{destination_id}/health HTTP/1.1
Host: {region}.secrets-manager.cloud.ibm.com
Authorization: Bearer <IAM_TOKEN>
```
{: codeblock}

### Managing HSM destinations with Terraform
{: #manage-hsm-destinations-terraform}
{: terraform}

An HSM destination connects your Vault Dedicated instance to Thales Luna hardware security module (HSM) appliances over a private network link. An HSM destination has the following sub-resources: paths, server CAs, client certificates, and HA groups. For the complete setup workflow, see [Generating X.509 certificates with Vault Dedicated HSM keys](/docs/secrets-manager?topic=secrets-manager-vault-dedicated-hsm-destinations).

The following table lists the Terraform resources and data sources that manage an HSM destination.

| Task | Terraform resource or data source |
|---|---|
| Create an HSM destination | `ibm_sm_hsm_destination` |
| Add a path | `ibm_sm_hsm_path` |
| Upload and activate a server CA certificate | `ibm_sm_hsm_server_ca` |
| Provision the virtual private endpoint | `ibm_sm_hsm_path_build` |
| Reset a failed path | `ibm_sm_hsm_path_reset` |
| Generate, upload, and activate a client certificate | `ibm_sm_hsm_client_certificate` |
| Create an HA group | `ibm_sm_hsm_ha_group` |
| Apply the configuration to the Vault cluster | `ibm_sm_hsm_destination_apply` |
| Get the health of an HSM destination | `ibm_sm_hsm_destination_health` (data source) |
{: caption="HSM destination Terraform resources" caption-side="bottom"}

#### Creating an HSM destination
{: #create-hsm-destination-terraform}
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

#### Adding a path for an HSM appliance
{: #add-path-hsm-application-terraform}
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

#### Uploading a server CA certificate
{: #upload-server-certficate-terraforn}
{: terraform}

```terraform
resource "ibm_sm_hsm_server_ca" "hsm_server_ca" {
  instance_id    = "<instance_id>"
  destination_id = "<destination_id>"
  path_id        = "<path_id>"
  name           = "hsm1-server-ca"

  certificate = <<-EOT
    -----BEGIN CERTIFICATE-----
    MIIDXTCCAkWg...
    -----END CERTIFICATE-----
  EOT
}
```
{: codeblock}

#### Activating a server CA certificate
{: #activate-server-certificate-terraform}
{: terraform}

```terraform
resource "ibm_sm_hsm_server_ca" "hsm_server_ca" {
  instance_id    = "<instance_id>"
  destination_id = "<destination_id>"
  path_id        = "<path_id>"
  name           = "hsm1-server-ca"

  certificate = <<-EOT
    -----BEGIN CERTIFICATE-----
    MIIDXTCCAkWg...
    -----END CERTIFICATE-----
  EOT

  status = "active"
}
```
{: codeblock}

#### Provisioning the virtual private endpoint for a path
{: #provision-virtual-private-endpoint-terraform}
{: terraform}

```terraform
resource "ibm_sm_hsm_path_build" "sm_hsm_path_build" {
  instance_id    = "<instance_id>"
  destination_id = "<destination_id>"
  path_id        = "<path_id>"
}
```
{: codeblock}

#### Resetting a failed path
{: #reset-failed-path-terraform}
{: terraform}

```terraform
resource "ibm_sm_hsm_path_reset" "path_reset" {
  instance_id    = "<instance_id>"
  destination_id = "<destination_id>"
  path_id        = "<path_id>"
}
```
{: codeblock}

#### Generating a client certificate and CSR
{: #generate-client-certification-terraform}
{: terraform}

```terraform
resource "ibm_sm_hsm_client_certificate" "sm_hsm_client_cert" {
  instance_id    = "<instance_id>"
  destination_id = "<destination_id>"
  name           = "sm-hsm-client-cert"
}
```
{: codeblock}

#### Uploading and activating the signed client certificate
{: #upload-activate-client-certificate-terraform}
{: terraform}

```terraform
resource "ibm_sm_hsm_client_certificate" "sm_hsm_client_cert" {
  instance_id    = var.instance_id
  destination_id = ibm_sm_hsm_destination.sm_hsm_destination.destination_id
  name           = "sm-hsm-client-cert"
}

output "client_cert_csr" {
  value = ibm_sm_hsm_client_certificate.sm_hsm_client_cert.csr
}

output "client_cert_id" {
  value = ibm_sm_hsm_client_certificate.sm_hsm_client_cert.cert_id
}

# Keep the client certificate resource above in the config; removing it makes
# Terraform destroy the certificate. The activation only PATCHes signed_cert +
# status=active on it.
resource "ibm_sm_hsm_client_certificate_activation" "activate" {
  instance_id    = var.instance_id
  destination_id = ibm_sm_hsm_destination.sm_hsm_destination.destination_id
  cert_id        = ibm_sm_hsm_client_certificate.sm_hsm_client_cert.cert_id
  signed_cert    = <<-EOT
    -----BEGIN CERTIFICATE-----
    MIIDXTCCAkWg...
    -----END CERTIFICATE-----
  EOT
}
```
{: codeblock}

#### Creating an HA group
{: #create-ha-group-terraform}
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

#### Applying the configuration to the Vault cluster
{: #apply-configuration-vault-cluster-terraform}
{: terraform}

```terraform
resource "ibm_sm_hsm_destination_apply" "destination_apply" {
  instance_id    = "<instance_id>"
  destination_id = "<destination_id>"
}
```
{: codeblock}

### Working with the HashiCorp Vault API
{: #vault-dedicated-hashicorp-api}
{: api}

For Vault runtime operations such as secrets management, authentication methods, policies, and secrets engines, call the HashiCorp Vault API. Use the `vault_api` endpoint from your instance details and an admin token in the `X-Vault-Token` header.

- [HashiCorp Vault API documentation](https://developer.hashicorp.com/vault/api-docs){: external}
- [Databases secrets engine API](https://developer.hashicorp.com/vault/api-docs/secret/databases){: external}

### Working with the HashiCorp Vault CLI
{: #vault-dedicated-hashicorp-cli}
{: cli}

For Vault runtime operations such as secrets management, authentication methods, policies, and secrets engines, use the Vault CLI.

- [Vault CLI reference](https://developer.hashicorp.com/vault/docs/commands){: external}
- [`vault secrets` command reference](https://developer.hashicorp.com/vault/docs/commands/secrets){: external}

### Working with the HashiCorp Vault Terraform provider
{: #vault-dedicated-hashicorp-terraform}
{: terraform}

For Vault runtime operations such as enabling secrets engines and configuring authentication methods, use the HashiCorp Vault Terraform provider.

To authenticate the Vault provider to your instance, generate an admin token with the `ibm_sm_admin_token` resource. Then, pass the token and the `vault_api` endpoint of your instance to the provider by using the `token` and `address` arguments.

```terraform
data "ibm_sm_instance" "sm_instance" {
  instance_id = "bfc50c2e-d66d-4f37-9ccf-9713f8325b39"
}

resource "ibm_sm_admin_token" "sm_admin_token" {
  instance_id = data.ibm_sm_instance.sm_instance.instance_id
}

provider "vault" {
  address = data.ibm_sm_instance.sm_instance.endpoints.0.public.0.vault_api
  token   = ibm_sm_admin_token.sm_admin_token.token
}
```
{: codeblock}

The admin token is valid for 1 hour. For more information, see [Generating an admin token with Terraform](#generate-admin-token-terraform).

For more information about the provider, see the following topics:

- [Vault provider documentation](https://registry.terraform.io/providers/hashicorp/vault/latest/docs){: external}
- [`vault_database_secrets_mount` resource](https://registry.terraform.io/providers/hashicorp/vault/latest/docs/resources/database_secrets_mount){: external}

## Next steps
{: #vault-dedicated-apis-next-steps-api}
{: api}

- Review the [HashiCorp Vault API documentation](https://developer.hashicorp.com/vault/api-docs){: external} for secrets management operations
- Learn about [Vault authentication methods](https://developer.hashicorp.com/vault/docs/auth){: external}
- Explore [Vault secrets engines](https://developer.hashicorp.com/vault/docs/secrets){: external}

## Next steps
{: #vault-dedicated-apis-next-steps-cli}
{: cli}

- Review the [Vault CLI reference](https://developer.hashicorp.com/vault/docs/commands){: external} for secrets management operations
- Learn about [Vault authentication methods](https://developer.hashicorp.com/vault/docs/auth){: external}
- Explore [Vault secrets engines](https://developer.hashicorp.com/vault/docs/secrets){: external}

## Next steps
{: #vault-dedicated-apis-next-steps-terraform}
{: terraform}

- Review the [Vault provider documentation](https://registry.terraform.io/providers/hashicorp/vault/latest/docs){: external} for the resources that you can manage with Terraform
- Learn about [Vault authentication methods](https://developer.hashicorp.com/vault/docs/auth){: external}
- Explore [Vault secrets engines](https://developer.hashicorp.com/vault/docs/secrets){: external}
