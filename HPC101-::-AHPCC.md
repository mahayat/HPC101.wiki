### FUC
* `srun -p gpu06 -t 6:00:00 -N 1 --cpus-per-task 32 --pty bash`
* `module load singularity`
* `singularity shell --nv /share/apps/singularity/images/nvidia-pytorch-19.09-py3-ahpcc.simg`

### AHPCC
* [HPC Wiki](http://hpcwiki.uark.edu/)
* [How to use the Pinnacle Cluster](http://hpcwiki.uark.edu/doku.php/pinnacle_usage)
* [AHPCC Slurm Job Watcher](http://hpcwiki.uark.edu/doku.php/ahpcc_slurmjob_watcher)

### Basics
* Load Module: `module load <name>`
* Unload Module: `module unload <name>`
* Unload All Modules: `module purge`
* List Loaded Modules: `module list`
* List Available Modules: `module avail`

### Slurm
* List Compute Nodes: `sinfo`
* Job Queue: `squeue`
* User Job Queue: `squeue -u <user_name>`
* Job Stat: `sstat -j <job_id>`
* Cancel Job: `scancel <job_id>`
* Read Manual: `man srun`
* Interactive Job: `srun -p gpu06 -t 6:00:00 -N 1 --cpus-per-task 32 --pty bash`
* Batch Job: `sbatch`
* Node Details: `scontrol show node <node_name>`

### Singularity
* Load SIMG: `singularity shell --nv <name.simg>`
* SIMG Locations: `/share/apps/singularity/images/`
