# Red Hat Build of Keycloak GitOps

This is the main repo for deploying Red Hat Build of Keycloak onto OpenShift via GitOps.

## Repository Details

Kustomize is used for deploying Red Hat Build of Keycloak (RHBK) to OpenShift, using kustomize manifests. A persistent version of PostgreSQL is enclosed to facilate deployment using Openshift StatefulSets.

### Prerequisites

Before attempting to install Keycloak via Openshift GitOps, ensure that the namespace exists in the target cluster and that the RHBK operator has been installed into the namespace. Once deployed, users can configure RHBK/Keycloak using either the standard Keycloak Admin UI or the KeycloakRealmImport CR provided by the Operator.

The namespace should be called `keycloak`.

The application should be created in Openshift GitOps (ArgoCD) either manually or via the application CRD.

### Base Configuration

+ [Base Configuration](rhbk/base/README.md)

### Cluster Configuration

+ [Dev](rhbk/overlays/development/README.md)
+ [Production](rhbk/overlays/production/README.md)

### Repository Structure

```bash
rhbk-gitops-kustomize
├── postgresql
│   ├── base
│   │   ├── kustomization.yaml
│   │   ├── postgres-internal-service.yaml
│   │   ├── postgres-pvc.yaml
│   │   └── postgres-statefulset.yaml
│   ├── overlays
│   │   ├── development
│   │   │   ├── kustomization.yaml
│   │   │   ├── patch-postgres-pvc.yaml
│   │   │   └── patch-postgres-statefulset.yaml
│   │   └── production
│   │       ├── kustomization.yaml
│   │       ├── patch-postgres-pvc.yaml
│   │       └── patch-postgres-statefulset.yaml
│   └── README.md
├── postman
│   ├── Keycloak-config-var.postman_environment.json
│   ├── keycloak-echo.postman_collection.json
│   ├── keycloak-echo.postman_environment.json
│   └── Keycloak.postman_collection.json
├── rbac
│   ├── keycloak-gitops-access-clusterrole.yaml
│   └── README.md
├── README.md
└── rhbk
    ├── base
    │   ├── keycloak-cr.yaml
    │   ├── kustomization.yaml
    │   └── README.md
    └── overlays
        ├── development
        │   ├── kustomization.yaml
        │   ├── patch-add-db-config-cr.yaml
        │   ├── patch-keycloak-cr.yaml
        │   └── README.md
        └── production
            ├── kustomization.yaml
            ├── patch-add-db-config-cr.yaml
            ├── patch-keycloak-cr.yaml
            └── README.md
```

### Useful Links

+ [Red Hat build of Keycloak Documentation](https://docs.redhat.com/en/documentation/red_hat_build_of_keycloak/26.0)
+ [Kustomize Documentation](https://kubectl.docs.kubernetes.io/)
+ [Openshift GitOps](https://docs.redhat.com/en/documentation/red_hat_openshift_gitops/1.15/html/understanding_openshift_gitops/index)
+ [ArgoCD Documentation](https://argo-cd.readthedocs.io/en/stable/developer-guide/docs-site/)

### Gotchas

Details of issues encountered during deployment and configuration of RHBK.
