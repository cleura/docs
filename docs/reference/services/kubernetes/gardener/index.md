---
description: Reference information on Gardener Authentication Configurations
---
# Authentication Configurations

With an Authentication Configuration, you can make a [shoot cluster](../../../../howto/kubernetes/gardener/create-shoot-cluster.md) accept [JSON Web Tokens (JWT)](https://en.wikipedia.org/wiki/JSON_Web_Token) that are issued by an external identity provider (IdP), instead of client certificates.

You may create several Authentication Configurations and reuse them across many shoot clusters.
You can manage them via the [{{gui}}](https://{{gui_domain}}).

## Fields

The following table lists the fields of an Authentication Configuration.

| Field     | Required  | Description |
| --------- | --------- | ----------- |
| `name`    | Yes       | The name of the Authentication Configuration, which must match the pattern `[a-z0-9]([a-z0-9\-]*[a-z0-9])?` and be at most 32 characters long. |
| `issuers` | Yes       | The list of identity providers whose tokens the cluster accepts, which must contain at least one entry. |

## Issuers

Each entry in the `issuers` list describes one identity provider.

| Field                     | Required  | Description |
| ------------------------- | --------- | ----------- |
| `alias`                   | Yes       | A short name that identifies the issuer within the Authentication Configuration, which must be 3 to 32 characters long and match the pattern `[a-z0-9]([a-z0-9\-]*[a-z0-9])?`. |
| `url`                     | Yes       | The URL of the issuer's OpenID Connect (OIDC) endpoint. |
| `audiences`               | Yes       | The list of audience values (OIDC client IDs) that the cluster accepts in a token's `aud` claim. |
| `audience_match_policy`   | No        | The policy that determines how a token's `aud` claim is matched against the values in `audiences`, of which only `MatchAny` is supported, meaning that the token is accepted if its claim matches any of the listed values. |
| `certificate_authority`   | No        | A base64-encoded bundle of PEM CA certificates that the cluster uses to validate the issuer's TLS certificate. |
| `claim_mappings`          | Yes       | The rules that map a token's claims to the attributes of a Kubernetes user, as described in [Claim mappings](#claim-mappings) below. |
| `claim_validation_rules`  | No        | The rules that a token's claims must satisfy before the token is accepted, as described in [Validation rules](#validation-rules) below. |
| `user_validation_rules`   | No        | The rules that the resulting Kubernetes user must satisfy before the request is authorized, as described in [Validation rules](#validation-rules) below. |

## Claim mappings

The `claim_mappings` object determines what kind of Kubernetes user a token becomes.

| Field         | Required  | Description |
| ------------- | --------- | ----------- |
| `username`    | Yes       | The mapping for the Kubernetes username, whose `claim` property names the claim to read and whose `prefix` property is assigned automatically by the system, in the form `oidc:<alias>:`, where `<alias>` is the alias of the issuer. |
| `groups`      | No        | The mapping for the Kubernetes groups of the user, which may be based on a `claim`, or on an `expression` that is evaluated against the token. |
| `uid`         | No        | The mapping for the unique identifier of the user, whose `claim` property names the claim to read. |
| `extra`       | No        | The additional key/value pairs to attach to the user, where each entry consists of a `key` and a `value_expression` that is evaluated against the token. |

The system prefixes every mapped group in the same way.
For example, when the alias of an issuer is `myidp`, a token whose username claim is `johndoe` becomes the Kubernetes user `oidc:myidp:johndoe`.

## Validation rules

You can restrict which tokens, and which users, are accepted using validation rules.

| Field                     | Location                  | Description |
| ------------------------- | ------------------------- | ----------- |
| `claim_rules`             | `claim_validation_rules`  | A list of rules, each of which consists of a `claim` and a `required_value`, such that a token is accepted only if the claim has the required value. |
| `expression_rules`        | `claim_validation_rules`  | A list of rules, each of which consists of an `expression` that is evaluated against the token's claims, and a `message` that explains the rule. |
| `user_validation_rules`   | top level                 | A list of rules, each of which consists of an `expression` that is evaluated against the mapped Kubernetes user, and a `message` that explains the rule. |

## OIDC kubeconfig

When a shoot cluster uses an Authentication Configuration, you can obtain a kubeconfig for every combination of issuer and audience in it.
Such a kubeconfig does not contain client certificates.
Instead, it configures [kubelogin](https://github.com/int128/kubelogin) (the `kubectl oidc-login` plugin) as an [exec credential plugin](https://kubernetes.io/docs/reference/access-authn-authz/authentication/#exec-plugins).
Each time `kubectl` needs a token, the plugin gets a fresh one from the issuer and opens a web browser for you to complete the login the first time.

The following example shows the structure of such a kubeconfig.
The values in it are illustrative.

```yaml
apiVersion: v1
kind: Config
clusters:
  -
    name: cluster-idp
    cluster:
      server: 'https://api.cluster-idp.example.com'
      certificate-authority-data: '<base64-string>'
contexts:
  -
    name: cluster-idp-oidc-keycloak
    context:
      cluster: cluster-idp
      user: oidc-keycloak
current-context: cluster-idp-oidc-keycloak
users:
  -
    name: oidc-keycloak
    user:
      exec:
        apiVersion: client.authentication.k8s.io/v1
        command: kubectl
        args:
          - oidc-login
          - get-token
          - '--oidc-issuer-url=https://idp.example.com'
          - '--oidc-client-id=kubernetes'
        interactiveMode: IfAvailable
```

The `--oidc-issuer-url` argument carries the URL of the issuer, and the `--oidc-client-id` argument carries the audience that the cluster accepts for that issuer.
