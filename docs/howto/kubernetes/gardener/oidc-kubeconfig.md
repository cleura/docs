---
description: Obtain an IdP-based kubeconfig and use it with kubectl and kubelogin
---
# Using an IdP-based kubeconfig

Once you have [configured an external IdP](configure-external-idp.md) for a shoot cluster, you can access that cluster with a kubeconfig that authenticates via the IdP, instead of a client certificate.
In this guide, you will obtain a kubeconfig like this, install the required plugin, and log in.

## Prerequisites

* The cluster uses an Authentication Configuration that has already been applied to it.
  In other words, the cluster has been reconciled after the configuration was created, updated, or assigned.
* You have `kubectl` installed on your local computer.
  You may install it by following [the official documentation](https://kubernetes.io/docs/tasks/tools/#kubectl).
* You know which issuer and which audience (client ID) you want to use for the login.

## Obtaining the IdP-based kubeconfig

In {{gui}}, open the shoot properties and go to the *KubeConfig* tab.
In the *OIDC kube config* section, select the *Issuer* and *Audience* you want to use.
Click *Generate config*.

![The KubeConfig tab with the IdP-based kubeconfig options](assets/idp_kubeconfig_generate_light.png#only-light)
![The KubeConfig tab with the IdP-based kubeconfig options](assets/idp_kubeconfig_generate_dark.png#only-dark)

The config will appear in the text box below.
Click the *Download KubeConfig* button.

![Download the IdP-based kubeconfig](assets/idp_kubeconfig_download_light.png#only-light)
![Download the IdP-based kubeconfig](assets/idp_kubeconfig_download_dark.png#only-dark)

The downloaded file resembles the [certificate-based kubeconfig](kubectl.md), except that its user entry does not contain a client certificate.
Instead, it configures the [kubelogin](https://github.com/int128/kubelogin) plugin (the `kubectl oidc-login` command) as an [exec credential plugin](https://kubernetes.io/docs/reference/access-authn-authz/authentication/#exec-plugins).
For the exact structure of the file, refer to the [reference section on OIDC kubeconfigs](../../../reference/services/kubernetes/gardener/index.md#oidc-kubeconfig).

## Installing the kubelogin plugin

The IdP-based kubeconfig relies on the [kubelogin](https://github.com/int128/kubelogin) plugin, which is *not* shipped with `kubectl`.
You may install the latest release via Homebrew or Krew.

=== "Homebrew (Linux, macOS)"
    ```bash
    brew install kubelogin
    ```
=== "Krew (Linux, macOS, Windows)"
    ```bash
    kubectl krew install oidc-login
    ```

To verify the installation, get the plugin version:

```console
$ kubectl oidc-login version
kubelogin version 1.36.5 (go1.27.4 darwin_arm64)
```

??? note "kubelogin"
    The plugin that this guide refers to is [int128/kubelogin](https://github.com/int128/kubelogin), which provides the `kubectl oidc-login` command.
    It is *not* the Azure `kubelogin` plugin, which provides the `azlogin` command.

## Logging in

Point `kubectl` at the kubeconfig that you have downloaded by exporting the `KUBECONFIG` environment variable.

```bash
export KUBECONFIG=~/.kube/<name_of_the_downloaded_file>.yaml
```

Then, issue any command against the cluster:

```console
$ kubectl get nodes
NAME                                           STATUS   ROLES    AGE   VERSION
shoot--pqrxyz--myshoot-w2itp3-z1-6d848-2jrst   Ready    worker   29h   v1.36.8
shoot--pqrxyz--myshoot-w2itp3-z1-6d848-69zmn   Ready    worker   29h   v1.36.8
shoot--pqrxyz--myshoot-w2itp3-z1-6d848-gg4bw   Ready    worker   29h   v1.36.8
```

On the first command, your web browser opens, and you log in at your IdP.
Once the login has completed, `kubectl` continues with your command.

Afterward, kubelogin caches the tokens locally and refreshes them transparently.
You only need to log in again when your IdP session expires.
If you want to log out, delete the token cache with the following command:

```bash
kubectl oidc-login clean
```

After that, the next `kubectl` command will open the browser again.

## Troubleshooting

* **The browser does not open.**
  On a machine without a web browser, you can follow the manual procedure described in the [upstream Kubernetes documentation](https://kubernetes.io/docs/reference/access-authn-authz/authentication/#option-1-oidc-authenticator), in which you obtain the tokens from your IdP some other way, and hand them to `kubectl` explicitly.
* **The cluster rejects your token.**
  Make sure that the audience of the token is one of the audiences configured for the issuer, and that the claims of the token satisfy all of the [validation rules](../../../reference/services/kubernetes/gardener/index.md#validation-rules) that you have defined.
* **The cluster does not accept any IdP tokens yet.**
  The Authentication Configuration may not have been applied to the cluster yet.
  Make sure you [have reconciled the affected clusters](configure-external-idp.md#reconciling-the-affected-clusters).
