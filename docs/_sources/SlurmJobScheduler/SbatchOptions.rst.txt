SBATCH Options
================

**--partition: partition where the job should be run**
|example:  --partition=a100

**--nodes: number of nodes that should run the job**

**--ntasks:**  number of MPI


**--ntasks-per-node:**

**--cpus-per-task:** threads










|**#SBATCH --error=slurm_%j.err**
|Specifies the filename format for error files ie: #SBATCH --error=slurm_%j.err  This will output errors to a file name slurm_*JOBID*.err in the working directory

|**#SBATCH --output=slurm_%j.out**
|Specifies the filename format for error files ie: #SBATCH --output=slurm_%j.out  This will output errors to a file name slurm_*JOBID*.out in the working directory


#SBATCH --time=0-200:00:00

#SBATCH --ntasks-per-node=XXXextra2XXX

#SBATCH --cpus-per-task=XXXthreadsXXX

#SBATCH --gres=gpu:4    This tells the job how many GPUs the job should be used *PER NODE*

Relion settings: 

**Number of MPI procs:** This value corresponds to --ntasks in the Relion UI

**Number of threads:**  The value corresponds to cpus-per-task in the Relion UI

**Queue name:**  This value corresponds to --partition 

**Number of nodes (hosts):** This value corresponds to --nodes

**Number of MPI procs per node**  This value relates to Number of MPI procs per node in the Relion UI -ntasks-per-node

**Minimum dedicated cores per node:**



