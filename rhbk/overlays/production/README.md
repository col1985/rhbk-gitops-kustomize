# Keycloak Production Cluster Configuration

Configuration for keycloak instnace that will be installed.

## Manually deploy Keycloak Instance

> **NOTE:** You will need to adjust the `patch-keycloak-cr.yaml` CR to set the correct hostname for your environment. Without this the instance will not launch successfully.

```yaml
- op: replace
  path: /spec/hostname/hostname
  value: https://keycloak.apps.example.com
- op: replace
  path: /spec/hostname/admin
  value: https://keycloak.apps.example.com
```

Using the OC client, run the follwoing command to deploy keyclak into the either `production` clusters.

```bash
oc apply -k rhbk/overlays/prod
```

Verify RHBK has deployed successfully.

```bash
oc get pods -n keycloak
NAME                             READY   STATUS    RESTARTS   AGE
keycloak-0                       1/1     Running   0          54m
postgres-rhbk-0                  1/1     Running   0          57m
rhbk-operator-5c8f8ff956-c4bqj   1/1     Running   0          24h
```

Discover the route and connect to your instance.

```bash
oc get route -n keycloak
NAME                            HOST/PORT                   PATH   SERVICES                  PORT   TERMINATION     WILDCARD
keycloak-ingress-27chd   keycloak.apps.example.com          keycloak-service   http   edge/Redirect   None
```

RHBK automatically generates a k8s secret containing initial admin credentials to enable admins to login.
