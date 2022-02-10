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

The following configuration entries are required in the slurm.conf and slurmdbd.conf files to enable HS256 JWT authentication in slurmctld and slurmdbd, respectively:
```
AuthAltTypes=auth/jwt
AuthAltParameters=jwt_key=/etc/slurm/jwt_hs256.key
```

To enable RS256 JWT authentication, the following entries are required in the slurm.conf and slurmdbd.conf files, respectively:
```
AuthAltTypes=auth/jwt
AuthAltParameters=jwks=/etc/slurm/jwks.json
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
slurm@einhorn:/home/kjyost$ curl -H "X-SLURM-USER-NAME:slurm" -H "X-SLURM-USER-TOKEN:${SLURM_JWT}" http://einhorn:6820/slurm/v0.0.37/nodes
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

submit: submits a job via a JSON payload:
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

submitting a Job

Submitting a job via the slurm-rest client involves two objects: JobProperties and JobSubmission.
```
props = JobProperties({'nodes':3,'cpus_per_task':1}, current_working_directory="/tmp", standard_output="/tmp/slurm_rest.out", 
 standard_error="/tmp/slurm-rest-test_error.out",cpus_per_task=1,tasks_per_node=1, memory_per_node=500,name='slurm-rest-test')

sub = JobSubmission(script="#!/bin/bash\nwhoami\nid\nhostname", job=props)

result = client.slurmctld_submit_job(v0037_job_submission=sub)
result
{'errors': [],
 'job_id': 720,
 'job_submit_user_msg': '',
 'meta': {'Slurm': {'release': '21.08.5',
                    'version': {'major': 21, 'micro': 5, 'minor': 8}},
          'plugin': {'name': 'Slurm OpenAPI v0.0.37',
                     'type': 'openapi/v0.0.37'}},
 'step_id': 'BATCH'}
```

Cancelling a job

```
>>> client.slurmctld_get_jobs()
{'errors': [],
 'jobs': [{'account': '',
           'accrue_time': 1644527496,
           'admin_comment': '',
           'array_job_id': 0,
           'array_max_tasks': 0,
           'array_task_id': None,
           'array_task_string': '',
           'association_id': 0,
           'batch_features': '',
           'batch_flag': True,
           'batch_host': 'einhorn',
           'billable_tres': 6,
           'burst_buffer': '',
           'burst_buffer_state': '',
           'cluster': 'arkouda-slurm',
           'cluster_features': '',
           'command': '/tmp/simple.slurm',
           'comment': '',
           'contiguous': False,
           'core_spec': None,
           'cores_per_socket': None,
           'cpu_frequency_governor': None,
           'cpu_frequency_maximum': None,
           'cpu_frequency_minimum': None,
           'cpus': 6,
           'cpus_per_task': None,
           'cpus_per_tres': '',
           'current_working_directory': '/tmp',
           'deadline': 0,
           'delay_boot': 0,
           'dependency': '',
           'derived_exit_code': 0,
           'eligible_time': 1644527496,
           'end_time': 1644527556,
           'excluded_nodes': '',
           'exit_code': 0,
           'features': '',
           'federation_origin': '',
           'federation_siblings_active': '',
           'federation_siblings_viable': '',
           'flags': ['JOB_WAS_RUNNING', 'JOB_MEM_SET'],
           'gres_detail': [],
           'group_id': 1339,
           'het_job_id': 0,
           'het_job_id_set': '',
           'het_job_offset': 0,
           'job_id': 721,
           'job_resources': {'allocated_cpus': 3,
                             'allocated_hosts': 3,
                             'allocated_nodes': {'0': {'cores': {'0': 'assigned'},
                                                       'cpus': 2,
                                                       'memory': 500,
                                                       'sockets': {'0': 'assigned'}},
                                                 '1': {'cores': {'0': 'assigned'},
                                                       'cpus': 2,
                                                       'memory': 500,
                                                       'sockets': {'0': 'assigned'}},
                                                 '2': {'cores': {'0': 'assigned'},
                                                       'cpus': 2,
                                                       'memory': 500,
                                                       'sockets': {'0': 'assigned'}}},
                             'nodes': 'einhorn,finkel,shickadance'},
           'job_state': 'RUNNING',
           'last_sched_evaluation': 1644527496,
           'licenses': '',
           'max_cpus': 0,
           'max_nodes': 0,
           'mcs_label': '',
           'memory_per_cpu': None,
           'memory_per_node': 500,
           'memory_per_tres': '',
           'minimum_cpus_per_node': 1,
           'minimum_tmp_disk_per_node': 0,
           'name': 'test',
           'nice': None,
           'node_count': 3,
           'nodes': 'einhorn,finkel,shickadance',
           'partition': 'debug',
           'pre_sus_time': 0,
           'preempt_time': 0,
           'priority': 4294901714,
           'profile': None,
           'qos': 'normal',
           'reboot': False,
           'requeue': True,
           'required_nodes': '',
           'resize_time': 0,
           'restart_cnt': 0,
           'resv_name': '',
           'shared': None,
           'show_flags': ['SHOW_ALL', 'SHOW_DETAIL', 'SHOW_LOCAL'],
           'sockets_per_board': 0,
           'sockets_per_node': None,
           'standard_error': '',
           'standard_input': '/dev/null',
           'standard_output': '/tmp/slurm-test.txt',
           'start_time': 1644527496,
           'state_description': '',
           'state_reason': 'None',
           'submit_time': 1644527496,
           'suspend_time': 0,
           'system_comment': '',
           'tasks': 3,
           'tasks_per_board': 0,
           'tasks_per_core': 1,
           'tasks_per_node': 0.0,
           'tasks_per_socket': None,
           'thread_spec': None,
           'threads_per_core': None,
           'time_limit': 1,
           'time_minimum': 0,
           'tres_alloc_str': 'cpu=6,mem=1500M,node=3,billing=6',
           'tres_bind': '',
           'tres_freq': '',
           'tres_per_job': '',
           'tres_per_node': '',
           'tres_per_socket': '',
           'tres_per_task': '',
           'tres_req_str': 'cpu=3,mem=1500M,node=3,billing=3',
           'user_id': 1338,
           'user_name': '',
           'wckey': ''}],
 'meta': {'Slurm': {'release': '21.08.5',
                    'version': {'major': 21, 'micro': 5, 'minor': 8}},
          'plugin': {'name': 'Slurm OpenAPI v0.0.37',
                     'type': 'openapi/v0.0.37'}}}
client.slurmctld_cancel_job(721)
```