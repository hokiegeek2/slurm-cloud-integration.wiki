# Keycloak Kubernetes Deployment

## Helm Chart

I personally use the [Bitnami Keycloak Helm chart](https://bitnami.com/stack/keycloak/helm). I use all the defaults with the exception of the Postgres database, which I deploy separately. 

## Postgres Database Deployment

The Postgres deployment utilizes a Persistent Volume with a local-storage class along with yaml that defines the Postgres service and stateful set.

### Persistent Volume yaml

```
apiVersion: v1
kind: PersistentVolume
metadata:
  name: postgres
spec:
  capacity:
    storage: 1Gi
  accessModes:
  - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  storageClassName: local-storage
  hostPath:
    path: /mnt/k8s/postgres/keycloak
```

### Postgres StatefulSet and Service yaml

```
apiVersion: v1
kind: Service
metadata:
  name: postgres
spec:
  ports:
  - name: pgql
    port: 5432
    targetPort: 5432
    protocol: TCP
  selector:
    app: postgres
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
spec:
  serviceName: "postgres"
  replicas: 1
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
      - name: postgres
        image: postgres:9.5
        env:
        - name: POSTGRES_USER
          value: root
        - name: POSTGRES_PASSWORD
          value: password
        - name: POSTGRES_DB
          value: keycloak
        ports:
        - containerPort: 5432
      terminationGracePeriodSeconds: 60
```

# Postgres Database Administration

## Logging in as Root
```
psql -d postgres
```
## Creating and Configuring Keycloak Postgres Resources

```
# Create Database and User
create database keycloak;
create user keycloak with password '<select password>';

# Grant keycloak Database Privileges
grant all on database keycloak TO keycloak;
```

## Bitnami Keycloak Deployment

### Keycloak values.yaml

Open a file entitled keycloak-values.yaml and add the following:

```
postgresql:
  enabled: false
externalDatabase:
  host: postgres
  user: keycloak
  password: <keycloak password>
  database: keycloak
```

### Keycloak Helm Deployment Command

```
helm install keycloak -f keycloak-values.yaml bitnami/keycloak
```

## Retrieving Keycloak Superuser Password

```
echo $(kubectl get secret --namespace default keycloak -o jsonpath="{.data.admin-password}" | base64 --decode)
```