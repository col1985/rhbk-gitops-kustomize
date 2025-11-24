# GitOps RBAC

## Enabling RBAC

Create cluster role to create, update, delete Keycloak CRs



### Add clusterRole using OC Client d

```bash
oc apply -f rbac/keycloak-gitops-access-clusterrole.yaml
```

### Add role to user using OC Client

```bash
oc adm policy add-role-to-user keycloak-gitops-access system:serviceaccount:openshift-gitops:openshift-gitops-argocd-application-controller -n keycloak
```
