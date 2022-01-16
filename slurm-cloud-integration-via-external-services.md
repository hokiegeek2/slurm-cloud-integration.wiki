# Deploying Chapel Programs on Slurm via slurm-jupyterlab

The udp CHPL_COMM_SUBSTRATE is the most portable GASNET communication substrate, operating over TCP/IP.

Deploying Chapel programs (in this case Arkouda) on slurm via C spawner/srun requires a file such as this one:

```
#!/bin/bash
#
#SBATCH --job-name=arkouda-3-node
#SBATCH --output=/tmp/arkouda.out
#SBATCH --mem=4096
#SBATCH --ntasks=3
#SBATCH --uid=1000
#SBATCH --nodes=3

export CHPL_COMM_SUBSTRATE=udp
export GASNET_MASTERIP=ace
export SSH_SERVERS='finkel einhorn shickadance'
export GASNET_SPAWNFN=C
export GASNET_CSPAWN_CMD="srun -N%N %C"
/tmp/arkouda_server -nl 3
```

Chapel jobs can also be deployed via Slurm using the S spawner:

```
#!/bin/bash
#
#SBATCH --job-name=arkouda-3-node
#SBATCH --output=/tmp/arkouda.out
#SBATCH --mem=4096
#SBATCH --ntasks=3
#SBATCH --uid=1000
#SBATCH --nodes=3

export CHPL_COMM_SUBSTRATE=udp
export GASNET_MASTERIP=ace
export SSH_SERVERS='finkel einhorn shickadance'
export GASNET_SPAWNFN=S
/tmp/arkouda_server -nl 3
```

_Important note: to ensure one Chapel process per node, two elements must be present (1) --nodes parameter indicating number of hosts and (2) --ntasks with a number matching --nodes._

# Accessing Slurm Job from slurm-jupyter on k8s

Defining an external service enables access to an HPC app on Slurm such as Arkouda via slurm-jupyter in Kubernetes. As explained in this [excellent article](https://medium.com/@ManagedKube/kubernetes-access-external-services-e4fd643e5097), there are two elements to accessing an external, non-Kubernetes service: (1) a Service definition with no ClusterIP and (2) and Endpoints definition that maps the Service to an external IP address/hostname and port. Examples of each are as follows:

```
apiVersion: v1
kind: Service
metadata:
  name: arkouda
spec:
  ports:
    - protocol: TCP
      port: 5555
      targetPort: 5555

---------------------------------

apiVersion: v1
kind: Endpoints
metadata:
  name: arkouda
subsets:
  - addresses:
      - ip: 19.168.1.11
    ports:
      - port: 5555
```

# slurm devops

To fix a slurmd node in "draining" state, use the method discussed [here](https://stackoverflow.com/questions/29535118/how-to-undrain-slurm-nodes-in-drain-state):

```
socntrol
scontrol: update NodeName=node10 State=DOWN Reason="undraining"
scontrol: update NodeName=node10 State=RESUME
```

# Kubernetes API Calls to Create Service and Endpoints

## Create Service
```
curl -k \
    -X POST \
    --cert $CERT_FILE \
    --key $KEY_FILE \
    --cacert $K8S_CACERT_FILE \
    -d @- \
    -H 'Accept: application/json' \
    -H 'Content-Type: application/json' \
    $K8S_HOST/api/v1/namespaces/$NAMESPACE/services <<'EOF'
{
   "apiVersion": "v1",
   "kind": "Service",
   "metadata": {
     "name": "$SERVICE_NAME"
   },
   "spec": {"ports": [{"port": $SERVICE_PORT,"protocol": "TCP","targetPort": $TARGET_SERVICE_PORT}]}
}
```

## Create Endpoints
```
curl -k \
    -X POST \
    --cert $CERT_FILE \
    --key $KEY_FILE \
    --cacert $CACERT_FILE \
    -d @- \
    -H 'Accept: application/json' \
    -H 'Content-Type: application/json' \
    $K8S_HOST/api/v1/namespaces/$NAMESPACE/endpoints <<'EOF'
{
  "kind": "Endpoints",
  "apiVersion": "v1",
  "metadata": {
    "name": "$ENDPOINT_NAME"
  },
  "subsets": [
     {
         "addresses": [
           {
                    "ip": "$ENDPOINT_IP"
           }
         ],
         "ports": [
           {
                    "port": $ENDPOINT_PORT,
                    "protocol": "TCP"
           }
         ]
     }
  ]
}
```