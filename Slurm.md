**Queue Commands:**

* give job to queue: `sbatch folder/job.sh`
* watch job queue: `squeue -l`
* continuously monitor the command `squeue -l` every `-n` second(s): `watch --differences -n 60 squeue -l`
* cancel job: `scancel <job_id>`
* cancel all queued jobs: `scancel -u <username>`
* allocate resources on the cluster for 10 CPU Cores, 70GB RAM and 1 GPU (gpu:<count>) : `salloc --partition gpu-vram-12gb --cpus-per-task=10 --mem=70G --gres=gpu:1 --time=1:00:00`

## Jupyter Live Session
* salloc
* `conda activate jupyterlab`
* `jupyter lab --port 9100 --ip 0.0.0.0 --no-browser` or `jupyter lab --port 9100 --ip 0.0.0.0`

**general commands:**
* moving into directory dir_name: `cd dir_name`
* listing files and folders: `ls`
* listing all files and folders (including hidden ones): `ls -a`
* List all files and directories with detailed information (permissions, size, timestamps): `ls -l`

# Partitions

| Partition name | Description                                                    | Student Access | Min. CPU Cores reserved per GPU |
| --- | --- | --- | --- |
| cpu            | For CPU tasks only                                             | YES            | -                               | -                      | -                         | -                |
| gpu-vram-12gb  | GPUs with ~ 12GB VRAM (Nvidia RTX 2080Ti)                      | YES            | 8                               | -                      | -                         | -                |
| gpu-vram-32gb  | GPUs with ~ 32GB VRAM (Nvidia RTX 5000 Ada)                    | YES            | 12                              | -                      | -                         | -                |
| gpu-vram-48gb  | GPUs with ~ 48GB VRAM (Nvidia RTX 6000 Ada / RTX A6000 / A40)  | YES            | 12                              | -                      | -                         | -                |
| gpu-vram-94gb  | GPUs with ~ 94GB VRAM (Nvidia H100 NVL)                        | NO             | 24                              | -                      | -                         | -                |