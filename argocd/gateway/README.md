# Argo CD external HTTPS gateway

These manifests prepare a public Istio Gateway API gateway for
`argocd.tpcloudlab.co.uk`. They have been applied in the lab but are not wired
to an Argo CD Application. Deployment creates a public load balancer/IP and can incur cost.
The UI will be internet reachable; confirm Entra authorization, local admin and
network restrictions meet your requirements before deploying.

The AKS Terraform extension keeps `argocd_server_insecure = false`. TLS must
also be authenticated from the gateway to Argo CD. The route is included for
the lab, but the ingress controller's handling of backend TLS is not verified.
The route selects Argo CD Service port 443; that port and Service port 80 both
target container port 8080 in the lab. A port number by itself does not prove
upstream TLS or certificate validation.
The policy is accepted by `istio.io/mesh-controller`; test enforcement through
the ingress gateway separately before making the application publicly available.
`backend-tls-probe-route.yaml` is a temporary exact-path diagnostic route; it is
not part of the permanent kustomization. Remove it after testing.
The sync workload creates both `argocd-gateway-tls` and `argocd-server-tls`
using the private-key-bearing Key Vault certificate secret and the separate
public `tpcloudlab-public-fullchain` secret; the lab Argo CD server has served
the wildcard certificate. The backend policy
validates `argocd.tpcloudlab.co.uk` and expects the issuing CA in ConfigMap
`argocd-server-ca-cert`, key `ca.crt`. This is the CA, not the private key or
the leaf certificate. The ConfigMap manifest contains the verified public CA
bundle; update it if the issuing chain changes. Confirm the chain and controller
behavior before exposure.

Before deployment:

1. The lab identity root has been applied and its client ID is configured in
   the service account and SecretProviderClass. If the identity is recreated,
   update both using the `gateway-identity` root's `client_id` output.
2. Confirm the vault, certificate name, tenant and OIDC issuer match the lab.
   The imported Key Vault certificate's private key must be exportable and the
   CSI provider must be able to reach the vault. The identity needs certificate
   and secret reads. A running sync pod is required for the Kubernetes secret.
3. Confirm cluster GatewayClass `istio` and BackendTLSPolicy support, provision
   and verify the wildcard certificate, trusted issuing CA, and confirm the
   Entra application's callback is the chosen URL.
4. Review and apply manifests from an authorized `kubectl` session. Verify the
   sync Deployment and TLS secret exist, then the Gateway is Programmed and the
   HTTPRoute Accepted. Retrieve the Gateway public IP and add a hosts entry, or
   configure DNS separately. Test the certificate chain and Entra sign-in.

The CSI sync creates two Kubernetes Secrets containing the same private key. Kubernetes
RBAC and cluster secret storage must be protected. The lab has CSI rotation
enabled and the full certificate chain synchronized. Plan
renewal and resynchronization, including updating the separate public full-chain secret.
Do not put private certificate material or passwords in this repo.

Microsoft documentation currently conflicts on Istio Gateway API support; verify
the installed cluster behavior before relying on this configuration. See
[Istio Gateway API](https://learn.microsoft.com/en-us/azure/aks/istio-gateway-api)
and [Istio add-on limitations](https://learn.microsoft.com/en-us/azure/aks/istio-about).
