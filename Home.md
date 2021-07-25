slurm devops

To fix a slurmd node in "draining" state, use the method discussed [here](https://stackoverflow.com/questions/29535118/how-to-undrain-slurm-nodes-in-drain-state):

```
socntrol
scontrol: update NodeName=node10 State=DOWN Reason="undraining"
scontrol: update NodeName=node10 State=RESUME
```
