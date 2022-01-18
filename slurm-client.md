# Building Slurm Client Docker

From the slurm-cloud-integration project root directory:

```
docker build -f src/docker/slurm-client-docker -t hokiegeek2/slurm-client-docker:slurm-21.08.5 .
```

# Running Slurm Client Docker

```
docker run -it --rm --entrypoint=bash -v ~/development/munge.key:/tmp/munge/munge.key -v ~/development/slurm.conf:/etc/slurm/slurm.conf --network=host -v ~/development/slurmdbd.conf:/etc/slurm/slurmdbd.conf -v ~/development/jwt_hs256.key:/etc/slurm/jwt_hs256.key  hokiegeek2/slurm-client-docker
```