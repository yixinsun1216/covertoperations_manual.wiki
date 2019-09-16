### Overview
We use the RCC Midway2 server. RRC manages usage of the system through jobs. Jobs are simply an allotment of resources that can be used to execute processes. RRC uses a program named the Simple Linux Utility for Resource Management, or [Slurm](https://slurm.schedmd.com), to schedule jobs as well as interactive access to compute nodes.

There are a 2 ways to "do stuff" on Midway: login node vs compute node
* login node is just the command line interface when you ssh into Midway. Login nodes should not be used for computionally intensive work
* All intensive computations should be performed on compute nodes. In order to use compute nodes, you must request resources from Slurm to generate a job through the login node. The job is then performed either through the `sinteractive` command or submitting a batch job to the Slurm scheduler. 

To help you get started:
* Steps to getting an account and running jobs can be found [here](https://rcc.uchicago.edu/accounts-allocations/request-account). 
* Their guides are extremely useful for any type of job you want to run. 
* They also offer computing consulting services, which are quite helpful for most languages in addition to question about running jobs on the server. The email for their consulting service is 'rt@rcc.uchicago.edu', and they also have in person consultation services in the Regenstein library. 


### login node
Midway2 uses a unix shell, so navigating the command line requires unix commands. [Here](https://swcarpentry.github.io/shell-novice/reference/) is a tutorial on basic Unix commands. 

I usually use the login node for installing software and R packages, debugging code, interacting with git, editing and managing nano files, submitting jobs. Basically any work that is not long-running or computationally intensive.


### sinteractive
Interactive jobs allow a user to interact with jobs in real time. With interactive jobs, users request time and resources to work on a compute node directly. Users can then run graphical user interface (GUI) applications, execute scripts, or run other commands directly on a compute node. I do not really use this, but this can give you more flexibility in debugging your batch jobs. More information on how to request sinteractive sessions can be found [here](https://rcc.uchicago.edu/docs/using-midway/index.html)

### batch jobs
The primary method of running applications on Midway2 is through a batch job. A batch job is a job that runs on a compute node with little or no interaction with the users. You should use batch jobs for:
* Any computationally expensive application that could take hours or days to run
* Any application that requires little or no user input
* Applications that you do not need to monitor extensively

Unlike running an application on your personal machine, you do not call the application you wish to run directly. Instead you create a job script that includes a call to your application. Job scripts are a text file with a set of resource requests and commands. When a job script is submitted all the commands in the job script are executed on a compute node.

#### Making a job script
Job scripts have 3 primary parts: directives, loading software, and user scripting. 
1. Directives: gives all Slurm parameters for setting up your job
2. Loading software: loading specific pieces of software you need for your job into your environment. 
3. User scripting: commands you wish to be executed in your job.
```
#!/bin/bash
#SBATCH --job-name=lease_mapping
#SBATCH --output=lease_mapping.out
#SBATCH --error=lease_mapping.err
#SBATCH --time=24:00:00
#SBATCH --partition=bigmem2
#SBATCH --exclusive
#SBATCH --mail-type=END,FAIL

module load R
module load udunits/2.2
module load gdal
module load geos
module load proj/4.9


Rscript ~/texas/code/server/lease_mapping.R

```
Once you’ve created your job script it can be submitted to the Slurm queue with the sbatch command followed by your job script name:

sbatch <your-jobscript-name>
`squeue --user=CNETID` to check how much time has elapsed 

`cat output_file.out` to check what is in the output file

`squeue --partition=covert-dingel` to check what is being run on Thom's partition

Writing batch scripts: [Midway resources](https://rcc.uchicago.edu/docs/using-midway/index.html#batch-jobs) gives an example of how to write batch scripts. [This](https://slurm.schedmd.com/sbatch.html) is also a dictionary of what the argument options mean.
