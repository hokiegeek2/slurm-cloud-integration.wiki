# Requirements

## Slurm User

The strigger command can only be executed by the slurm user. Otherwise, a permissions error is thrown:

```
root@einhorn:/home/kjyost# sbatch simple.batch 
Submitted batch job 37
root@einhorn:/home/kjyost# squeue
             JOBID PARTITION     NAME     USER ST       TIME  NODES NODELIST(REASON)
                37     debug     test     root  R       0:03      1 einhorn
root@einhorn:/home/kjyost# strigger --set --jobid=37 --fini --program='/tmp/trigger.sh' -v
slurm_set_trigger: Access/permission denied
root@einhorn:/home/kjyost# 
```
## Executable File

The program file must be executable and be executable by the slurm user. Otherwise, an Access/permission denied error is thrown

## Scripts

A script defined as the program in an strigger must have the shebang at the top (example below):

```
#! /bin/sh
echo 'job complete' >> /tmp/slurm-echo.txt
```

## Setting strigger for a job

```
slurm@einhorn:/tmp$ sbatch simple.slurm
Submitted batch job 40
slurm@einhorn:/tmp$ squeue
             JOBID PARTITION     NAME     USER ST       TIME  NODES NODELIST(REASON)
                40     debug     test    slurm  R       0:03      1 einhorn
slurm@einhorn:/tmp$ strigger --set --jobid=40 --fini --program='/tmp/trigger.sh' -v
strigger: trigger set
```

## Getting striggers for a job

```
slurm@einhorn:/tmp$ strigger --get --jobid=40
TRIG_ID RES_TYPE   RES_ID TYPE                                OFFSET USER     FLAGS PROGRAM
      2 job            40 fini                                     0 slurm          /tmp/trigger.sh
slurm@einhorn:/tmp$ 
```