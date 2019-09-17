## Overview
We use the RCC Midway2 server. RRC manages usage of the system through jobs. Jobs are simply an allotment of resources that can be used to execute processes. RRC uses a program named the Simple Linux Utility for Resource Management, or [Slurm](https://slurm.schedmd.com), to schedule jobs as well as interactive access to compute nodes.

There are a 2 ways to "do stuff" on Midway: login node vs compute node
* login node is just the command line interface when you ssh into Midway. Login nodes should not be used for computionally intensive work
* All intensive computations should be performed on compute nodes. In order to use compute nodes, you must request resources from Slurm to generate a job through the login node. The job is then performed either through the `sinteractive` command or submitting a batch job to the Slurm scheduler. 

To help you get started:
* Steps to getting an account and running jobs can be found [here](https://rcc.uchicago.edu/accounts-allocations/request-account). 
* Their [guides](https://rcc.uchicago.edu/docs/using-midway/index.html) are extremely useful for any type of job you want to run. 
* They also offer computing consulting services, which are quite helpful for most languages in addition to question about running jobs on the server. The email for their consulting service is 'rt@rcc.uchicago.edu', and they also have in person consultation services in the Regenstein library. 


## login node
Midway2 uses a unix shell, so navigating the command line requires unix commands. [Here](https://swcarpentry.github.io/shell-novice/reference/) is a tutorial on basic Unix commands. 

I usually use the login node for installing software and R packages, debugging code, interacting with git, editing and managing nano files, submitting jobs. Basically any work that is not long-running or computationally intensive.


## sinteractive
Interactive jobs allow a user to interact with jobs in real time. With interactive jobs, users request time and resources to work on a compute node directly. Users can then run graphical user interface (GUI) applications, execute scripts, or run other commands directly on a compute node. I do not really use this, but this can give you more flexibility in debugging your batch jobs. More information on how to request sinteractive sessions can be found [here](https://rcc.uchicago.edu/docs/using-midway/index.html)

## batch jobs
The primary method of running applications on Midway2 is through a batch job. A batch job is a job that runs on a compute node with little or no interaction with the users. You should use batch jobs for:
* Any computationally expensive application that could take hours or days to run
* Any application that requires little or no user input
* Applications that you do not need to monitor extensively

Unlike running an application on your personal machine, you do not call the application you wish to run directly. Instead you create a job script that includes a call to your application. Job scripts are a text file with a set of resource requests and commands. When a job script is submitted all the commands in the job script are executed on a compute node.

#### Writing a job script
I typically create a job through the login node using the `nano` command. This creates a text file where I write my batch script, then save it with the name job-name.sbatch. Job scripts have 3 primary parts: directives, loading software, and user scripting. 
1. Directives: gives all Slurm parameters for setting up your job
2. Loading software: loading specific pieces of software you need for your job into your environment. To check what software is available on Midway2, refer to this [list](https://rcc.uchicago.edu/docs/software/modules/index.html#modules)
3. User scripting: commands you wish to be executed in your job.

Below is a sample script where the #SBATCH section is the **directives**, the module load section is the **loading software**, and the Rscript is the **user scripting**. This is the set of default directives I usually use, but the [slurm website](https://slurm.schedmd.com/sbatch.html) has an exhaustive list of the possible commands. 

```
#!/bin/bash
#SBATCH --job-name=lease_mapping
#SBATCH --output=lease_mapping.out
#SBATCH --error=lease_mapping.err
#SBATCH --time=24:00:00
#SBATCH --partition=covert-dingel
#SBATCH --exclusive
#SBATCH --mail-type=END,FAIL

module load R
module load udunits/2.2
module load gdal
module load geos
module load proj/4.9


Rscript ~/texas/code/server/lease_mapping.R
```

Deciphering the directives jibberish:
* job-name: Name of your job so you can identify it in a queue
* output: name of the file that will store the batch script's output. For example, if you are running an R script, this will hold all warnings, messages, and print statements. 
* error: name of the file that will store the batch script's error messages. 
* time: limit on the total run time of the job allocation
* partition: name of the partition for the resources allocation, which specifies which nodes your job is running on. Thom's partition is named covert-dingel, but you may also use `broadwl`(if covert-dingel has no resources at the moment) and `bigmem2` (if your job requires more than 60 GB of memory). 
* exclusive: requires that the job allocation can not share nodes with other running jobs
* mail-type: notifies you by email when certain event types occur. In this case, it notifies you when your batch script stops running. 

**NOTE:** if you are running things on `broadwl` or `bigmem2` you should not use the --exclusive flag, as you are sharing these partitions with the rest of the university and thus often have to queue for resources. To make sure you are allocated space ASAP, you should estimate the memory and cores you need for your job using flags like `--nodes`, `--ntasks-per-node`, and `--mem-per-cpu`. 

#### Running jobs on Midway2
Once you’ve created your job script it can be submitted to the Slurm queue with the sbatch command followed by your job script name:
`sbatch <your-jobscript-name>`

After submitting, use the following commands to manage your job:
`squeue --user=CNETID` to check how much time has elapsed 

`nano output_file.out` to check what is in the output file. Alternatively, `nano output_file.err` to check what is in the error file. 

`squeue --partition=covert-dingel` to check what is being run on Thom's partition (or broadwl/bigmem2 depending on which partition you chose)

`scancel 8885128` to cancel a job. 8885128 is a sample job ID, but to check the ID of the job you wish to cancel, see the JOBID column from `squeue --user=CNETID`



Other useful pages:
* Glossary of [terms](https://rcc.uchicago.edu/docs/glossary/index.html)
* University of Utah's [help pages](https://curc.readthedocs.io/en/latest/running-jobs/batch-jobs.html) which go into even more depth than the Midway help pages
* [Explanation](http://hpc-support.lboro.ac.uk/slurm-nodes-cpus-tasks.html) of nodes vs tasks vs cpus 