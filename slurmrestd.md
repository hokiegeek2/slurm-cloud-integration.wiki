# Installation

## Installing slurmrestd-enabled slurmctld

The Slurm build that enables slurmrestd is detailed starting [here](https://github.com/hokiegeek2/slurm-cloud-integration/wiki/slurm-installation#install-slurmrestd-dependencies)

## Create slurm User

Creating a slurm user involves associating the user with an account, which is accomplished via the following commands:

```
# Execute as the slurm user
sacctmgr create user name=<username> account=<account name> admin=<admin level>
```
An example is as follows:

```
sacctmgr create user name=kjyost account=root admin=Admin
```

## Generate JWT Key and Set Permissions

Since slurmrestd uses JSON Web Token (JWT) for authentication, a JWT key must be generated and (1) configured in slurmctld to enable generation of JWT tokens for slurm users and (2) configured in slurmctld and slurmdbd to validate user tokens submitted with each REST request. The slurmrestd key is generated and loaded on the slurmctld host:

```
dd if=/dev/random of=/etc/slurm/jwt_hs256.key bs=32 count=1
chown slurm:slurm /etc/slurm/jwt_hs256.key
chmod 600 /etc/slurm/jwt_hs256.key
```

## Configure slurmctld and slurmdbd to Start with JWT Authentication Enabled

The following configuration entries are required in the slurm.conf and slurmdbd.conf files to enable JWT authentication in slurmctld and slurmdbd, respectively:

```
AuthAltTypes=auth/jwt
AuthAltParameters=jwt_key=/etc/slurm/jwt_hs256.key
```

# Requirements

## User

The user attempting to access the slurmrestd API must have a valid JWT token and must be a slurm user.

## General Structure of REST Call

```
export SLURMRESTD_HOST=0.0.0.0
export SLURMRESTD_PORT=6820
 
export SLURM_JWT={JWT token provided to user}
 
username$ curl -H "X-SLURM-USER-NAME:username" -H "X-SLURM-USER-TOKEN:${SLURM_JWT}" http://${SLURMRESTD_HOST}:${SLURMRESTD_PORT}/<api call>
```

# Example Commands

## Determining slurmrestd Version

```
curl -H "X-SLURM-USER-NAME:slurm" -H "X-SLURM-USER-TOKEN:${SLURM_JWT}" http://${SLURMRESTD_HOST}:${SLURMRESTD_PORT}/openapi/v3
```

## Get Slurm Nodes

```
 }slurm@einhorn:/home/kjyost$ curl -H "X-SLURM-USER-NAME:slurm" -H "X-SLURM-USER-TOKEN:${SLURM_JWT}" http://einhorn:6820/slurm/v0.0.37/nodes
{
   "meta": {
     "plugin": {
       "type": "openapi\/v0.0.37",
       "name": "Slurm OpenAPI v0.0.37"
     },
     "Slurm": {
       "version": {
         "major": 21,
         "micro": 5,
         "minor": 8
       },
       "release": "21.08.5"
     }
   },
   "errors": [
   ],
   "nodes": [
     {
       "architecture": "x86_64",
       "burstbuffer_network_address": "",
       "boards": 1,
       "boot_time": 1642155129,
       "comment": "",
       "cores": 4,
       "cpu_binding": 0,
       "cpu_load": 345,
       "extra": "",
       "free_memory": 13243,
       "cpus": 8,
       "last_busy": 1642417782,
       "features": "",
       "active_features": "",
       "gres": "",
       "gres_drained": "N\/A",
       "gres_used": "",
       "mcs_label": "",
       "name": "ace",
       "next_state_after_reboot": "invalid",
       "address": "ace",
       "hostname": "ace",
       "state": "idle",
       "state_flags": [
         "NOT_RESPONDING"
       ],
       "next_state_after_reboot_flags": [
       ],
       "operating_system": "Linux 4.15.0-166-generic #174-Ubuntu SMP Wed Dec 8 19:07:44 UTC 2021",
       "owner": null,
       "partitions": [
         "debug"
       ],
       "port": 6818,
       "real_memory": 8192,
       "reason": "",
       "reason_changed_at": 0,
       "reason_set_by_user": "root",
       "slurmd_start_time": 1642417782,
       "sockets": 1,
       "threads": 2,
       "temporary_disk": 0,
       "weight": 1,
       "tres": "cpu=8,mem=8G,billing=8",
       "slurmd_version": "21.08.5",
       "alloc_memory": 0,
       "alloc_cpus": 0,
       "idle_cpus": 8,
       "tres_used": null,
       "tres_weighted": 0
     },
     {
       "architecture": "x86_64",
       "burstbuffer_network_address": "",
       "boards": 1,
       "boot_time": 1642155158,
       "comment": "",
       "cores": 2,
       "cpu_binding": 0,
       "cpu_load": 125,
       "extra": "",
       "free_memory": 3861,
       "cpus": 4,
       "last_busy": 1642419861,
       "features": "",
       "active_features": "",
       "gres": "",
       "gres_drained": "N\/A",
       "gres_used": "",
       "mcs_label": "",
       "name": "einhorn",
       "next_state_after_reboot": "invalid",
       "address": "einhorn",
       "hostname": "einhorn",
       "state": "idle",
       "state_flags": [
       ],
       "next_state_after_reboot_flags": [
       ],
       "operating_system": "Linux 4.15.0-166-generic #174-Ubuntu SMP Wed Dec 8 19:07:44 UTC 2021",
       "owner": null,
       "partitions": [
         "debug"
       ],
       "port": 6818,
       "real_memory": 8192,
       "reason": "",
       "reason_changed_at": 0,
       "reason_set_by_user": null,
       "slurmd_start_time": 1642168816,
       "sockets": 1,
       "threads": 2,
       "temporary_disk": 0,
       "weight": 1,
       "tres": "cpu=4,mem=8G,billing=4",
       "slurmd_version": "21.08.5",
       "alloc_memory": 0,
       "alloc_cpus": 0,
       "idle_cpus": 4,
       "tres_used": null,
       "tres_weighted": 0
     },
     {
       "architecture": "x86_64",
       "burstbuffer_network_address": "",
       "boards": 1,
       "boot_time": 1642155165,
       "comment": "",
       "cores": 2,
       "cpu_binding": 0,
       "cpu_load": 165,
       "extra": "",
       "free_memory": 2562,
       "cpus": 4,
       "last_busy": 1642417600,
       "features": "",
       "active_features": "",
       "gres": "",
       "gres_drained": "N\/A",
       "gres_used": "",
       "mcs_label": "",
       "name": "finkel",
       "next_state_after_reboot": "invalid",
       "address": "finkel",
       "hostname": "finkel",
       "state": "idle",
       "state_flags": [
       ],
       "next_state_after_reboot_flags": [
       ],
       "operating_system": "Linux 4.15.0-166-generic #174-Ubuntu SMP Wed Dec 8 19:07:44 UTC 2021",
       "owner": null,
       "partitions": [
         "debug"
       ],
       "port": 6818,
       "real_memory": 8192,
       "reason": "",
       "reason_changed_at": 0,
       "reason_set_by_user": null,
       "slurmd_start_time": 1642338798,
       "sockets": 1,
       "threads": 2,
       "temporary_disk": 0,
       "weight": 1,
       "tres": "cpu=4,mem=8G,billing=4",
       "slurmd_version": "21.08.5",
       "alloc_memory": 0,
       "alloc_cpus": 0,
       "idle_cpus": 4,
       "tres_used": null,
       "tres_weighted": 0
     }
   ]

```

# Python slurm-rest Client

SchedMD has an official slurmrestd client which became available on pypi in November, 2021

## slurm-rest Install

```
pip install slurm-rest
```

## Instantiating slurm-rest Client

The slurm_rest client is composed of the following object graph: Configuration, ApiClient, and SlurmApi. The sequence is as follows:
```
from slurm_rest import Configuration, ApiClient, SlurmAPi
 
# Generate JWT token for slurmrestd authentication
export $(scontrol token)
 
# Instantiate Configuration object with minimum configuration
configuration = Configuration(host='http://<slurmctld host>:6820')
configuration.api_key['token'] = $JWT_TOKEN
configuration.api_key['user'] = $JWT_TOKEN
configuration.discard_unknown_keys=True # needed to account for null node and job metadata
 
# Instantiate ApiClient and SlurmApi
api_client = ApiClient(configuration)
api_instance = SlurmApi(api_client)
 
# Test SlurmApi
api_instance.slurmctld_ping()
```

## Representative slurm-rest Requests

ping:
```
>>> api_instance.slurmctld_ping()
{'errors': [],
 'meta': {'Slurm': {'release': '21.08.5',
                    'version': {'major': 21, 'micro': 5, 'minor': 8}},
          'plugin': {'name': 'Slurm OpenAPI v0.0.37',
                     'type': 'openapi/v0.0.37'}},
 'pings': [{'hostname': 'localhost',
            'mode': 'primary',
            'ping': 'UP',
            'status': 0}]}
```

diagnostics:
```
>>> api_instance.slurmctld_diag()
{'errors': [],
 'meta': {'Slurm': {'release': '21.08.5',
                    'version': {'major': 21, 'micro': 5, 'minor': 8}},
          'plugin': {'name': 'Slurm OpenAPI v0.0.37',
                     'type': 'openapi/v0.0.37'}},
 'statistics': {'agent_count': 0,
                'agent_queue_size': 0,
                'agent_thread_count': 0,
                'bf_active': False,
                'bf_backfilled_het_jobs': 0,
                'bf_backfilled_jobs': 1,
                'bf_cycle_counter': 1,
                'bf_cycle_last': 7338,
                'bf_cycle_max': 7338,
                'bf_cycle_mean': 7338,
                'bf_depth_mean': 1,
                'bf_depth_mean_try': 1,
                'bf_last_backfilled_jobs': 1,
                'bf_queue_len': 1,
                'bf_queue_len_mean': 1,
                'bf_when_last_cycle': 1643809050,
                'dbd_agent_queue_size': 0,
                'gettimeofday_latency': 27,
                'job_states_ts': 1643820717,
                'jobs_canceled': 0,
                'jobs_completed': 1,
                'jobs_failed': 0,
                'jobs_pending': 0,
                'jobs_running': 0,
                'jobs_started': 1,
                'jobs_submitted': 1,
                'parts_packed': 1,
                'req_time': 1643820721,
                'req_time_start': 1643797885,
                'schedule_cycle_last': 23,
                'schedule_cycle_max': 808,
                'schedule_cycle_mean': 46,
                'schedule_cycle_mean_depth': 0,
                'schedule_cycle_per_minute': 1,
                'schedule_cycle_total': 383,
                'schedule_queue_length': 0,
                'server_thread_count': 3}}
```

job/submit: submits a job via a JSON payload:
```
curl -H "X-SLURM-USER-NAME:${SLURMRESTD_USER}" -H "X-SLURM-USER-TOKEN:${SLURM_JWT}" \
-H "Content-Type: application/json" --request POST --data @simple-slurm-json.slurm \
http://localhost:6820/slurm/v0.0.37/job/submit
```
The JSON payload is as follows:
```
{
    "job": {
    "name": "slurm-rest-test",
    "ntasks":3,
    "nodes": 3,
    "memory_per_cpu": 500,
    "current_working_directory": "/tmp",
    "standard_input": "/dev/null",
    "standard_output": "/tmp/slurm-rest-test.out",
    "standard_error": "/tmp/slurm-rest-test_error.out",
    "environment": {
        "PATH": "/bin:/usr/bin/:/usr/local/bin/",
        "LD_LIBRARY_PATH": "/lib/:/lib64/:/usr/local/lib"}
    },
    "script": "#!/bin/bash\necho 'I am from the REST API'"
}
````