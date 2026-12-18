SBATCH Options
================

--partition: partition where the job should be run 

--nodes: number of nodes that should run the job
--ntasks: 
--cpus-per-task:

#SBATCH --partition=a100

#SBATCH --nodes=1   # number of nodes

#SBATCH --ntasks=1

#SBATCH --cpus-per-task=96

#SBATCH --partition=XXXqueueXXX

#SBATCH --nodes=1   # number of nodes

#SBATCH --ntasks=XXXmpinodesXXX

#SBATCH --cpus-per-task=XXXthreadsXXX

**#SBATCH --error=slurm_%j.err**
| Specifies the filename format for error files ie: #SBATCH --error=slurm_%j.err  This will output errors to a file name slurm_*JOBID*.err in the working directory

**#SBATCH --output=slurm_%j.out**
|Specifies the filename format for error files ie: #SBATCH --output=slurm_%j.out  This will output errors to a file name slurm_*JOBID*.out in the working directory

#SBATCH --output=XXXoutfileXXX

#SBATCH --time=0-200:00:00


#SBATCH --nodes=XXXextra1XXX   # number of nodes

#SBATCH --ntasks-per-node=XXXextra2XXX

#SBATCH --cpus-per-task=XXXthreadsXXX

#SBATCH --gres=gpu:4