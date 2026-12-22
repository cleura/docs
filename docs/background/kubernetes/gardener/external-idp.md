---
description: How external IdP authentication of Gardener-based Kubernetes clusters works
---
# External IdP authentication

In {{brand}}, you can authenticate to a [{{k8s_management_service}}](../../../howto/kubernetes/gardener/index.md)-based Kubernetes cluster with a [JSON Web Token (JWT)](https://en.wikipedia.org/wiki/JSON_Web_Token) that is issued by an identity provider (IdP) of your own, such as Keycloak, Entra ID, or GitHub.
By default, in contrast, you access your clusters with the [certificate-based kubeconfig files](../../../howto/kubernetes/gardener/kubectl.md) that we generate for you.

## Why use an external IdP

A certificate-based kubeconfig file gives you a client certificate with a time-limited validity.
Authenticating via an external IdP changes this model in three useful ways.

* **Short-lived credentials.** The tokens that your IdP issues expire on their own, often well within an hour, so you never have to rotate credentials by hand.
* **Existing infrastructure.** You can reuse the single sign-on, multi-factor authentication, and group management that your organization already operates.
* **Central revocation.** When you disable an account at the IdP, that account loses access to your clusters immediately, without waiting for any certificate to expire.

## How it works

You start by defining an [Authentication Configuration](../../../reference/services/kubernetes/gardener/index.md), which lists one or more issuers, together with the claims that must be present in a token, and the way those claims are mapped to a Kubernetes user.
Then, you assign the configuration to a shoot cluster, either when you create the cluster or later.

Because {{k8s_management_service}} manages the control plane of your clusters, it pushes the configuration to the control plane on your behalf, where the cluster stores it as a [ConfigMap](https://kubernetes.io/docs/concepts/configuration/configmap/).
From that moment on, the cluster's API server accepts any JWT signed by one of the listed issuers, with an audience that matches one of the configured values and claims that satisfy all the validation rules you defined.
You may read more about this feature in the [upstream Gardener documentation](https://gardener.cloud/docs/guides/administer-shoots/oidc-login/).

Please note that changing an existing configuration does not take effect on its own.
The affected shoot clusters must be reconciled, after which the new configuration is applied.

## How you log in

An IdP-based kubeconfig does not carry a token.
Instead, it configures the [kubelogin](https://github.com/int128/kubelogin) plugin (available as `kubectl oidc-login`) to fetch a fresh token from your issuer on demand.
On the first `kubectl` command, your web browser opens, and you log in at the issuer.
After that, `kubectl` refreshes the short-lived tokens transparently, and you only need to log in again when your session at the IdP expires.

If you prefer not to install the plugin, you can also follow the manual procedure described in the [upstream Kubernetes documentation](https://kubernetes.io/docs/reference/access-authn-authz/authentication/#option-1-oidc-authenticator), in which you obtain the tokens from your IdP some other way, and hand them to `kubectl` explicitly.

## Multiple issuers

A single Authentication Configuration may list several issuers.
A shoot cluster that uses such a configuration then accepts tokens from all of the listed issuers, which is convenient when, for example, humans log in via one IdP and automation tools via another.
Adding an issuer later means updating the configuration, which again requires reconciling the affected clusters.

## Required permissions

Managing Authentication Configurations in {{brand}} requires the *Openstack* privilege to be set to *Full Access*, which grants unrestricted access to all OpenStack projects.
An Authentication Configuration can be assigned to shoot clusters in any OpenStack project and region, and a user with access to a single project only must not be able to change the authentication behavior of clusters they have no access to.

## Security considerations

A cluster that trusts an issuer accepts everything that the issuer signs, within the limits that your validation rules set.
Keep in mind that a token's group claims determine which roles a user obtains inside the cluster.
Consequently, if the issuer is shared with accounts that you do not manage, those accounts may carry group memberships (such as `cluster-admin`) that you did not intend to honor.
For that reason, you should always pair a shared issuer with strict claim validation rules, and it is your responsibility to ensure those rules are correct.

!!! warning
    If you add an issuer shared with users outside your control, make sure to configure claim validation rules that restrict access to exactly the accounts you intend to allow.
    Without such rules, any account that can obtain a token from that issuer may be able to access your clusters.
