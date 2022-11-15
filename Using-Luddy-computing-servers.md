Available servers and their specs can be found [here](https://uisapp2.iu.edu/confluence-prd/pages/viewpage.action?pageId=114491559)
# Create accounts on server 
You can see what accounts you already have or request for a new account [here](https://access.iu.edu/Accounts)

# Working with remote servers
## 1. Access server using ssh 
`ssh username@burrow.luddy.indiana.edu`.  Just replace username with your IU username or a group account you may be using and specify the desired server you want to log into in place of burrow.luddy.indiana.edu.  You will be prompted for your IU passphrase or the passphrase of a group account and, in some cases, you may have to do DUO 2-factor authentication.

See more here about [remote login and file transfer](https://uisapp2.iu.edu/confluence-prd/display/SOICKB/SSH+Remote+Logins+and+File+Transfer+to+Linux+Servers)

## 2. Setting up environment 
I highly recommend using conda or miniconda to set up your environment. 
- [Install miniconda on Linux](https://www.tomordonez.com/install-miniconda-linux)
- This is a typical environment for our data analysis workflow: 
```conda create -n {env_name} -c bioconda -c conda-forge -c anaconda python=3.7 snakemake jupyterlab pandas jupyter jupyter_nbextensions_configurator nb_conda black isort flake8 pytest neovim snakefmt fastparquet pyarrow networkx scikit-learn```

## 3. Use screen to keep jobs running on remote
https://www.chpc.utah.edu/documentation/software/screen.php
- screen session will continue operation even if you loose connection to the remote system your running 'screen' on.
 2.1. type `screen` to start a session. `screen -ls` to see all sessions currently active

Flags commonly used with the screen command:
screen -ls (lists your screen session)
screen -S  sessionname (name your screen session)
screen -r  (resume)
exit (end screen session)
Common commands to use within a screen session (again ^ means the cntl key)
^a ?   (Help)
^a d  (Detach screen from this terminal)
^a 0   (Switch to window number 0 (or 1, 2, 3...9))
For a full list of screen flags and cntrl (^) commands:
man screen  (from the command line)

Once you begin your application within your 'screen' session you are able to detach from the session without closing your application. To do this you simply type: ctrl+a d. You can also type screen -d to accomplish the same

To come back to the screen session at a later time, log in to the node you set the screen session up on and type screen -r. If you have more than one screen running, you can use screen -r <sessionname>

## 4. Schedule jobs using SLURM
For most remote servers, using screens is sufficient. 
However, for Indiana University [research supercomputers](https://kb.iu.edu/d/alde), e.g., Quartz, Carbonate, BigRed, etc., any script taking longer than 20 minutes will get killed. 
To run those jobs, we need to route them through use the Slurm Workload Manager to coordinate resource management and job scheduling.
## SLURM resource manager
[IU page on Slurm](https://kb.iu.edu/d/awrz)
[SLURM manual](https://slurm.schedmd.com/squeue.html)

The basic commands are:
- `sbatch {script-name}`: send script to allocator to run
 - (alternatively, `srun`, see [difference between sbatch and srun](https://stackoverflow.com/a/43799481))
- `squeue -u {iu-user-name}`: check status of your jobs in the queue 
 - alternatively, use [HPC Everywhere](https://hpceverywhere.iu.edu/) for a GUI 
- `scancel {job-id}`: cancel job
- `sinfo {job-id}`: detailed status of job

See an example of a job script:
```
#!/bin/bash
#####  Constructed by HPC everywhere #####
#SBATCH --mail-user={your-iuid}@iu.edu
#SBATCH --nodes=1
#SBATCH --ntasks-per-node=1
#SBATCH --cpus-per-task=5
#SBATCH --time=3-23:59:00
#SBATCH --mail-type=FAIL,BEGIN,END
#SBATCH --job-name={jobname}

######  Module commands #####
#Load any modules that your program needs, e.g: module load modulename
source {path to conda, e.g: /N/u/johndoe/Carbonate/miniconda3/etc/profile.d/conda.sh}
conda activate {env-name}

######  Job commands go below this line #####
cd {directory of script}
echo '###### Some message ######'
# Run your program as how you'd do on local
snakemake --nolock --snakefile {snakefilename} --cores 5
#or
python3 ./my_program.py my_program_arguments
```

If your program can take advantage of multiple processors, add a line specifying number of CPUs needed per task into the batch script 
`#SBATCH --cpu-per-task=12` 
`OMP_NUM_THREADS` set this var to prevent the number of requested CPUs exceeds the number available per node 

Notes/References:
- [Cheatsheet for SLURM](https://slurm.schedmd.com/pdfs/summary.pdf)
- [Tutorial to use HPC Everywhere](https://alexandersol.org/supercomputing-for-the-rest-of-us/)
- [Tutorial to use IU Big computers](https://godzillabutnicer.com/how-to-use-python-on-hpc-for-indiana-university-students/)
- [All about IU high performance computing for research](https://kb.iu.edu/d/apes)