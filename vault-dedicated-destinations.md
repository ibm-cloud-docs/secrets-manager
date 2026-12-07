---

copyright:
  years: 2026
lastupdated: "2026-12-07"

keywords: Vault Dedicated destinations, destination resource, private network link, IBM Cloud Databases private endpoint, Vault Dedicated outbound connectivity, create destination, delete destination, destination lifecycle states, ibm_cloud_database, Vault database secrets engine, ibm_sm_destination, Terraform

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

# Configuring outbound connectivity destinations
{: #vault-dedicated-destinations}

Create a destination so your Vault Dedicated instance can reach {{site.data.keyword.cloud}} Databases over a private link by using the console, CLI, API, or Terraform.
{: shortdesc}

Vault Dedicated instances block all outbound connectivity by default. A destination resource is how you explicitly enable the service to establish a private network link between your Vault cluster and a supported external service. Only approved destination types are supported and it is not general-purpose egress.

Destination resources are control-plane objects. You create and manage them through the {{site.data.keyword.secrets-manager_short}} console, CLI, API, or Terraform, not through the Vault API. When a destination is active, it provides only the network reachability prerequisite for your Vault configuration. Authentication, authorization, certificates, and application-level configuration remain your responsibility.

## Before you begin
{: #vault-dedicated-destinations-before-you-begin}

- To create, update, or delete a destination, you must have the IAM **Manager** role on the Vault Dedicated instance.
- To list or read destinations, you must have the **Manager**, **Writer**, **Reader**, or **SecretsReader** role on the Vault Dedicated instance.
- You must create a service-to-service IAM authorization policy with {{site.data.keyword.secrets-manager_short}} as the source and the target {{site.data.keyword.cloud_notm}} Databases instance as the target, granting the **Viewer** and **Authorization Delegator** roles. For instructions, see [Using authorizations to grant access between services](/docs/iam?topic=iam-serviceauth){: external}.
- The target {{site.data.keyword.cloud_notm}} Databases instance must have private endpoints enabled. Instances with only public endpoints are not supported. If the instance has no private endpoints, the API returns an HTTP 422 error.
- Have the CRN of the target {{site.data.keyword.cloud_notm}} Databases instance ready.

Without the service-to-service authorization, {{site.data.keyword.secrets-manager_short}} cannot establish a destination to the target database instance.
{: important}

## Supported destination types
{: #vault-dedicated-destinations-supported-types}

The following table lists the destination types that Vault Dedicated supports:

| Type | Description |
|---|---|
| `ibm_cloud_database` | Private network link to an {{site.data.keyword.cloud_notm}} Databases instance with private endpoints enabled. |
{: caption="Supported destination types" caption-side="bottom"}

Hardware security module (HSM) destinations are a separate resource. They connect Vault Dedicated to Thales Luna HSM appliances. For the CLI, API, and Terraform operations, see the [Instance Management API reference](/docs/secrets-manager?topic=secrets-manager-vault-dedicated-apis). For the complete setup workflow, see [Generating X.509 certificates with Vault Dedicated HSM keys](/docs/secrets-manager?topic=secrets-manager-vault-dedicated-hsm-destinations).

After the destination state is `succeeded`, you can configure the Databases secrets engine. See [Working with the Databases secrets engine](/docs/secrets-manager?topic=secrets-manager-vault-dedicated-db-engine). For end-to-end examples that create a destination in the console, see [Configuring the database credentials engine with {{site.data.keyword.cloud_notm}} Databases Gen2](/docs/secrets-manager?topic=secrets-manager-tutorial-db-credentials-engine-icd-gen2).

## Destination lifecycle states
{: #vault-dedicated-destinations-lifecycle-states}

Creating and deleting a destination are asynchronous operations. To track progress, [check the destination status](#vault-dedicated-destinations-check-status).

The following table describes each state that a destination can have during its lifecycle:

| State | Meaning |
|---|---|
| `not_started` | Destination created; the first provisioning attempt has not yet begun. |
| `provisioning` | Service is setting up the private network link. Check the destination status until the state changes to `succeeded` or `failed`. |
| `succeeded` | Destination is ready; your Vault configuration can now use the private endpoint. |
| `failed` | Provisioning or deletion failed. Check the `message` field for details. A `failed` destination still counts against your per-instance quota until it is deleted. |
| `deleting` | Deletion accepted and in progress; the destination is removed from the list once complete. |
{: caption="Destination lifecycle states" caption-side="bottom"}

## Creating a destination
{: #vault-dedicated-destinations-create}

Create a destination to establish a private network link between your Vault Dedicated cluster and an {{site.data.keyword.cloud_notm}} Databases instance.

- Rate limit: 10 create requests per instance per minute.
- Quota: Maximum 20 destinations per instance.

Creating a destination is asynchronous. The destination state is set to `not_started` or `provisioning`. Check the destination status until the state changes to `succeeded` or `failed`.

The apply operation runs asynchronously and returns `202 Accepted`. Wait for the operation to finish before continuing.
{: note}

### Creating a destination in the UI
{: #vault-dedicated-destinations-create-ui}
{: ui}

To create a destination in the console, complete the following steps.

1. In the console, click the **Menu** icon ![Menu icon](../icons/icon_hamburger.svg) **> Resource List**.
2. From the list of services, select your Vault Dedicated instance of {{site.data.keyword.secrets-manager_short}}.
3. In the navigation, click **Destinations**.
4. Click **Add destination**.
5. Enter a name. Select **{{site.data.keyword.cloud_notm}} Databases** as the **Destination type**. Optionally, add a description.
6. Locate your database instance by using one of the following options:
   - Select your instance from the **Instances** list.
   - Click the **Locate by CRN** tab and enter the CRN of your database instance.
7. Click **Add**.

Your destination now appears in the **Destinations** list. Wait until its status is **Active** before you continue.
{: note}

### Creating a destination from the CLI
{: #vault-dedicated-destinations-create-cli}
{: cli}

To create a destination, run the [**`ibmcloud secrets-manager-instance-management destination-create`**](/docs/secrets-manager?topic=secrets-manager-secrets-manager-management-cli#secrets-manager-instance-management-cli-destination-create-command) command.

The following example creates a destination named `my-postgres` that connects to an {{site.data.keyword.cloud_notm}} Databases for PostgreSQL instance.

```sh
ibmcloud secrets-manager-instance-management destination-create \
  --id=INSTANCE_ID \
  --name=my-postgres \
  --type=ibm_cloud_database \
  --crn=crn:v1:bluemix:public:databases-for-postgresql:us-south:a/ACCOUNT_ID:DB_INSTANCE_ID::
```
{: pre}

Replace `INSTANCE_ID` with the ID of your {{site.data.keyword.secrets-manager_short}} instance, `ACCOUNT_ID` with your account ID, and `DB_INSTANCE_ID` with the ID of your {{site.data.keyword.cloud_notm}} Databases instance. To add a description, include the `--description` option. For more information about the command options, see the [CLI reference](/docs/secrets-manager?topic=secrets-manager-secrets-manager-management-cli#secrets-manager-instance-management-cli-destination-create-command).

### Creating a destination with the API
{: #vault-dedicated-destinations-create-api}
{: api}

Create a destination by calling the {{site.data.keyword.secrets-manager_short}} instance management API.

```sh
POST /v2/instances/{instance_id}/destinations
```
{: codeblock}

The following table describes the request body fields.

| Field | Required | Description |
|---|---|---|
| `name` | Yes | Unique name for the destination within the instance. |
| `type` | Yes | Destination type. Must be `ibm_cloud_database`. |
| `crn` | Yes | CRN of the target {{site.data.keyword.cloud_notm}} Databases service instance. |
| `description` | No | Optional description. |
{: caption="Request body fields for creating a destination" caption-side="bottom"}

#### Example request
{: #vault-dedicated-destinations-create-example-request}

```sh
curl -X POST \
  -H "Authorization: Bearer {iam_token}" \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "my-postgres",
    "type": "ibm_cloud_database",
    "description": "Production PostgreSQL database",
    "crn": "crn:v1:bluemix:public:databases-for-postgresql:us-south:a/{account_id}:{db_instance_id}::"
  }' \
  "https://{region}.secrets-manager.cloud.ibm.com/v2/instances/{instance_id}/destinations"
```
{: pre}

#### Example response (`202 Accepted`)
{: #vault-dedicated-destinations-create-example-response}

The API returns a `202 Accepted` response and sets the destination state to `not_started` or `provisioning`.

```json
{
  "id": "ce8aa9a4-8cde-4b63-8156-d4a8b252beeb",
  "name": "my-postgres",
  "type": "ibm_cloud_database",
  "description": "Production PostgreSQL database",
  "crn": "crn:v1:bluemix:public:databases-for-postgresql:us-south:a/...",
  "state": "provisioning",
  "created_at": "2026-07-09T15:00:00Z",
  "updated_at": "2026-07-09T15:00:00Z",
  "created_by": "iam-ServiceId-abc12345-1234-1234-1234-abc123456789",
  "href": "https://us-south.secrets-manager.cloud.ibm.com/v2/instances/<instance_id>/destinations/ce8aa9a4-8cde-4b63-8156-d4a8b252beeb"
}
```
{: codeblock}

### Creating a destination with Terraform
{: #vault-dedicated-destinations-create-terraform}
{: terraform}

To create a destination with Terraform, use the `ibm_sm_destination` resource.

```terraform
resource "ibm_sm_destination" "sm_destination_instance" {
  instance_id = "<instance_id>"
  name        = "my-postgres"
  type        = "ibm_cloud_database"
  description = "Production PostgreSQL database"
  crn         = "crn:v1:bluemix:public:databases-for-postgresql:us-south:a/<account_id>:<db_instance_id>::"
}
```
{: codeblock}

The `instance_id` and `crn` arguments are immutable. If you change either value, Terraform replaces the destination. For the full list of arguments and attributes, see the [`ibm_sm_destination` resource](https://registry.terraform.io/providers/IBM-Cloud/ibm/latest/docs/resources/sm_destination){: external} documentation.

## Checking destination status
{: #vault-dedicated-destinations-check-status}

Retrieve the current state of a destination at any time. You can also list destinations and filter the list by state, for example to find destinations in the `failed` state.

### Checking destination status in the UI
{: #vault-dedicated-destinations-check-status-ui}
{: ui}

To check the status of a destination in the console, complete the following steps:

1. In the console, click the **Menu** icon ![Menu icon](../icons/icon_hamburger.svg) **> Resource List**.
2. From the list of services, select your Vault Dedicated instance of {{site.data.keyword.secrets-manager_short}}.
3. In the navigation, click **Destinations**.
4. In the **Destinations** list, find your destination and check the value in the **Status** column.

### Checking destination status from the CLI
{: #vault-dedicated-destinations-check-status-cli}
{: cli}

To get the details and current state of a destination, run the [**`ibmcloud secrets-manager-instance-management destination-details`**](/docs/secrets-manager?topic=secrets-manager-secrets-manager-management-cli#secrets-manager-instance-management-cli-destination-details-command) command.

```sh
ibmcloud secrets-manager-instance-management destination-details \
  --id=INSTANCE_ID \
  --destination-id=DESTINATION_ID
```
{: pre}

To list all destinations, run the [**`ibmcloud secrets-manager-instance-management destinations-list`**](/docs/secrets-manager?topic=secrets-manager-secrets-manager-management-cli#secrets-manager-instance-management-cli-destinations-list-command) command. To filter the list by state, include the `--state` option. For example, the following command lists destinations in the `failed` state.

```sh
ibmcloud secrets-manager-instance-management destinations-list \
  --id=INSTANCE_ID \
  --state=failed
```
{: pre}

### Checking destination status with the API
{: #vault-dedicated-destinations-check-status-api}
{: api}

To retrieve a destination, send a `GET` request.

Requires the **Manager**, **Writer**, **Reader**, or **SecretsReader** role (`secrets-manager.destination.read`, `secrets-manager.destinations.list`).

```sh
GET /v2/instances/{instance_id}/destinations/{destination_id}
```
{: codeblock}

#### Example request
{: #vault-dedicated-destinations-check-status-example-request}

```sh
curl -X GET \
  -H "Authorization: Bearer {iam_token}" \
  -H "Accept: application/json" \
  "https://{region}.secrets-manager.cloud.ibm.com/v2/instances/{instance_id}/destinations/{destination_id}"
```
{: pre}

The `state` field in the response contains the current state of the destination. If the state is `failed`, the `message` field describes the failure.

To list destinations and filter the list by state, use the `state` query parameter.

```sh
GET /v2/instances/{instance_id}/destinations?state=failed
```
{: codeblock}

### Checking destination status with Terraform
{: #vault-dedicated-destinations-check-status-terraform}
{: terraform}

To read the state of a destination with Terraform, use the `ibm_sm_destination` data source.

```terraform
data "ibm_sm_destination" "sm_destination" {
  instance_id    = "<instance_id>"
  destination_id = "<destination_id>"
}
```
{: codeblock}

After the data source is created, you can reference the `state` and `message` attributes. For example, `data.ibm_sm_destination.sm_destination.state`. For the full list of attributes, see the [`ibm_sm_destination` data source](https://registry.terraform.io/providers/IBM-Cloud/ibm/latest/docs/data-sources/sm_destination){: external} documentation.

### Resolving a failed destination
{: #vault-dedicated-destinations-failed}

If a destination is in `failed` state:

1. Read the `message` field in the destination details for information about the failure.
2. Delete the failed destination to free up quota.
3. Resolve the underlying issue (for example, ensure the target database instance has private endpoints enabled).
4. Create a new destination.

## Updating a destination
{: #vault-dedicated-destinations-update}

Only `name` and `description` can be updated. The `crn` (connectivity target) is immutable after creation. To change the target, delete the destination and create a new one.

### Updating a destination in the UI
{: #vault-dedicated-destinations-update-ui}
{: ui}

To update the name or description of a destination by using the console, complete the following steps:

1. In the console, click the **Menu** icon ![Menu icon](../icons/icon_hamburger.svg) **> Resource List**.
2. From the list of services, select your Vault Dedicated instance of {{site.data.keyword.secrets-manager_short}}.
3. In the navigation, click **Destinations**.
4. In the row of the destination, click the **Actions** menu ![Actions icon](../icons/actions-icon-vertical.svg) **> Edit**. A side panel opens.
5. Edit the **Name** and **Description** fields, and save your changes.

### Updating a destination from the CLI
{: #vault-dedicated-destinations-update-cli}
{: cli}

To update the name or description of a destination, run the [**`ibmcloud secrets-manager-instance-management destination-update`**](/docs/secrets-manager?topic=secrets-manager-secrets-manager-management-cli#secrets-manager-instance-management-cli-destination-update-command) command.

```sh
ibmcloud secrets-manager-instance-management destination-update \
  --id=INSTANCE_ID \
  --destination-id=DESTINATION_ID \
  --name=my-postgres-updated
```
{: pre}

### Updating a destination with the API
{: #vault-dedicated-destinations-update-api}
{: api}

To update a destination, send a `PATCH` request. The request body is JSON Merge-Patch content. Include only the fields that you want to change.

Requires the **Manager** role (`secrets-manager.destination.update`).

```sh
PATCH /v2/instances/{instance_id}/destinations/{destination_id}
```
{: codeblock}

#### Example request
{: #vault-dedicated-destinations-update-example-request}

```sh
curl -X PATCH \
  -H "Authorization: Bearer {iam_token}" \
  -H "Accept: application/json" \
  -H "Content-Type: application/merge-patch+json" \
  -d '{
    "name": "my-postgres-updated"
  }' \
  "https://{region}.secrets-manager.cloud.ibm.com/v2/instances/{instance_id}/destinations/{destination_id}"
```
{: pre}

### Updating a destination with Terraform
{: #vault-dedicated-destinations-update-terraform}
{: terraform}

To update the name or description of a destination, change the `name` or `description` argument in your `ibm_sm_destination` resource, and then run `terraform apply`.

```terraform
resource "ibm_sm_destination" "sm_destination_instance" {
  instance_id = "<instance_id>"
  name        = "my-postgres-updated"
  type        = "ibm_cloud_database"
  description = "Production PostgreSQL database"
  crn         = "crn:v1:bluemix:public:databases-for-postgresql:us-south:a/<account_id>:<db_instance_id>::"
}
```
{: codeblock}

## Deleting a destination
{: #vault-dedicated-destinations-delete}

Deleting a destination revokes the private network path for that instance and returns it to the secure default. Deletion is asynchronous. The destination state is set to `deleting`. After deletion completes, the destination is removed from the destinations list.

Remove the corresponding Vault configuration, such as the database secrets engine mount, before or alongside deletion to avoid Vault errors caused by a broken network path.
{: important}

### Deleting a destination in the UI
{: #vault-dedicated-destinations-delete-ui}
{: ui}

To delete a destination by using the console, complete the following steps:

1. In the console, click the **Menu** icon ![Menu icon](../icons/icon_hamburger.svg) **> Resource List**.
2. From the list of services, select your Vault Dedicated instance of {{site.data.keyword.secrets-manager_short}}.
3. In the navigation, click **Destinations**.
4. In the row of the destination, click the **Actions** menu ![Actions icon](../icons/actions-icon-vertical.svg) **> Delete**.
5. In the confirmation prompt, enter the name of the destination to confirm the deletion.
6. Click **Delete**.

### Deleting a destination from the CLI
{: #vault-dedicated-destinations-delete-cli}
{: cli}

To delete a destination, run the [**`ibmcloud secrets-manager-instance-management destination-delete`**](/docs/secrets-manager?topic=secrets-manager-secrets-manager-management-cli#secrets-manager-instance-management-cli-destination-delete-command) command.

```sh
ibmcloud secrets-manager-instance-management destination-delete \
  --id=INSTANCE_ID \
  --destination-id=DESTINATION_ID
```
{: pre}

### Deleting a destination with the API
{: #vault-dedicated-destinations-delete-api}
{: api}

To delete a destination, send a `DELETE` request. The API returns a `202 Accepted` response and sets the destination state to `deleting`.

Requires the **Manager** role (`secrets-manager.destination.delete`).

```sh
DELETE /v2/instances/{instance_id}/destinations/{destination_id}
```
{: codeblock}

#### Example request
{: #vault-dedicated-destinations-delete-example-request}

```sh
curl -X DELETE \
  -H "Authorization: Bearer {iam_token}" \
  "https://{region}.secrets-manager.cloud.ibm.com/v2/instances/{instance_id}/destinations/{destination_id}"
```
{: pre}

### Deleting a destination with Terraform
{: #vault-dedicated-destinations-delete-terraform}
{: terraform}

To delete a destination with Terraform, remove the `ibm_sm_destination` resource from your configuration, and then run `terraform apply`. Alternatively, run `terraform destroy` with the `-target` option to delete only the destination.

```sh
terraform destroy -target=ibm_sm_destination.sm_destination_instance
```
{: pre}

## Limitations
{: #vault-dedicated-destinations-limitations}

- Maximum 20 destinations per instance. Destinations in `failed` state count against this quota until deleted.
- Only `ibm_cloud_database` with private endpoints enabled is supported. {{site.data.keyword.cloud_notm}} Databases instances with only public endpoints are not supported.
- {{site.data.keyword.databases-for-redis_full}} Gen 1 instances are not supported because they do not support dynamic roles. Use a Gen2 instance instead.
- The `crn` field is immutable after creation. To change the target, delete and re-create the destination.
- General outbound egress to arbitrary endpoints is not supported.
- If you delete the target {{site.data.keyword.cloud_notm}} Databases instance without first deleting the destination, the destination and its associated outbound network connection remain in place. The destination is not automatically removed. Delete the destination explicitly to clean up the network artifacts.
- Secrets Manager may create an IAM Delegated Authorization policy in your account when a destination is provisioned. This policy is deleted automatically when you delete the destination. Do not delete the policy manually — doing so may cause errors when you later delete the destination.
