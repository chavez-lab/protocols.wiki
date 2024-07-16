## What is `pines`?
`pines` is the name of the *high-performance compute cluster* (HPC) at SBP. Simply, a HPC is a network which provisions hardware resources (CPUs, GPUs, and RAM) to users on demand.

### Architecture 
`pines` (and most HPCs) are configured as a *head node*, which handles user input/output, and *compute nodes*, which do computation. `pines` is configured as 12 CPU nodes of 32 cores each, and 6 GPU nodes with 2 GPUs and 32 CPUS each.[^1] All nodes are configured to run the Ubuntu Linux operating system and the SLURM job scheduler.

## How to connect
You must be connected to the SBP VPN to use pines.
- Request an account on `pines` in the chavez lab group.
- Install your favorite VPN app. If you are using an SBP machine, chances are you already have GlobalConnect installed.
- Log into myusername@vpn.discovery.org using your VPN.
- In Terminal (Mac OS) or an equivalent command line prompt, enter `ssh pines`
- Log into `pines`.

If successful, your command line prompt will change to look something like:
```ochapman@pines:~$```

## User interface
Navigate and interact with `pines` as you would any Linux-based operating system through the command prompt. See [[Basic Linux]] to get started.

## Requesting resources
`pines` uses the [SLURM](https://slurm.schedmd.com/quickstart.html) job scheduling software.  
*Requesting an interactive session.*  An interactive session lets you see input and output of your commands in real time. An example command to start an interactive session using resources on a compute node:[^2]  
```
srun --partition=normal --pty --nodes=1 --ntasks-per-node=1 --time=04:00:00 --mem=16G --wait=0 --export=ALL /bin/bash
```
*Running a script.* You can also submit a *batch job* to run in the background. A batch job does not require an active connection to `pines` and terminates when the job completes, raises an error, is cancelled or reaches its time limit. To run a batch job, specify SLURM flags using the `#SBATCH` prefix at the start of a line in a bash script:
```
sbatch helloworld.sbatch
```
(Contents of `helloworld.sbatch`):
```
#!/bin/bash
#SBATCH --partition=normal
#SBATCH --nodes=1
#SBATCH --ntasks-per-node=1
#SBATCH --time=0-04:00:00
#SBATCH --mem=16G
#SBATCH --wait=0
#SBATCH --export=ALL

echo "Hello world!"
```
## Chavez lab filesystem
Logging into `pines` will place you in your `$HOME` directory, `/home/myusername`. As a member of the `chavez_lab` group, and you also have personal storage space at `/mnt/beegfs/shares/chavez_lab/myusername`.  By default, only you have permissions to read, write or execute files in these directories.

There is a large corpus of data, analyses, and results at `/mnt/beegfs/shares/chavez_lab/expanse`. By convention, these are accessible (read, write and execute) by all members of the Chavez lab group. 

Change the access permissions of a file (or a directory and its contents) to allow members of your group to read, write and execute using:
```
chmod -R ug+rwx [file]
```
Figure 1: Chavez lab file system structure on pines:
```
/
├── home
|   └── myusername
└── mnt
    └── beegfs
        └── shares
            └── chavez_lab
                ├── myusername
                └── expanse
                    ├── anno # various annotation files associated with reference genomes including hg38, hg19, T2T, etc.
                    ├── bin # software
                    ├── collaborator_materials # data, scripts and other materials from collaborators or public repositories.
                    ├── data # data generated in Chavez lab.
                    ├── delivered # data included in a publication and published to a public data repository such as GEO.
                    ├── projects # project folders
                    └── scripts # one-file scripts, often calling the software in ../bin.

```

## Etiquette
`pines` is a shared resource. Here are best practices to keep you and your colleagues happy.
* *Document.* Include a `readme.txt` file in your directories so posterity (including future you) knows what was done here.
* *Don't run compute tasks on the head node.* The head node is for user input/output and file transfer. If you occupy the head node's resources, others may not be able to access `pines`.
* *Set permissions.* If you create a directory or file in a shared location, change permissions so others can access it if they need to. 

## Logging out
You can end your session in pines, or your interactive session on a compute node, using `Ctrl+D`.

## Cheat sheet
log in: `ssh pines`  
log out: `Ctrl+D`  
view a summary of current cluster status: `sinfo`  
submit a batch job: `sbatch myscript.sbatch`  
view completion status of jobs run on the calendar day: `sacct`  
cancel a job: `scancel [job ID]`  

## Resources
[pines wiki](http://rho3/wiki/doku.php?id=pineswiki:slurm_examples)  
[sbatch documentation](https://slurm.schedmd.com/sbatch.html)  
## Footnotes

[^1]: On pines, check the status of the compute nodes using the `sinfo` command:
```
(base) ochapman@pines:~$ sinfo
PARTITION  AVAIL  TIMELIMIT  NODES  STATE NODELIST
normal*       up   infinite      1  down* n005
normal*       up   infinite      9    mix n[001-002,006-012]
normal*       up   infinite      2   idle n[003-004]
low           up   infinite      1  down* n005
low           up   infinite      9    mix n[001-002,006-012]
low           up   infinite      2   idle n[003-004]
high          up   infinite      1  down* n005
high          up   infinite      9    mix n[001-002,006-012]
high          up   infinite      2   idle n[003-004]
gpu-normal    up   infinite      2    mix gpu[002-003]
gpu-normal    up   infinite      4   idle gpu[001,004-006]
```

[^2]: I use an *alias* to start an interactive compute session with reasonable default settings:
```
alias ish='srun --partition=normal --pty --nodes=1 --ntasks-per-node=1 -t 04:00:00 --mem=16G --wait=0 --export=ALL /bin/bash'
```
Add this line to your `~/.bash_aliases` to use the `ish` shortcut command.

