# PostgreSQL Database

This statefulset use a PostgreSQL 15 Image. Details can be found [here.](https://catalog.redhat.com/software/containers/rhel9/postgresql-15/63f763f779eb1214c4d6fcf6?container-tabs=overview)

## Deploy a PostgreSQL Instance

If you want a persistent RHBK install, you need a database. This overlay will deploy a simple PostgreSQL statefulset and PVC within the `keycloak` namespace. It also creates a service and secret to enable RHBK to connect to PostgreSQL.

> **NOTE:** The credentials created by the SecretGenerator in the overlay, are stored in a secret and consumed by both Postgres during database init, and Keycloak when connecting. Adjust to fit your environment.

> **NOTE:** Keycloak will be configure to use external databases for High Availability. However, this configuration can be used for developemnt and testing purposes.

### Manually deploy a PostgreSQL instance using OC Client

Replace `<env>` with the correct directory.

```bash
oc create -k postgressql/overlays/<env>
```

Verify the Postgres StatefulSet has deployed successfully

```bash
oc get pods -n keycloak
NAME              READY   STATUS    RESTARTS   AGE
postgres-rhbk-0   1/1     Running   0          23s
```
