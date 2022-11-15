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

## 3. Running small jobs: Use screen to keep jobs running on remote
*screen session* will continue operation even if you loose connection to the remote system you're running the screen on.

Basic workflow:
1. `screen`: starts a session
 - alternatively: `screen -S {session-name}`: name your screen session to come back to it later
2. Run script in the screen as you'd do normally
3. Once you begin your application within your 'screen' session you are able to detach from the session without closing your application (e.g, you have to log out of the server). To do this type use: `^a d (Ctl+a+d)` or `screen -d`
4. To come back to the screen session at a later time, log in to the node you had the screen running and attach to the screen by `screen -r` (resume session) or `screen -r {session-name or id}` if you have multiple screens running
Other commands:
- `screen -ls`: see all sessions currently active

Common commands to use within a screen session (again ^ means the cntl key)
* ^a ?   (Help)
* ^a d  (Detach screen from this terminal)
* ^a 0   (Switch to window number 0 (or 1, 2, 3...9))
* exit (end screen session)
For a full list of screen flags and cntrl (^) commands:
man screen  (from the command line)

[Cheatsheet for screens](https://www.chpc.utah.edu/documentation/software/screen.php)

## 4. Running small jobs: Tunnel Jupyter notebook to local (to be updated)

## 5. Running big jobs: Schedule jobs using SLURM
For most remote servers, using screens is sufficient. 
However, for Indiana University [research supercomputers](https://kb.iu.edu/d/alde), e.g., Quartz, Carbonate, BigRed, etc., any script taking longer than 20 minutes will get killed. 
To run those jobs, we need to route them through use the Slurm Workload Manager to coordinate resource management and job scheduling.
### SLURM resource manager
[IU page on Slurm](https://kb.iu.edu/d/awrz)
[SLURM manual](https://slurm.schedmd.com/squeue.html)

The basic commands are:
- `sbatch {bash-script-name}`: send job script to allocator to run. This bash script specify the script(s) & execution order, along with other things like the resources and how you want to receive update messages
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

[IU Script generator](https://hpceverywhere.iu.edu/jobscript) helps you figure out how much resource is available (differs among servers) & creates a template for you.

Notes/References:
- [Cheatsheet for SLURM](https://slurm.schedmd.com/pdfs/summary.pdf)
- [Tutorial to use IU Big computers](https://godzillabutnicer.com/how-to-use-python-on-hpc-for-indiana-university-students/)
- [All about IU high performance computing for research](https://kb.iu.edu/d/apes)

## 6. Transfer data from local to server
(Courtesy of [Chris Torres-Lugo] (https://github.com/ChrisTorresLugo))

After you are finished working, you'll probably want to copy some document from the server to your local machine. On your local machine, navigate to the folder you want to save the file in and use `scp` (safe copy) command:

`scp user@server.something.edu:/path/to/file.py path/in/local/computer/where/file_will_be_saved`

e.g.:
Assuming you're in the destination folder on local:
```
# Copy file
scp baotruon@kj.luddy.indiana.edu:/scratch/baotruon/file_to_copy.py .
# or use the recursive flag to copy folder
scp -r baotruon@kj.luddy.indiana.edu:/scratch/baotruon/folder_to_copy .
```
