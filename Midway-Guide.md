### Overview
We use the RCC Midway2 server. RRC manages usage of the system through jobs. Jobs are simply an allotment of resources that can be used to execute processes. RRC uses a program named the Simple Linux Utility for Resource Management, or [Slurm](https://slurm.schedmd.com), to schedule jobs as well as interactive access to compute nodes.

There are a 2 ways to "do stuff" on Midway: login node vs compute node:
* login node is just the command line interface when you ssh into Midway. Login nodes should not be used for computionally intensive work
* All intensive computations should be performed on compute nodes. Use of compute nodes is done either through the `sinteractive` command or submitting a job through a batch script to the Slurm scheduler. 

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

`squeue --user=CNETID` to check how much time has elapsed 

`cat output_file.out` to check what is in the output file

`squeue --partition=covert-dingel` to check what is being run on Thom's partition

Writing batch scripts: [Midway resources](https://rcc.uchicago.edu/docs/using-midway/index.html#batch-jobs) gives an example of how to write batch scripts. [This](https://slurm.schedmd.com/sbatch.html) is also a dictionary of what the argument options mean.
