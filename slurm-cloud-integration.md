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

# slurm devops

To fix a slurmd node in "draining" state, use the method discussed [here](https://stackoverflow.com/questions/29535118/how-to-undrain-slurm-nodes-in-drain-state):

```
socntrol
scontrol: update NodeName=node10 State=DOWN Reason="undraining"
scontrol: update NodeName=node10 State=RESUME
```
