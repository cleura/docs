---
description: How to configure external IdP authentication for a shoot cluster
---
# Configuring an external IdP

In this guide, you learn how to make your [shoot clusters](create-shoot-cluster.md) accept tokens that are issued by an external identity provider (IdP).
For background information on how this feature works, refer to the [external IdP authentication](../../../background/kubernetes/gardener/external-idp.md).

## Prerequisites

* You have access to the [{{gui}}](https://{{gui_domain}}).
* Your {{brand}} account has the *Openstack* privilege set to *Full Access*, which grants unrestricted access to all OpenStack projects.
  This privilege is required to manage Authentication Configurations.
* You operate, or you trust, an [OpenID Connect (OIDC)](https://openid.net/developers/how-connect-works/) identity provider.
  You need the URL of its issuer endpoint and the client IDs (audiences) that your users' and tools' tokens carry.
* The cluster that you want to protect has already been [created](create-shoot-cluster.md), or you are about to create it.

## Creating an Authentication Configuration

To create an Authentication Configuration, select Containers → [{{k8s_management_service}}](https://{{gui_domain}}/containers/gardener) in the side panel of the {{gui}}.
Then, open the *Authentication Configurations* section and click *Create configuration*.

![The Authentication Configurations section in {{gui}}](assets/idp_config_menu_01_light.png#only-light)
![The Authentication Configurations section in {{gui}}](assets/idp_config_menu_01_dark.png#only-dark)

A vertical pane titled *Create Authentication Configuration* slides in from the right, prompting you to enter the new configuration details.

![The dialog for creating an Authentication Configuration](assets/idp_config_create_01_light.png#only-light)
![The dialog for creating an Authentication Configuration](assets/idp_config_create_01_dark.png#only-dark)

Enter a name for the configuration.
The name may consist only of lowercase letters, digits, and hyphens, and may be up to 32 characters long.
For the exact rules, refer to the [reference section on Authentication Configurations](../../../reference/services/kubernetes/gardener/index.md).

The dialog provides one issuer entry by default, which you fill in below.
If you want the configuration to accept tokens from further issuers, add them with the :fontawesome-solid-circle-plus: icon in the *Issuers* section.
For each issuer, enter the following values.

* **Alias:** A short name that identifies the issuer within this configuration.
  This must be 3 to 32 characters long, and may consist only of lowercase letters, digits, and hyphens.
* **Issuer URL:** The URL of the issuer's OIDC endpoint.
* **Audiences:** The client IDs that the cluster will accept in a token's `aud` claim.
* **Audience match policy:** The policy that determines how a token's `aud` claim is matched against the listed audiences.
  Currently, only the value `MatchAny` is supported.
  It accepts a token if its claim matches any of the listed values.
* **Certificate authority (optional):** The base64-encoded PEM CA certificates that the cluster uses to validate the issuer's TLS certificate.
  If you leave the field empty, the cluster uses the public certificate authorities instead.

![The issuer details in the creation dialog](assets/idp_config_create_02_light.png#only-light)
![The issuer details in the creation dialog](assets/idp_config_create_02_dark.png#only-dark)

Next, define how the issuer's claims map to the attributes of a Kubernetes user.
At a minimum, you must specify the claim that provides the username.
Note that the system automatically prefixes the mapped username and groups with the issuer's alias, in the form `oidc:<alias>:`.
For example, if the alias is `myidp`, and the username claim of a token is `johndoe`, the resulting Kubernetes user is `oidc:myidp:johndoe`.
When you create RBAC objects, such as a RoleBinding, for such users, you must use the prefixed names.

![The claim mappings in the creation dialog](assets/idp_config_create_03_light.png#only-light)
![The claim mappings in the creation dialog](assets/idp_config_create_03_dark.png#only-dark)

Finally, you may restrict which tokens, and which users, are accepted by means of claim validation rules and user validation rules.

!!! warning
    If you add an issuer shared with users outside your control, configure claim validation rules that restrict access to exactly the accounts you intend to allow.
    Without such rules, any account that can obtain a token from that issuer may be able to access your clusters.

![The validation rules in the creation dialog](assets/idp_config_create_04_light.png#only-light)
![The validation rules in the creation dialog](assets/idp_config_create_04_dark.png#only-dark)

When you are done, click the *Create* button.
After the configuration is created, click its row to view all related details.

![Details of the new Authentication Configuration](assets/idp_config_create_done_light.png#only-light)
![Details of the new Authentication Configuration](assets/idp_config_create_done_dark.png#only-dark)

## Assigning a configuration to a cluster

You can assign an Authentication Configuration to a cluster when you create it, or later.

### At cluster creation time

When you [create a new cluster](create-shoot-cluster.md), the *Create Gardener Shoot Cluster* pane offers an *Authentication configuration* field.
Select the configuration you want the new cluster to use, then proceed with creation.

![Selecting an Authentication Configuration during cluster creation](assets/idp_config_assign_01_light.png#only-light)
![Selecting an Authentication Configuration during cluster creation](assets/idp_config_assign_01_dark.png#only-dark)

### For an existing cluster

For an existing cluster, select its row in the *Shoot Clusters* section of the {{gui}}, which opens the *Modify Gardener Shoot Cluster* pane.
Then, select the desired configuration in the *Authentication configuration* field, and confirm the change.

![Selecting an Authentication Configuration for an existing cluster](assets/idp_config_assign_02_light.png#only-light)
![Selecting an Authentication Configuration for an existing cluster](assets/idp_config_assign_02_dark.png#only-dark)

## Reconciling the affected clusters

Creating, updating, or assigning an Authentication Configuration does not automatically affect any cluster.
The configuration applies to affected clusters only after they have been reconciled.

To reconcile the clusters that use a configuration, open the *Authentication Configurations* section again.
Click the :material-dots-horizontal-circle: icon at the right of the configuration row.
From the drop-down menu that appears, select *Reconcile clusters*.

![Reconciling the clusters that use an Authentication Configuration](assets/idp_config_reconcile_01_light.png#only-light)
![Reconciling the clusters that use an Authentication Configuration](assets/idp_config_reconcile_01_dark.png#only-dark)

The reconciliation runs in the background.
When it is done, you can click the row to expand it.
You will see a *Clusters* tab that lists the affected clusters, together with the outcome of the last reconciliation of each of them (e.g., *Reconcile · Succeeded*).

![Finished reconciling the clusters that use an Authentication Configuration](assets/idp_config_reconcile_02_light.png#only-light)
![Finished reconciling the clusters that use an Authentication Configuration](assets/idp_config_reconcile_02_dark.png#only-dark)

Once the reconciliation has finished, the cluster accepts the tokens of the configured issuers, and you can [obtain an IdP-based kubeconfig](oidc-kubeconfig.md) for it.
