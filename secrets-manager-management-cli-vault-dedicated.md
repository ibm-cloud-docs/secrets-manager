---

copyright:
  years: 2026
lastupdated: "2026-12-14"

keywords: Secrets Manager CLI, Vault Dedicated, instance management CLI, command line, terminal

subcollection: secrets-manager

content-type: cli-docs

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


# {{site.data.keyword.secrets-manager_short}} instance management CLI
{: #secrets-manager-management-cli}

You can use the {{site.data.keyword.secrets-manager_full}} instance management command-line interface (CLI) to manage your {{site.data.keyword.secrets-manager_short}} Vault Dedicated instance from the command line.
{: shortdesc}

Current version: **`2.0.11`**

## Before you begin
{: #secrets-manager-management-cli-prereq}

Before you get started, install the [{{site.data.keyword.cloud_notm}} CLI](/docs/cli?topic=cli-getting-started), and then install the {{site.data.keyword.secrets-manager_short}} instance management CLI plug-in by running the following command:

```sh
ibmcloud plugin install secrets-manager-instance-management
```
{: pre}

You're notified on the command line when updates to the {{site.data.keyword.cloud_notm}} CLI and plug-ins are available. Keep your CLI up to date to use the latest commands, so that you can use the latest commands. You can view the current version of all installed plug-ins by running `ibmcloud plugin list`.
{: tip}

## Targeting a {{site.data.keyword.secrets-manager_short}} instance
{: #target-sm-management-instance}

To target the {{site.data.keyword.secrets-manager_short}} Vault Dedicated instance, use one of the following options.

* Run the `ibmcloud secrets-manager-instance-management config set` command.

   ```sh
   ibmcloud secrets-manager-instance-management config set service-url https://{instance_ID}.{region}.secrets-manager.cloud.ibm.com
   ```
   {: pre}

* Export an environment variable with your {{site.data.keyword.secrets-manager_short}} control plane service endpoint URL.

   ```sh
   export SECRETS_MANAGER_INSTANCE_MANAGEMENT_URL=https://{instance_ID}.{region}.secrets-manager.cloud.ibm.com
   ```
   {: pre}

* Set the service endpoint in the command.

   ```sh
   ibmcloud secrets-manager-instance-management instance --service-url https://{instance_ID}.{region}.secrets-manager.cloud.ibm.com
   ```
   {: pre}

Replace `{instance_ID}` and `{region}` with the values that apply to your {{site.data.keyword.secrets-manager_short}} Vault Dedicated service instance. To find the endpoint URL that is specific to your instance, you can copy it from the **Endpoints** page in the {{site.data.keyword.secrets-manager_short}} UI. For more information, see [Viewing your endpoint URLs](/docs/secrets-manager?topic=secrets-manager-endpoints#view-endpoint-urls).

## Globals
{: #secrets-manager-instance-management-globals}

### Commands
{: #secrets-manager-instance-management-commands}

#### `ibmcloud secrets-manager-instance-management docs`
{: #secrets-manager-instance-management-cli-docs-command}

Opens the plug-in documentation in the web browser.

```sh
ibmcloud secrets-manager-instance-management docs
```

##### Example
{: #secrets-manager-instance-management-docs-examples}

```sh
ibmcloud secrets-manager-instance-management docs
```
{: pre}

### Options
{: #secrets-manager-instance-management-global-options}

`--region` (string)
:   The region where you provisioned your Vault Dedicated Instance. Available regions: us-south, eu-de.

`--output` (string)
:   Choose an output format - can be 'json', 'yaml', or 'table'. Defaults to 'table'.

`-j`, `--jmes-query` (string)
:   Provide a JMESPath query to customize output.

`--service-url` (string)
:   Provide the base endpoint URL for the API.

`-q`, `--quiet`
:   Suppresses verbose messages.

`-v`, `--version`
:   Prints the plug-in version.

#### Example
{: #secrets-manager-instance-management-global-options-example}

```sh
ibmcloud secrets-manager-instance-management \
    --region=us-south \
    --output=json \
    --jmes-query="[:10]" \
    --service-url="https://myservice.cloud.ibm.com" \
    --quiet
```
{: pre}

This example only demonstrates the global options available to all sub-commands and is not a valid command itself.
{: note}

## Config
{: #secrets-manager-instance-management-cli-config-command}

Global parameters can also be stored in persistent configuration so that they do not need to be manually specified each time the plug-in is invoked. Each parameter can be configured with the `config` command and its subcommands.

```sh
ibmcloud secrets-manager-instance-management config
```

### `ibmcloud secrets-manager-instance-management config set`
{: #secrets-manager-instance-management-cli-config-set-command}

Set a new config value for a specific option. Each subcommand of the `set` command maps to a global option. Each subcommand accepts a single argument, the string representation of the value to store for the option.

```sh
ibmcloud secrets-manager-instance-management config set <option> <value>
```

#### Examples
{: #secrets-manager-instance-management-config-set-command-examples}

```sh
ibmcloud secrets-manager-instance-management config set service-url \
    'https://{region}.secrets-manager.cloud.ibm.com'
```
{: pre}

### `ibmcloud secrets-manager-instance-management config get`
{: #secrets-manager-instance-management-cli-config-get-command}

Print out the currently set value for a specific option. Each subcommand of the `get` command maps to a global option.

```sh
ibmcloud secrets-manager-instance-management config get <option>
```

#### Examples
{: #secrets-manager-instance-management-config-get-command-examples}

```sh
ibmcloud secrets-manager-instance-management config get service-url
```
{: pre}

### `ibmcloud secrets-manager-instance-management config unset`
{: #secrets-manager-instance-management-cli-config-unset-command}

Unset the currently set value for a specific option. Each subcommand of the `unset` command maps to a global option.

The subcommands available for this service are: `service-url`, .

```sh
ibmcloud secrets-manager-instance-management config unset <option>
```

#### Examples
{: #secrets-manager-instance-management-config-unset-command-examples}

```sh
ibmcloud secrets-manager-instance-management config unset service-url
```
{: pre}

### `ibmcloud secrets-manager-instance-management config list`
{: #secrets-manager-instance-management-cli-config-list-command}

List out all of the currently set config values.

```sh
ibmcloud secrets-manager-instance-management config list
```

#### Examples
{: #secrets-manager-instance-management-config-list-command-examples}

```sh
ibmcloud secrets-manager-instance-management config list
```
{: pre}

## Tokens
{: #secrets-manager-instance-management-tokens-cli}

Manage admin tokens.

### `ibmcloud secrets-manager-instance-management admin-token-create`
{: #secrets-manager-instance-management-cli-admin-token-create-command}

Create a Vault admin token (valid for 1 hour). Use only for setup and cluster management, then delete it. Pass --response-wrapping=true to receive a Vault response-wrapped token instead of a plain admin token.

```sh
ibmcloud secrets-manager-instance-management admin-token-create --instance-id INSTANCE-ID [--response-wrapping=RESPONSE-WRAPPING] [--region REGION] [-j, --jmes-query JMES-QUERY] [--output OUTPUT] [-q, --quiet]
```


#### Command options
{: #secrets-manager-instance-management-admin-token-create-cli-options}

`--instance-id` (string)
:   Secrets Manager instance ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

`--response-wrapping` (bool)
:   If true, returns a Vault response-wrapped token (wrapped_token). If false or absent, returns a plain admin token (token).

#### Example
{: #secrets-manager-instance-management-admin-token-create-examples}

Example request

```sh
ibmcloud secrets-manager-instance-management admin-token-create --instance-id=fe5c5c27-3e44-474a-9484-55892e12d6d1
```
{: pre}

### `ibmcloud secrets-manager-instance-management admin-tokens-delete`
{: #secrets-manager-instance-management-cli-admin-tokens-delete-command}

Delete all active Vault admin tokens.

```sh
ibmcloud secrets-manager-instance-management admin-tokens-delete --instance-id INSTANCE-ID [--region REGION] [-j, --jmes-query JMES-QUERY] [--output OUTPUT] [-q, --quiet]
```


#### Command options
{: #secrets-manager-instance-management-admin-tokens-delete-cli-options}

`--instance-id` (string)
:   Secrets Manager instance ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

#### Example
{: #secrets-manager-instance-management-admin-tokens-delete-examples}

Example request

```sh
ibmcloud secrets-manager-instance-management admin-tokens-delete --instance-id=fe5c5c27-3e44-474a-9484-55892e12d6d1
```
{: pre}

## Instances
{: #secrets-manager-instance-management-instances-cli}

Instance details.

### `ibmcloud secrets-manager-instance-management instance-details`
{: #secrets-manager-instance-management-cli-instance-details-command}

Get instance details including cluster state, endpoints, and key management service.

```sh
ibmcloud secrets-manager-instance-management instance-details --instance-id INSTANCE-ID [--region REGION] [-j, --jmes-query JMES-QUERY] [--output OUTPUT] [-q, --quiet]
```


#### Command options
{: #secrets-manager-instance-management-instance-details-cli-options}

`--instance-id` (string)
:   Secrets Manager instance ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

#### Example
{: #secrets-manager-instance-management-instance-details-examples}

Example request

```sh
ibmcloud secrets-manager-instance-management instance-details --instance-id=fe5c5c27-3e44-474a-9484-55892e12d6d1
```
{: pre}

#### Example output
{: #secrets-manager-instance-management-instance-details-cli-output}

Example Instance response

```json
{
  "id" : "12345678-abcd-1234-abcd-1234567890ab",
  "name" : "Example Instance",
  "href" : "https://us-south.secrets-manager.cloud.ibm.com/v2/instances/12345678-abcd-1234-abcd-1234567890ab",
  "instance_crn" : "crn:v1:bluemix:public:secrets-manager:us-south:a/a1b2c3d4e5f61234567890abcdef1234:12345678-abcd-1234-abcd-1234567890ab::",
  "plan" : "dedicated",
  "vault_cluster" : {
    "status" : "healthy",
    "version" : "1.21.2+ent.hsm"
  },
  "endpoints" : {
    "public" : {
      "vault_api" : "https://12345678-abcd-1234-abcd-1234567890ab.us-south.secrets-manager.appdomain.cloud",
      "vault_ui" : "https://12345678-abcd-1234-abcd-1234567890ab.us-south.secrets-manager.appdomain.cloud/ui"
    },
    "private" : {
      "vault_api" : "https://12345678-abcd-1234-abcd-1234567890ab.private.us-south.secrets-manager.appdomain.cloud",
      "vault_ui" : "https://12345678-abcd-1234-abcd-1234567890ab.private.us-south.secrets-manager.appdomain.cloud/ui"
    }
  },
  "encryption" : {
    "mode" : "customer_managed",
    "provider" : "key_protect",
    "key_crn" : "crn:v1:bluemix:public:kms:us-south:a/a1b2c3d4e5f61234567890abcdef1234:abcd1234-ab12-ab12-ab12-abcdef123456:key:12ab34cd-12ab-12ab-12ab-123456abcdef"
  }
}
```
{: screen}

## Destinations
{: #secrets-manager-instance-management-destinations-cli}

Manage outbound connectivity destinations for your Vault Dedicated cluster.

### `ibmcloud secrets-manager-instance-management destinations-list`
{: #secrets-manager-instance-management-cli-destinations-list-command}

List all destinations for your Vault Dedicated cluster.

```sh
ibmcloud secrets-manager-instance-management destinations-list --instance-id INSTANCE-ID [--state (not_started | provisioning | succeeded | failed | deleting)] [--region REGION] [-j, --jmes-query JMES-QUERY] [--output OUTPUT] [-q, --quiet]
```


#### Command options
{: #secrets-manager-instance-management-destinations-list-cli-options}

`--instance-id` (string)
:   Secrets Manager instance ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

`--state` (string)
:   Filter by destination state.

    Allowable values are: `not_started`, `provisioning`, `succeeded`, `failed`, `deleting`.

#### Example
{: #secrets-manager-instance-management-destinations-list-examples}

Example request

```sh
ibmcloud secrets-manager-instance-management destinations-list --instance-id=fe5c5c27-3e44-474a-9484-55892e12d6d1
```
{: pre}

### `ibmcloud secrets-manager-instance-management destination-create`
{: #secrets-manager-instance-management-cli-destination-create-command}

Create a new destination between your Vault Dedicated cluster and an IBM Cloud service instance.

```sh
ibmcloud secrets-manager-instance-management destination-create --instance-id INSTANCE-ID (--destination-prototype (DESTINATION-PROTOTYPE | @DESTINATION-PROTOTYPE-FILE) | --destination-name DESTINATION-NAME --destination-type ibm_cloud_database --destination-description DESTINATION-DESCRIPTION --destination-crn DESTINATION-CRN) [--region REGION] [-j, --jmes-query JMES-QUERY] [--output OUTPUT] [-q, --quiet]
```


#### Command options
{: #secrets-manager-instance-management-destination-create-cli-options}

`--instance-id` (string)
:   Secrets Manager instance ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

`--destination-prototype` ([`CreateDestinationRequest`](#cli-create-destination-request-example-schema))
:   Request body for creating a destination. This JSON option can instead be provided by setting individual fields with other options. It is mutually exclusive with those options.

    Provide a JSON string option or specify a JSON file to read from by providing a filepath option that begins with a `@`, for example, `--destination-prototype=@path/to/file.json`.

`--destination-name` (string)
:   Destination name. This option provides a value for a sub-field of the JSON option 'destination-prototype'. It is mutually exclusive with that option.

    The maximum length is `256` characters. The minimum length is `2` characters. The value must match regular expression `/^[A-Za-z0-9_][A-Za-z0-9_]*(?:_*-*\\.*[A-Za-z0-9]*)*[A-Za-z0-9]+$/`.

`--destination-type` (string)
:   Destination type. This option provides a value for a sub-field of the JSON option 'destination-prototype'. It is mutually exclusive with that option.

    Allowable values are: `ibm_cloud_database`.

`--destination-description` (string)
:   Optional description. This option provides a value for a sub-field of the JSON option 'destination-prototype'. It is mutually exclusive with that option.

    The maximum length is `1024` characters. The minimum length is `0` characters. The value must match regular expression `/(.*?)/`.

`--destination-crn` (string)
:   IBM Cloud Database service instance CRN. This option provides a value for a sub-field of the JSON option 'destination-prototype'. It is mutually exclusive with that option.

    The maximum length is `512` characters. The minimum length is `9` characters. The value must match regular expression `/^crn:v[0-9](:([A-Za-z0-9-._~!$&'()*+,;=@\/]|%[0-9A-Z]{2})*){8}$/`.

#### Example
{: #secrets-manager-instance-management-destination-create-examples}

Example request

```sh
ibmcloud secrets-manager-instance-management destination-create --instance-id=fe5c5c27-3e44-474a-9484-55892e12d6d1 --destination-name=my-postgres --destination-type=ibm_cloud_database --destination-crn=crn:v1:bluemix:public:databases-for-postgresql:us-south:a/e91c8f42b3d74e1a9c2f05d8b67a3e10:3f8b1c7a-9d42-4e6f-b8a5-2c1d9e7f4b83::
```
{: pre}

### `ibmcloud secrets-manager-instance-management destination-details`
{: #secrets-manager-instance-management-cli-destination-details-command}

Get details and current state for a specific destination for your Vault Dedicated cluster.

```sh
ibmcloud secrets-manager-instance-management destination-details --instance-id INSTANCE-ID --destination-id DESTINATION-ID [--region REGION] [-j, --jmes-query JMES-QUERY] [--output OUTPUT] [-q, --quiet]
```


#### Command options
{: #secrets-manager-instance-management-destination-details-cli-options}

`--instance-id` (string)
:   Secrets Manager instance ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

`--destination-id` (string)
:   Destination ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

#### Example
{: #secrets-manager-instance-management-destination-details-examples}

Example request

```sh
ibmcloud secrets-manager-instance-management destination-details --instance-id=fe5c5c27-3e44-474a-9484-55892e12d6d1 --destination-id=ce8aa9a4-8cde-4b63-8156-d4a8b252beeb
```
{: pre}

### `ibmcloud secrets-manager-instance-management destination-update`
{: #secrets-manager-instance-management-cli-destination-update-command}

Update mutable fields (name, description) on a destination for your Vault Dedicated cluster.

```sh
ibmcloud secrets-manager-instance-management destination-update --instance-id INSTANCE-ID --destination-id DESTINATION-ID (--destination-patch (DESTINATION-PATCH | @DESTINATION-PATCH-FILE) | --name NAME --description DESCRIPTION) [--region REGION] [-j, --jmes-query JMES-QUERY] [--output OUTPUT] [-q, --quiet]
```


#### Command options
{: #secrets-manager-instance-management-destination-update-cli-options}

`--instance-id` (string)
:   Secrets Manager instance ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

`--destination-id` (string)
:   Destination ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

`--destination-patch` (generic map)
:   JSON Merge-Patch content for update_instance_destination. This JSON option can instead be provided by setting individual fields with other options. It is mutually exclusive with those options.

    Provide a JSON string option or specify a JSON file to read from by providing a filepath option that begins with a `@`, for example, `--destination-patch=@path/to/file.json`.

`--name` (string)
:   Updated name. This option provides a value for a sub-field of the JSON option 'destination-patch'. It is mutually exclusive with that option.

    The maximum length is `256` characters. The minimum length is `2` characters. The value must match regular expression `/^[A-Za-z0-9_][A-Za-z0-9_]*(?:_*-*\.*[A-Za-z0-9]*)*[A-Za-z0-9]+$/`.

`--description` (string)
:   Updated description. This option provides a value for a sub-field of the JSON option 'destination-patch'. It is mutually exclusive with that option.

    The maximum length is `1024` characters. The minimum length is `0` characters. The value must match regular expression `/(.*?)/`.

#### Example
{: #secrets-manager-instance-management-destination-update-examples}

Example request

```sh
ibmcloud secrets-manager-instance-management destination-update --instance-id=fe5c5c27-3e44-474a-9484-55892e12d6d1 --destination-id=ce8aa9a4-8cde-4b63-8156-d4a8b252beeb --destination-name=my-postgres-updated
```
{: pre}

### `ibmcloud secrets-manager-instance-management destination-delete`
{: #secrets-manager-instance-management-cli-destination-delete-command}

Delete a destination for your Vault Dedicated cluster.

```sh
ibmcloud secrets-manager-instance-management destination-delete --instance-id INSTANCE-ID --destination-id DESTINATION-ID [--region REGION] [-j, --jmes-query JMES-QUERY] [--output OUTPUT] [-q, --quiet]
```


#### Command options
{: #secrets-manager-instance-management-destination-delete-cli-options}

`--instance-id` (string)
:   Secrets Manager instance ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

`--destination-id` (string)
:   Destination ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

#### Example
{: #secrets-manager-instance-management-destination-delete-examples}

Example request

```sh
ibmcloud secrets-manager-instance-management destination-delete --instance-id=fe5c5c27-3e44-474a-9484-55892e12d6d1 --destination-id=ce8aa9a4-8cde-4b63-8156-d4a8b252beeb
```
{: pre}

## Hsm Destination
{: #secrets-manager-instance-management-h-sm-destination-cli}

Manage the HSM Destination for an SM instance.

### `ibmcloud secrets-manager-instance-management hsm-destinations`
{: #secrets-manager-instance-management-cli-hsm-destinations-command}

List all HSM destinations for your Vault Dedicated cluster.

```sh
ibmcloud secrets-manager-instance-management hsm-destinations --instance-id INSTANCE-ID [--region REGION] [-j, --jmes-query JMES-QUERY] [--output OUTPUT] [-q, --quiet]
```


#### Command options
{: #secrets-manager-instance-management-hsm-destinations-cli-options}

`--instance-id` (string)
:   Secrets Manager instance ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

#### Example
{: #secrets-manager-instance-management-hsm-destinations-examples}

Example request

```sh
ibmcloud secrets-manager-instance-management hsm-destinations --instance-id=<instance-id>
```
{: pre}

### `ibmcloud secrets-manager-instance-management hsm-destination-create`
{: #secrets-manager-instance-management-cli-hsm-destination-create-command}

Create the HSM destination for your Vault Dedicated cluster.

```sh
ibmcloud secrets-manager-instance-management hsm-destination-create --instance-id INSTANCE-ID --name NAME --vendor thales_luna [--description DESCRIPTION] [--region REGION] [-j, --jmes-query JMES-QUERY] [--output OUTPUT] [-q, --quiet]
```


#### Command options
{: #secrets-manager-instance-management-hsm-destination-create-cli-options}

`--instance-id` (string)
:   Secrets Manager instance ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

`--name` (string)
:   Human-readable display name. Required. Required.

    The maximum length is `128` characters. The minimum length is `2` characters. The value must match regular expression `/^[A-Za-z0-9_][A-Za-z0-9_]*(?:_*-*\.*[A-Za-z0-9]*)*[A-Za-z0-9]+$/`.

`--vendor` (string)
:   HSM vendor. Immutable after creation. Currently only `thales_luna` is accepted. Required.

    Allowable values are: `thales_luna`.

`--description` (string)
:   Optional description.

    The maximum length is `1024` characters. The minimum length is `0` characters. The value must match regular expression `/^(.*?)$/`.

#### Example
{: #secrets-manager-instance-management-hsm-destination-create-examples}

Example request

```sh
ibmcloud secrets-manager-instance-management hsm-destination-create --instance-id=<instance-id> --name=prod-hsm-destination --vendor=thales_luna
```
{: pre}

### `ibmcloud secrets-manager-instance-management hsm-destination`
{: #secrets-manager-instance-management-cli-hsm-destination-command}

Get the HSM destination for your Vault Dedicated cluster.

```sh
ibmcloud secrets-manager-instance-management hsm-destination --instance-id INSTANCE-ID --destination-id DESTINATION-ID [--region REGION] [-j, --jmes-query JMES-QUERY] [--output OUTPUT] [-q, --quiet]
```


#### Command options
{: #secrets-manager-instance-management-hsm-destination-cli-options}

`--instance-id` (string)
:   Secrets Manager instance ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

`--destination-id` (string)
:   Destination ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

#### Example
{: #secrets-manager-instance-management-hsm-destination-examples}

Example request

```sh
ibmcloud secrets-manager-instance-management hsm-destination --instance-id=<instance-id> --destination-id=<destination-id>
```
{: pre}

### `ibmcloud secrets-manager-instance-management hsm-destination-update`
{: #secrets-manager-instance-management-cli-hsm-destination-update-command}

Update the name or description of the HSM destination.

```sh
ibmcloud secrets-manager-instance-management hsm-destination-update --instance-id INSTANCE-ID --destination-id DESTINATION-ID (--hsm-destination-patch (HSM-DESTINATION-PATCH | @HSM-DESTINATION-PATCH-FILE) | --name NAME --description DESCRIPTION) [--region REGION] [-j, --jmes-query JMES-QUERY] [--output OUTPUT] [-q, --quiet]
```


#### Command options
{: #secrets-manager-instance-management-hsm-destination-update-cli-options}

`--instance-id` (string)
:   Secrets Manager instance ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

`--destination-id` (string)
:   Destination ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

`--hsm-destination-patch` (generic map)
:   JSON Merge-Patch content for update_instance_hsm_destination. This JSON option can instead be provided by setting individual fields with other options. It is mutually exclusive with those options.

    Provide a JSON string option or specify a JSON file to read from by providing a filepath option that begins with a `@`, for example, `--hsm-destination-patch=@path/to/file.json`.

`--name` (string)
:   Updated display name for the destination. This option provides a value for a sub-field of the JSON option 'hsm-destination-patch'. It is mutually exclusive with that option.

    The maximum length is `128` characters. The minimum length is `2` characters. The value must match regular expression `/^[A-Za-z0-9_][A-Za-z0-9_]*(?:_*-*\.*[A-Za-z0-9]*)*[A-Za-z0-9]+$/`.

`--description` (string)
:   Updated description for the destination. Set to empty string to clear. This option provides a value for a sub-field of the JSON option 'hsm-destination-patch'. It is mutually exclusive with that option.

    The maximum length is `1024` characters. The minimum length is `0` characters. The value must match regular expression `/^(.*?)$/`.

#### Example
{: #secrets-manager-instance-management-hsm-destination-update-examples}

Example request

```sh
ibmcloud secrets-manager-instance-management hsm-destination-update --instance-id=<instance-id> --destination-id=<destination-id> --hsm-destination-patch='{"name":"prod-hsm-destination-renamed"}'
```
{: pre}

### `ibmcloud secrets-manager-instance-management hsm-destination-delete`
{: #secrets-manager-instance-management-cli-hsm-destination-delete-command}

Delete the HSM destination and all of its sub-resources.

```sh
ibmcloud secrets-manager-instance-management hsm-destination-delete --instance-id INSTANCE-ID --destination-id DESTINATION-ID [--region REGION] [-j, --jmes-query JMES-QUERY] [--output OUTPUT] [-q, --quiet]
```


#### Command options
{: #secrets-manager-instance-management-hsm-destination-delete-cli-options}

`--instance-id` (string)
:   Secrets Manager instance ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

`--destination-id` (string)
:   Destination ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

#### Example
{: #secrets-manager-instance-management-hsm-destination-delete-examples}

Example request

```sh
ibmcloud secrets-manager-instance-management hsm-destination-delete --instance-id=<instance-id> --destination-id=<destination-id>
```
{: pre}

### `ibmcloud secrets-manager-instance-management hsm-destination-health-get`
{: #secrets-manager-instance-management-cli-hsm-destination-health-get-command}

Get the persisted health snapshot of the HSM destination.

```sh
ibmcloud secrets-manager-instance-management hsm-destination-health-get --instance-id INSTANCE-ID --destination-id DESTINATION-ID [--region REGION] [-j, --jmes-query JMES-QUERY] [--output OUTPUT] [-q, --quiet]
```


#### Command options
{: #secrets-manager-instance-management-hsm-destination-health-get-cli-options}

`--instance-id` (string)
:   Secrets Manager instance ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

`--destination-id` (string)
:   Destination ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

#### Example
{: #secrets-manager-instance-management-hsm-destination-health-get-examples}

Example request

```sh
ibmcloud secrets-manager-instance-management hsm-destination-health-get --instance-id=<instance-id> --destination-id=<destination-id>
```
{: pre}

### `ibmcloud secrets-manager-instance-management trigger-hsm-destination-health`
{: #secrets-manager-instance-management-cli-trigger-hsm-destination-health-command}

Trigger an asynchronous health check of the HSM destination.

```sh
ibmcloud secrets-manager-instance-management trigger-hsm-destination-health --instance-id INSTANCE-ID --destination-id DESTINATION-ID [--region REGION] [-j, --jmes-query JMES-QUERY] [--output OUTPUT] [-q, --quiet]
```


#### Command options
{: #secrets-manager-instance-management-trigger-hsm-destination-health-cli-options}

`--instance-id` (string)
:   Secrets Manager instance ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

`--destination-id` (string)
:   Destination ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

#### Example
{: #secrets-manager-instance-management-trigger-hsm-destination-health-examples}

Example request

```sh
ibmcloud secrets-manager-instance-management hsm-destination-health-check --instance-id=<instance-id> --destination-id=<destination-id>
```
{: pre}

### `ibmcloud secrets-manager-instance-management hsm-destination-apply`
{: #secrets-manager-instance-management-cli-hsm-destination-apply-command}

Apply the staged HSM configuration of the destination.

```sh
ibmcloud secrets-manager-instance-management hsm-destination-apply --instance-id INSTANCE-ID --destination-id DESTINATION-ID [--region REGION] [-j, --jmes-query JMES-QUERY] [--output OUTPUT] [-q, --quiet]
```


#### Command options
{: #secrets-manager-instance-management-hsm-destination-apply-cli-options}

`--instance-id` (string)
:   Secrets Manager instance ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

`--destination-id` (string)
:   Destination ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

#### Example
{: #secrets-manager-instance-management-hsm-destination-apply-examples}

Example request

```sh
ibmcloud secrets-manager-instance-management hsm-destination-apply --instance-id=<instance-id> --destination-id=<destination-id>
```
{: pre}

## Hsm Ha Groups
{: #secrets-manager-instance-management-h-smha-groups-cli}

Manage HSM HA Groups within an HSM Destination.

### `ibmcloud secrets-manager-instance-management hsm-ha-groups`
{: #secrets-manager-instance-management-cli-hsm-ha-groups-command}

List the HSM HA Groups of the HSM destination.

```sh
ibmcloud secrets-manager-instance-management hsm-ha-groups --instance-id INSTANCE-ID --destination-id DESTINATION-ID [--region REGION] [-j, --jmes-query JMES-QUERY] [--output OUTPUT] [-q, --quiet]
```


#### Command options
{: #secrets-manager-instance-management-hsm-ha-groups-cli-options}

`--instance-id` (string)
:   Secrets Manager instance ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

`--destination-id` (string)
:   Destination ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

#### Example
{: #secrets-manager-instance-management-hsm-ha-groups-examples}

Example request

```sh
ibmcloud secrets-manager-instance-management ha-groups --instance-id=<instance-id> --destination-id=<destination-id>
```
{: pre}

### `ibmcloud secrets-manager-instance-management hsm-ha-group-create`
{: #secrets-manager-instance-management-cli-hsm-ha-group-create-command}

Create an HA group in the HSM destination.

```sh
ibmcloud secrets-manager-instance-management hsm-ha-group-create --instance-id INSTANCE-ID --destination-id DESTINATION-ID --name NAME --group-label GROUP-LABEL --group-serial GROUP-SERIAL --member-serials MEMBER-SERIALS [--description DESCRIPTION] [--region REGION] [-j, --jmes-query JMES-QUERY] [--output OUTPUT] [-q, --quiet]
```


#### Command options
{: #secrets-manager-instance-management-hsm-ha-group-create-cli-options}

`--instance-id` (string)
:   Secrets Manager instance ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

`--destination-id` (string)
:   Destination ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

`--name` (string)
:   Human-readable display name. Required. Required.

    The maximum length is `128` characters. The minimum length is `2` characters. The value must match regular expression `/^[A-Za-z0-9_][A-Za-z0-9_]*(?:_*-*\.*[A-Za-z0-9]*)*[A-Za-z0-9]+$/`.

`--group-label` (string)
:   HA Group virtual token label. Immutable after creation. Required.

    The maximum length is `128` characters. The minimum length is `1` character. The value must match regular expression `/^[ -~]+$/`.

`--group-serial` (string)
:   HA Group serial number. Immutable after creation. Required.

    The maximum length is `64` characters. The minimum length is `1` character. The value must match regular expression `/^[0-9]+$/`.

`--member-serials` ([]string)
:   Ordered list of HSM node member serial numbers for this HA Group. At least one entry required. Max 100 unique members. Not linked to path resource IDs. Required.

    The list items must match regular expression `/^[0-9]+$/`. The maximum length is `100` items. The minimum length is `1` item.

`--description` (string)
:   Optional description.

    The maximum length is `1024` characters. The minimum length is `0` characters. The value must match regular expression `/^(.*?)$/`.

#### Example
{: #secrets-manager-instance-management-hsm-ha-group-create-examples}

Example request

```sh
ibmcloud secrets-manager-instance-management ha-group-create --instance-id=<instance-id> --destination-id=<destination-id> --name=prod-ha-group --group-label=<group-label> --group-serial=<group-serial> --member-serials=<serial-1>,<serial-2>
```
{: pre}

### `ibmcloud secrets-manager-instance-management hsm-ha-group`
{: #secrets-manager-instance-management-cli-hsm-ha-group-command}

Get an HA group of the HSM destination.

```sh
ibmcloud secrets-manager-instance-management hsm-ha-group --instance-id INSTANCE-ID --destination-id DESTINATION-ID --ha-group-id HA-GROUP-ID [--region REGION] [-j, --jmes-query JMES-QUERY] [--output OUTPUT] [-q, --quiet]
```


#### Command options
{: #secrets-manager-instance-management-hsm-ha-group-cli-options}

`--instance-id` (string)
:   Secrets Manager instance ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

`--destination-id` (string)
:   Destination ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

`--ha-group-id` (string)
:   The identifier of the HA Group to operate on. Matches the `id` field in the `HSMHAGroup` response schema. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

#### Example
{: #secrets-manager-instance-management-hsm-ha-group-examples}

Example request

```sh
ibmcloud secrets-manager-instance-management ha-group --instance-id=<instance-id> --destination-id=<destination-id> --ha-group-id=<ha-group-id>
```
{: pre}

### `ibmcloud secrets-manager-instance-management hsm-ha-group-update`
{: #secrets-manager-instance-management-cli-hsm-ha-group-update-command}

Update an HA group of the HSM destination.

```sh
ibmcloud secrets-manager-instance-management hsm-ha-group-update --instance-id INSTANCE-ID --destination-id DESTINATION-ID --ha-group-id HA-GROUP-ID (--hsmha-group-patch (HSMHA-GROUP-PATCH | @HSMHA-GROUP-PATCH-FILE) | --name NAME --description DESCRIPTION --member-serials MEMBER-SERIALS) [--region REGION] [-j, --jmes-query JMES-QUERY] [--output OUTPUT] [-q, --quiet]
```


#### Command options
{: #secrets-manager-instance-management-hsm-ha-group-update-cli-options}

`--instance-id` (string)
:   Secrets Manager instance ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

`--destination-id` (string)
:   Destination ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

`--ha-group-id` (string)
:   The identifier of the HA Group to operate on. Matches the `id` field in the `HSMHAGroup` response schema. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

`--hsmha-group-patch` (generic map)
:   JSON Merge-Patch content for update_instance_hsm_destination_ha_group. This JSON option can instead be provided by setting individual fields with other options. It is mutually exclusive with those options.

    Provide a JSON string option or specify a JSON file to read from by providing a filepath option that begins with a `@`, for example, `--hsmha-group-patch=@path/to/file.json`.

`--name` (string)
:   Updated display name for the HA Group. This option provides a value for a sub-field of the JSON option 'hsmha-group-patch'. It is mutually exclusive with that option.

    The maximum length is `128` characters. The minimum length is `2` characters. The value must match regular expression `/^[A-Za-z0-9_][A-Za-z0-9_]*(?:_*-*\.*[A-Za-z0-9]*)*[A-Za-z0-9]+$/`.

`--description` (string)
:   Updated description for the HA Group. Set to empty string to clear. This option provides a value for a sub-field of the JSON option 'hsmha-group-patch'. It is mutually exclusive with that option.

    The maximum length is `1024` characters. The minimum length is `0` characters. The value must match regular expression `/^(.*?)$/`.

`--member-serials` ([]string)
:   Update the member serial list. At least one entry required if supplied. Max 100 unique serials. Stages HSM config file change. This option provides a value for a sub-field of the JSON option 'hsmha-group-patch'. It is mutually exclusive with that option.

    The list items must match regular expression `/^[0-9]+$/`. The maximum length is `100` items. The minimum length is `1` item.

#### Example
{: #secrets-manager-instance-management-hsm-ha-group-update-examples}

Example request

```sh
ibmcloud secrets-manager-instance-management ha-group-update --instance-id=<instance-id> --destination-id=<destination-id> --ha-group-id=<ha-group-id> --member-serials=<serial-1>,<serial-2>
```
{: pre}

### `ibmcloud secrets-manager-instance-management hsm-ha-group-delete`
{: #secrets-manager-instance-management-cli-hsm-ha-group-delete-command}

Delete an HA group of the HSM destination.

```sh
ibmcloud secrets-manager-instance-management hsm-ha-group-delete --instance-id INSTANCE-ID --destination-id DESTINATION-ID --ha-group-id HA-GROUP-ID [--region REGION] [-j, --jmes-query JMES-QUERY] [--output OUTPUT] [-q, --quiet]
```


#### Command options
{: #secrets-manager-instance-management-hsm-ha-group-delete-cli-options}

`--instance-id` (string)
:   Secrets Manager instance ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

`--destination-id` (string)
:   Destination ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

`--ha-group-id` (string)
:   The identifier of the HA Group to operate on. Matches the `id` field in the `HSMHAGroup` response schema. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

#### Example
{: #secrets-manager-instance-management-hsm-ha-group-delete-examples}

Example request

```sh
ibmcloud secrets-manager-instance-management ha-group-delete --instance-id=<instance-id> --destination-id=<destination-id> --ha-group-id=<ha-group-id>
```
{: pre}

## Paths
{: #secrets-manager-instance-management-paths-cli}

Manage paths (nodes) as a direct sub-resource of the destination.

### `ibmcloud secrets-manager-instance-management hsm-paths`
{: #secrets-manager-instance-management-cli-hsm-paths-command}

List the paths of the HSM destination.

```sh
ibmcloud secrets-manager-instance-management hsm-paths --instance-id INSTANCE-ID --destination-id DESTINATION-ID [--region REGION] [-j, --jmes-query JMES-QUERY] [--output OUTPUT] [-q, --quiet]
```


#### Command options
{: #secrets-manager-instance-management-hsm-paths-cli-options}

`--instance-id` (string)
:   Secrets Manager instance ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

`--destination-id` (string)
:   Destination ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

#### Example
{: #secrets-manager-instance-management-hsm-paths-examples}

Example request

```sh
ibmcloud secrets-manager-instance-management hsm-paths --instance-id=<instance-id> --destination-id=<destination-id>
```
{: pre}

### `ibmcloud secrets-manager-instance-management hsm-path-create`
{: #secrets-manager-instance-management-cli-hsm-path-create-command}

Create a path in the HSM destination.

```sh
ibmcloud secrets-manager-instance-management hsm-path-create --instance-id INSTANCE-ID --destination-id DESTINATION-ID --name NAME --crn CRN [--description DESCRIPTION] [--region REGION] [-j, --jmes-query JMES-QUERY] [--output OUTPUT] [-q, --quiet]
```


#### Command options
{: #secrets-manager-instance-management-hsm-path-create-cli-options}

`--instance-id` (string)
:   Secrets Manager instance ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

`--destination-id` (string)
:   Destination ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

`--name` (string)
:   Human-readable display name. Required. Required.

    The maximum length is `128` characters. The minimum length is `2` characters. The value must match regular expression `/^[A-Za-z0-9_][A-Za-z0-9_]*(?:_*-*\.*[A-Za-z0-9]*)*[A-Za-z0-9]+$/`.

`--crn` (string)
:   CRN of the gateway through which the HSM is reached. Immutable after creation. Required.

    The maximum length is `512` characters. The minimum length is `9` characters. The value must match regular expression `/^crn:v[0-9](:([A-Za-z0-9-._~!$&'()*+,;=@\/]|%[0-9A-Z]{2})*){8}$/`.

`--description` (string)
:   Optional description.

    The maximum length is `1024` characters. The minimum length is `0` characters. The value must match regular expression `/^(.*?)$/`.

#### Example
{: #secrets-manager-instance-management-hsm-path-create-examples}

Example request

```sh
ibmcloud secrets-manager-instance-management hsm-path-create --instance-id=<instance-id> --destination-id=<destination-id> --name=hsm-node-1 --crn=<gateway-crn>
```
{: pre}

### `ibmcloud secrets-manager-instance-management hsm-path`
{: #secrets-manager-instance-management-cli-hsm-path-command}

Get a path of the HSM destination.

```sh
ibmcloud secrets-manager-instance-management hsm-path --instance-id INSTANCE-ID --destination-id DESTINATION-ID --path-id PATH-ID [--region REGION] [-j, --jmes-query JMES-QUERY] [--output OUTPUT] [-q, --quiet]
```


#### Command options
{: #secrets-manager-instance-management-hsm-path-cli-options}

`--instance-id` (string)
:   Secrets Manager instance ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

`--destination-id` (string)
:   Destination ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

`--path-id` (string)
:   Path ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

#### Example
{: #secrets-manager-instance-management-hsm-path-examples}

Example request

```sh
ibmcloud secrets-manager-instance-management hsm-path --instance-id=<instance-id> --destination-id=<destination-id> --path-id=<path-id>
```
{: pre}

### `ibmcloud secrets-manager-instance-management hsm-path-update`
{: #secrets-manager-instance-management-cli-hsm-path-update-command}

Update a path of the HSM destination.

```sh
ibmcloud secrets-manager-instance-management hsm-path-update --instance-id INSTANCE-ID --destination-id DESTINATION-ID --path-id PATH-ID (--path-patch (PATH-PATCH | @PATH-PATCH-FILE) | --name NAME --description DESCRIPTION) [--region REGION] [-j, --jmes-query JMES-QUERY] [--output OUTPUT] [-q, --quiet]
```


#### Command options
{: #secrets-manager-instance-management-hsm-path-update-cli-options}

`--instance-id` (string)
:   Secrets Manager instance ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

`--destination-id` (string)
:   Destination ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

`--path-id` (string)
:   Path ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

`--path-patch` (generic map)
:   JSON Merge-Patch content for update_instance_hsm_destination_path. This JSON option can instead be provided by setting individual fields with other options. It is mutually exclusive with those options.

    Provide a JSON string option or specify a JSON file to read from by providing a filepath option that begins with a `@`, for example, `--path-patch=@path/to/file.json`.

`--name` (string)
:   Updated display name for the path. This option provides a value for a sub-field of the JSON option 'path-patch'. It is mutually exclusive with that option.

    The maximum length is `128` characters. The minimum length is `2` characters. The value must match regular expression `/^[A-Za-z0-9_][A-Za-z0-9_]*(?:_*-*\.*[A-Za-z0-9]*)*[A-Za-z0-9]+$/`.

`--description` (string)
:   Updated description for the path. Set to empty string to clear. This option provides a value for a sub-field of the JSON option 'path-patch'. It is mutually exclusive with that option.

    The maximum length is `1024` characters. The minimum length is `0` characters. The value must match regular expression `/^(.*?)$/`.

#### Example
{: #secrets-manager-instance-management-hsm-path-update-examples}

Example request

```sh
ibmcloud secrets-manager-instance-management hsm-path-update --instance-id=<instance-id> --destination-id=<destination-id> --path-id=<path-id> --path-patch='{"name":"hsm-node-1-renamed"}'
```
{: pre}

### `ibmcloud secrets-manager-instance-management hsm-path-delete`
{: #secrets-manager-instance-management-cli-hsm-path-delete-command}

Delete a path of the HSM destination.

```sh
ibmcloud secrets-manager-instance-management hsm-path-delete --instance-id INSTANCE-ID --destination-id DESTINATION-ID --path-id PATH-ID [--region REGION] [-j, --jmes-query JMES-QUERY] [--output OUTPUT] [-q, --quiet]
```


#### Command options
{: #secrets-manager-instance-management-hsm-path-delete-cli-options}

`--instance-id` (string)
:   Secrets Manager instance ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

`--destination-id` (string)
:   Destination ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

`--path-id` (string)
:   Path ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

#### Example
{: #secrets-manager-instance-management-hsm-path-delete-examples}

Example request

```sh
ibmcloud secrets-manager-instance-management hsm-path-delete --instance-id=<instance-id> --destination-id=<destination-id> --path-id=<path-id>
```
{: pre}

### `ibmcloud secrets-manager-instance-management hsm-path-build`
{: #secrets-manager-instance-management-cli-hsm-path-build-command}

Build (provision) a path of the HSM destination.

```sh
ibmcloud secrets-manager-instance-management hsm-path-build --instance-id INSTANCE-ID --destination-id DESTINATION-ID --path-id PATH-ID [--region REGION] [-j, --jmes-query JMES-QUERY] [--output OUTPUT] [-q, --quiet]
```


#### Command options
{: #secrets-manager-instance-management-hsm-path-build-cli-options}

`--instance-id` (string)
:   Secrets Manager instance ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

`--destination-id` (string)
:   Destination ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

`--path-id` (string)
:   Path ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

#### Example
{: #secrets-manager-instance-management-hsm-path-build-examples}

Example request

```sh
ibmcloud secrets-manager-instance-management hsm-path-build --instance-id=<instance-id> --destination-id=<destination-id> --path-id=<path-id>
```
{: pre}

### `ibmcloud secrets-manager-instance-management hsm-path-health-check`
{: #secrets-manager-instance-management-cli-hsm-path-health-check-command}

Run a health check on a path of the HSM destination.

```sh
ibmcloud secrets-manager-instance-management hsm-path-health-check --instance-id INSTANCE-ID --destination-id DESTINATION-ID --path-id PATH-ID [--region REGION] [-j, --jmes-query JMES-QUERY] [--output OUTPUT] [-q, --quiet]
```


#### Command options
{: #secrets-manager-instance-management-hsm-path-health-check-cli-options}

`--instance-id` (string)
:   Secrets Manager instance ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

`--destination-id` (string)
:   Destination ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

`--path-id` (string)
:   Path ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

#### Example
{: #secrets-manager-instance-management-hsm-path-health-check-examples}

Example request

```sh
ibmcloud secrets-manager-instance-management hsm-path-health-check --instance-id=<instance-id> --destination-id=<destination-id> --path-id=<path-id>
```
{: pre}

### `ibmcloud secrets-manager-instance-management hsm-path-reset`
{: #secrets-manager-instance-management-cli-hsm-path-reset-command}

Reset a path of the HSM destination.

```sh
ibmcloud secrets-manager-instance-management hsm-path-reset --instance-id INSTANCE-ID --destination-id DESTINATION-ID --path-id PATH-ID [--region REGION] [-j, --jmes-query JMES-QUERY] [--output OUTPUT] [-q, --quiet]
```


#### Command options
{: #secrets-manager-instance-management-hsm-path-reset-cli-options}

`--instance-id` (string)
:   Secrets Manager instance ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

`--destination-id` (string)
:   Destination ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

`--path-id` (string)
:   Path ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

#### Example
{: #secrets-manager-instance-management-hsm-path-reset-examples}

Example request

```sh
ibmcloud secrets-manager-instance-management hsm-path-reset --instance-id=<instance-id> --destination-id=<destination-id> --path-id=<path-id>
```
{: pre}

## Server CAs
{: #secrets-manager-instance-management-server-c-as-cli}

Manage Server CA certificates for a path.

### `ibmcloud secrets-manager-instance-management hsm-server-cas`
{: #secrets-manager-instance-management-cli-hsm-server-cas-command}

List the server CAs of a path.

```sh
ibmcloud secrets-manager-instance-management hsm-server-cas --instance-id INSTANCE-ID --destination-id DESTINATION-ID --path-id PATH-ID [--region REGION] [-j, --jmes-query JMES-QUERY] [--output OUTPUT] [-q, --quiet]
```


#### Command options
{: #secrets-manager-instance-management-hsm-server-cas-cli-options}

`--instance-id` (string)
:   Secrets Manager instance ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

`--destination-id` (string)
:   Destination ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

`--path-id` (string)
:   Path ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

#### Example
{: #secrets-manager-instance-management-hsm-server-cas-examples}

Example request

```sh
ibmcloud secrets-manager-instance-management hsm-server-cas --instance-id=<instance-id> --destination-id=<destination-id> --path-id=<path-id>
```
{: pre}

### `ibmcloud secrets-manager-instance-management hsm-server-ca-create`
{: #secrets-manager-instance-management-cli-hsm-server-ca-create-command}

Create a server CA for a path.

```sh
ibmcloud secrets-manager-instance-management hsm-server-ca-create --instance-id INSTANCE-ID --destination-id DESTINATION-ID --path-id PATH-ID --name NAME --certificate CERTIFICATE [--description DESCRIPTION] [--region REGION] [-j, --jmes-query JMES-QUERY] [--output OUTPUT] [-q, --quiet]
```


#### Command options
{: #secrets-manager-instance-management-hsm-server-ca-create-cli-options}

`--instance-id` (string)
:   Secrets Manager instance ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

`--destination-id` (string)
:   Destination ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

`--path-id` (string)
:   Path ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

`--name` (string)
:   Human-readable display name. Required. Required.

    The maximum length is `128` characters. The minimum length is `2` characters. The value must match regular expression `/^[A-Za-z0-9_][A-Za-z0-9_]*(?:_*-*\.*[A-Za-z0-9]*)*[A-Za-z0-9]+$/`.

`--certificate` (string)
:   PEM-encoded Server CA certificate. Immutable after creation. Required.

    The maximum length is `65536` characters. The minimum length is `1` character. The value must match regular expression `/^-----BEGIN CERTIFICATE-----[\s\S]+-----END CERTIFICATE-----\s*$/`.

`--description` (string)
:   Optional description.

    The maximum length is `1024` characters. The minimum length is `0` characters. The value must match regular expression `/^(.*?)$/`.

#### Example
{: #secrets-manager-instance-management-hsm-server-ca-create-examples}

Example request

```sh
ibmcloud secrets-manager-instance-management hsm-server-ca-create --instance-id=<instance-id> --destination-id=<destination-id> --path-id=<path-id> --name=HSM1_Server_CA --certificate=<pem>
```
{: pre}

### `ibmcloud secrets-manager-instance-management hsm-server-ca`
{: #secrets-manager-instance-management-cli-hsm-server-ca-command}

Get a server CA of a path.

```sh
ibmcloud secrets-manager-instance-management hsm-server-ca --instance-id INSTANCE-ID --destination-id DESTINATION-ID --path-id PATH-ID --server-ca-id SERVER-CA-ID [--region REGION] [-j, --jmes-query JMES-QUERY] [--output OUTPUT] [-q, --quiet]
```


#### Command options
{: #secrets-manager-instance-management-hsm-server-ca-cli-options}

`--instance-id` (string)
:   Secrets Manager instance ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

`--destination-id` (string)
:   Destination ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

`--path-id` (string)
:   Path ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

`--server-ca-id` (string)
:   The identifier of the Server CA to operate on. Matches the `id` field in the `ServerCa` response schema. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

#### Example
{: #secrets-manager-instance-management-hsm-server-ca-examples}

Example request

```sh
ibmcloud secrets-manager-instance-management hsm-server-ca --instance-id=<instance-id> --destination-id=<destination-id> --path-id=<path-id> --server-ca-id=<server-ca-id>
```
{: pre}

### `ibmcloud secrets-manager-instance-management hsm-server-ca-update`
{: #secrets-manager-instance-management-cli-hsm-server-ca-update-command}

Update a server CA of a path.

```sh
ibmcloud secrets-manager-instance-management hsm-server-ca-update --instance-id INSTANCE-ID --destination-id DESTINATION-ID --path-id PATH-ID --server-ca-id SERVER-CA-ID (--server-ca-patch (SERVER-CA-PATCH | @SERVER-CA-PATCH-FILE) | --name NAME --description DESCRIPTION --status active) [--region REGION] [-j, --jmes-query JMES-QUERY] [--output OUTPUT] [-q, --quiet]
```


#### Command options
{: #secrets-manager-instance-management-hsm-server-ca-update-cli-options}

`--instance-id` (string)
:   Secrets Manager instance ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

`--destination-id` (string)
:   Destination ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

`--path-id` (string)
:   Path ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

`--server-ca-id` (string)
:   The identifier of the Server CA to operate on. Matches the `id` field in the `ServerCa` response schema. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

`--server-ca-patch` (generic map)
:   JSON Merge-Patch content for update_instance_hsm_destination_path_server_ca. This JSON option can instead be provided by setting individual fields with other options. It is mutually exclusive with those options.

    Provide a JSON string option or specify a JSON file to read from by providing a filepath option that begins with a `@`, for example, `--server-ca-patch=@path/to/file.json`.

`--name` (string)
:   Updated display name for the Server CA. This option provides a value for a sub-field of the JSON option 'server-ca-patch'. It is mutually exclusive with that option.

    The maximum length is `128` characters. The minimum length is `2` characters. The value must match regular expression `/^[A-Za-z0-9_][A-Za-z0-9_]*(?:_*-*\.*[A-Za-z0-9]*)*[A-Za-z0-9]+$/`.

`--description` (string)
:   Updated description. Set to empty string to clear. This option provides a value for a sub-field of the JSON option 'server-ca-patch'. It is mutually exclusive with that option.

    The maximum length is `1024` characters. The minimum length is `0` characters. The value must match regular expression `/^(.*?)$/`.

`--status` (string)
:   Set to 'active' to activate this certificate. Only 'active' is allowed. This option provides a value for a sub-field of the JSON option 'server-ca-patch'. It is mutually exclusive with that option.

    Allowable values are: `active`.

#### Example
{: #secrets-manager-instance-management-hsm-server-ca-update-examples}

Example request

```sh
ibmcloud secrets-manager-instance-management hsm-server-ca-update --instance-id=<instance-id> --destination-id=<destination-id> --path-id=<path-id> --server-ca-id=<server-ca-id> --server-ca-patch='{"name":"HSM1_Server_CA_renamed"}'
```
{: pre}

### `ibmcloud secrets-manager-instance-management hsm-server-ca-delete`
{: #secrets-manager-instance-management-cli-hsm-server-ca-delete-command}

Delete a server CA of a path.

```sh
ibmcloud secrets-manager-instance-management hsm-server-ca-delete --instance-id INSTANCE-ID --destination-id DESTINATION-ID --path-id PATH-ID --server-ca-id SERVER-CA-ID [--region REGION] [-j, --jmes-query JMES-QUERY] [--output OUTPUT] [-q, --quiet]
```


#### Command options
{: #secrets-manager-instance-management-hsm-server-ca-delete-cli-options}

`--instance-id` (string)
:   Secrets Manager instance ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

`--destination-id` (string)
:   Destination ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

`--path-id` (string)
:   Path ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

`--server-ca-id` (string)
:   The identifier of the Server CA to operate on. Matches the `id` field in the `ServerCa` response schema. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

#### Example
{: #secrets-manager-instance-management-hsm-server-ca-delete-examples}

Example request

```sh
ibmcloud secrets-manager-instance-management hsm-server-ca-delete --instance-id=<instance-id> --destination-id=<destination-id> --path-id=<path-id> --server-ca-id=<server-ca-id>
```
{: pre}

## Client Certificates
{: #secrets-manager-instance-management-client-certificates-cli}

Manage client certificates for mTLS authentication to the HSM.

### `ibmcloud secrets-manager-instance-management hsm-client-certificates`
{: #secrets-manager-instance-management-cli-hsm-client-certificates-command}

List the client certificates of the HSM destination.

```sh
ibmcloud secrets-manager-instance-management hsm-client-certificates --instance-id INSTANCE-ID --destination-id DESTINATION-ID [--region REGION] [-j, --jmes-query JMES-QUERY] [--output OUTPUT] [-q, --quiet]
```


#### Command options
{: #secrets-manager-instance-management-hsm-client-certificates-cli-options}

`--instance-id` (string)
:   Secrets Manager instance ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

`--destination-id` (string)
:   Destination ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

#### Example
{: #secrets-manager-instance-management-hsm-client-certificates-examples}

Example request

```sh
ibmcloud secrets-manager-instance-management hsm-client-certificates --instance-id=<instance-id> --destination-id=<destination-id>
```
{: pre}

### `ibmcloud secrets-manager-instance-management hsm-client-certificate-create`
{: #secrets-manager-instance-management-cli-hsm-client-certificate-create-command}

Create a client certificate for the HSM destination.

```sh
ibmcloud secrets-manager-instance-management hsm-client-certificate-create --instance-id INSTANCE-ID --destination-id DESTINATION-ID --name NAME [--description DESCRIPTION] [--region REGION] [-j, --jmes-query JMES-QUERY] [--output OUTPUT] [-q, --quiet]
```


#### Command options
{: #secrets-manager-instance-management-hsm-client-certificate-create-cli-options}

`--instance-id` (string)
:   Secrets Manager instance ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

`--destination-id` (string)
:   Destination ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

`--name` (string)
:   Human-readable display name. Required. Required.

    The maximum length is `128` characters. The minimum length is `2` characters. The value must match regular expression `/^[A-Za-z0-9_][A-Za-z0-9_]*(?:_*-*\.*[A-Za-z0-9]*)*[A-Za-z0-9]+$/`.

`--description` (string)
:   Optional description.

    The maximum length is `1024` characters. The minimum length is `0` characters. The value must match regular expression `/^(.*?)$/`.

#### Example
{: #secrets-manager-instance-management-hsm-client-certificate-create-examples}

Example request

```sh
ibmcloud secrets-manager-instance-management hsm-client-certificate-create --instance-id=<instance-id> --destination-id=<destination-id> --name=hsm-client-cert-prod
```
{: pre}

### `ibmcloud secrets-manager-instance-management hsm-client-certificate`
{: #secrets-manager-instance-management-cli-hsm-client-certificate-command}

Get a client certificate of the HSM destination.

```sh
ibmcloud secrets-manager-instance-management hsm-client-certificate --instance-id INSTANCE-ID --destination-id DESTINATION-ID --cert-id CERT-ID [--region REGION] [-j, --jmes-query JMES-QUERY] [--output OUTPUT] [-q, --quiet]
```


#### Command options
{: #secrets-manager-instance-management-hsm-client-certificate-cli-options}

`--instance-id` (string)
:   Secrets Manager instance ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

`--destination-id` (string)
:   Destination ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

`--cert-id` (string)
:   The identifier of the Client Certificate to operate on. Matches the `id` field in the `ClientCertificate` response schema. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

#### Example
{: #secrets-manager-instance-management-hsm-client-certificate-examples}

Example request

```sh
ibmcloud secrets-manager-instance-management hsm-client-certificate --instance-id=<instance-id> --destination-id=<destination-id> --cert-id=<cert-id>
```
{: pre}

### `ibmcloud secrets-manager-instance-management hsm-client-certificate-update`
{: #secrets-manager-instance-management-cli-hsm-client-certificate-update-command}

Update a client certificate of the HSM destination.

```sh
ibmcloud secrets-manager-instance-management hsm-client-certificate-update --instance-id INSTANCE-ID --destination-id DESTINATION-ID --cert-id CERT-ID (--client-certificate-patch (CLIENT-CERTIFICATE-PATCH | @CLIENT-CERTIFICATE-PATCH-FILE) | --name NAME --description DESCRIPTION --status STATUS --signed-cert SIGNED-CERT) [--region REGION] [-j, --jmes-query JMES-QUERY] [--output OUTPUT] [-q, --quiet]
```


#### Command options
{: #secrets-manager-instance-management-hsm-client-certificate-update-cli-options}

`--instance-id` (string)
:   Secrets Manager instance ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

`--destination-id` (string)
:   Destination ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

`--cert-id` (string)
:   The identifier of the Client Certificate to operate on. Matches the `id` field in the `ClientCertificate` response schema. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

`--client-certificate-patch` (generic map)
:   JSON Merge-Patch content for update_instance_hsm_destination_client_certificate. This JSON option can instead be provided by setting individual fields with other options. It is mutually exclusive with those options.

    Provide a JSON string option or specify a JSON file to read from by providing a filepath option that begins with a `@`, for example, `--client-certificate-patch=@path/to/file.json`.

`--name` (string)
:   Updated display name for the certificate. This option provides a value for a sub-field of the JSON option 'client-certificate-patch'. It is mutually exclusive with that option.

    The maximum length is `128` characters. The minimum length is `2` characters. The value must match regular expression `/^[A-Za-z0-9_][A-Za-z0-9_]*(?:_*-*\.*[A-Za-z0-9]*)*[A-Za-z0-9]+$/`.

`--description` (string)
:   Updated description. Set to empty string to clear. This option provides a value for a sub-field of the JSON option 'client-certificate-patch'. It is mutually exclusive with that option.

    The maximum length is `1024` characters. The minimum length is `0` characters. The value must match regular expression `/^(.*?)$/`.

`--status` (string)
:   Set to 'active' to activate this certificate. Only 'active' is allowed. This option provides a value for a sub-field of the JSON option 'client-certificate-patch'. It is mutually exclusive with that option.

    Length must be `6` characters. The value must match regular expression `/^active$/`.

`--signed-cert` (string)
:   CA-signed certificate (PEM). Makes cert eligible for activation. This option provides a value for a sub-field of the JSON option 'client-certificate-patch'. It is mutually exclusive with that option.

    The maximum length is `65536` characters. The minimum length is `1` character. The value must match regular expression `/^-----BEGIN CERTIFICATE-----[\s\S]+-----END CERTIFICATE-----\s*$/`.

#### Example
{: #secrets-manager-instance-management-hsm-client-certificate-update-examples}

Example request

```sh
ibmcloud secrets-manager-instance-management hsm-client-certificate-update --instance-id=<instance-id> --destination-id=<destination-id> --cert-id=<cert-id> --client-certificate-patch='{"name":"hsm-client-cert-renamed"}'
```
{: pre}

### `ibmcloud secrets-manager-instance-management hsm-client-certificate-delete`
{: #secrets-manager-instance-management-cli-hsm-client-certificate-delete-command}

Delete a client certificate of the HSM destination.

```sh
ibmcloud secrets-manager-instance-management hsm-client-certificate-delete --instance-id INSTANCE-ID --destination-id DESTINATION-ID --cert-id CERT-ID [--region REGION] [-j, --jmes-query JMES-QUERY] [--output OUTPUT] [-q, --quiet]
```


#### Command options
{: #secrets-manager-instance-management-hsm-client-certificate-delete-cli-options}

`--instance-id` (string)
:   Secrets Manager instance ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

`--destination-id` (string)
:   Destination ID. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

`--cert-id` (string)
:   The identifier of the Client Certificate to operate on. Matches the `id` field in the `ClientCertificate` response schema. Required.

    Length must be `36` characters. The value must match regular expression `/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/`.

#### Example
{: #secrets-manager-instance-management-hsm-client-certificate-delete-examples}

Example request

```sh
ibmcloud secrets-manager-instance-management hsm-client-certificate-delete --instance-id=<instance-id> --destination-id=<destination-id> --cert-id=<cert-id>
```
{: pre}

## Schema examples
{: #secrets-manager-instance-management-schema-examples}

The following schema examples represent the data that you need to specify for a command option. These examples model the data structure and include placeholder values for the expected value type. When you run a command, replace these values with the values that apply to your environment as appropriate.

### CreateDestinationRequest
{: #cli-create-destination-request-example-schema}

The following example shows the format of the CreateDestinationRequest object.

```json

{
  "name" : "my-postgres",
  "type" : "ibm_cloud_database",
  "description" : "Production PostgreSQL database",
  "crn" : "crn:v1:bluemix:public:databases-for-postgresql:us-south:a/e91c8f42b3d74e1a9c2f05d8b67a3e10:3f8b1c7a-9d42-4e6f-b8a5-2c1d9e7f4b83::"
}
```
{: codeblock}
