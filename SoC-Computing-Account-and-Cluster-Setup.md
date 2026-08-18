## SoC Compute Cluster

SoC Compute Cluster is a high-performance Linux server farm designed to support high-performance and/or distributed computing applications. We would be using the compute cluster for our assignments and evaluations. You can also use the cluster computational resources for your project.

SoC Compute Cluster is a high-performance server farm to support high-performance and/or distributed computing applications. The cluster can be used for:

* MPI programs
* C, C++, Java programs
* Engineering programs that incorporate algorithms of a parallel nature
* Long-running experiments
* Large computations which require more CPUs than your PC
* A compute cluster can provide greater computational power than a single computer can provide. Only programs that cannot reasonably be handled using a PC or single server-based solution and can be adapted to a parallel and distributed environment are suitable. If your program can be solved on a faster standalone PC or server, it is the recommended solution.

## Set Your Access to the SoC Compute Cluster

Three steps to get access to SoC Compute Cluster:
* **Signup for an SoC account:** <https://mysoc.nus.edu.sg/~newacct>
* **Activate SoC Compute Cluster:** <https://mysoc.nus.edu.sg/~myacct/services.cgi>

![](https://imgur.com/xNn7QAu.png)

## Setup NUS VPN
* NUS VPN is needed if you are accessing the SOC compute cluster from outside of SOC
* **Installation for nVPN**: <https://nusit.nus.edu.sg/eguides/> 
* After installation, follow the instructions here to login <https://nusit-dwp.onbmc.com/dwp/app/#/knowledge/KBA00027504/rkm>

## **Access the [SOC Compute Cluster](https://dochub.comp.nus.edu.sg/cf/guides/compute-cluster/access) Using Slurm:** 
* Slurm is a resource management and job scheduling tool used by SOC for the sharing of GPUs
* Here are the [GPUs that are available](https://dochub.comp.nus.edu.sg/cf/guides/compute-cluster/gpu) and here is the [Quick Start Guide](https://dochub.comp.nus.edu.sg/cf/guides/compute-cluster/slurm-quick)
### Step by step guide:
1. Log in to the Slurm Login Nodes (using SOC Jump Host) by running the command `ssh -J <your_soc_account_id>@stujump.comp.nus.edu.sg <your_soc_account_id>@xlogin.comp.nus.edu.sg` and enter your password on your terminal (e.g. Windows Powershell). For more information on SOC Jump Host, refer to: <https://dochub.comp.nus.edu.sg/cf/guides/sjump/start>
    * This is essentially your workspace with 500GB storage. 
    * You can git clone repositories and setup your conda environments here. You might have to install conda yourself; before that, try running `source ~/.bashrc` first to see if conda is already installed. If it is, your terminal will look like this: <br /> 
![image](https://github.com/user-attachments/assets/c7290c5d-69aa-41ef-854c-31b61956db7f)
    * You can use the nano text editor to edit your files
2. For this example, we have the following file structure:
    ```
    project
    │   README.md
    │   main.py    
    │   run_slurm_job.sh
    └───networks
    │   │   GPT5.py
    │   │   BestNeuralNetWork.py
    │   │
    │   └───utils
    │       │   dataloader.py
    │       │   replay_buffer.py
    │       │   ...
    │   
    └───slurm
        │   my_run_01.out
        │   my_run_02.out
    ```
   * The file we want to typically run in the terminal is `main.py`
   * `run_slurm_job.sh` is the file we will actually run and it contains instructions to tell slurm the configurations of our run e.g. gpu type.
   *  You should create a `slurm` directory for slur to place the `.out` file of the job that is running; it shows the outputs of your job
3. Your `run_slurm_job.sh` should look something like this:

    ```
    #!/bin/bash
    #SBATCH --job-name=my_run_03            # This is the job name that will appear when you search for your jobs on slurm
    #SBATCH --output=slurm/my_run_03.out    # This is the directory of the output file where slurm will show you the output of your run. 
                                            # You have to create the slurm directory yourself.
    #SBATCH --time=30:00:00                 # Time limit hrs:min:sec (set your appropriate time for your job, you can cancel earlier)
    #SBATCH --cpus-per-task=4               # Number of CPU cores per task (adjust as needed)
    #SBATCH --gres=gpu:a100-40:1            # Request for 1 a100 40GB GPU (see link on available GPUs)
    #SBATCH --mem=10GB                      # CPU Mem needed 

    # Activate your conda environment
    source ~/.bashrc
    conda activate MyCondaEnv

    # Run the Python Script
    python main.py
    ```
    * Not all settings are required. 
    * When in doubt, you can ask ChatGPT (or the Tutors). Slurm is a widely used tool
4. Submit a job:
    1. Navigate to your project folder first e.g. `cd project`
    2. Run the command `sbatch run_slurm_job.sh` 
5. Slurm Commands:
    * `squeue -u <your_soc_account_id>` : shows the jobs that you have queued up / running. Use this to check whether your run was successfully submitted.
    * `scancel <your_job_id>` : cancel your jobs that are submitted. You can view your job id with `squeue`.
    * ask chatGPT if you are wondering what else you can do e.g. you can sort the runs by runtime, check gpu availability
6. Refer to the documentation for further information, usage policy, terms of use etc. 

## NUS HPC Compute
* If you need more compute, you are also eligible to use NUS HPC servers: <https://nusit.nus.edu.sg/hpc/introductory-guide-for-new-hpc-users/>
* Follow the guides in the link above for account registration, as well as tutorials on how to use the system,
* You will get 1000 free hours for vanda (A40 gpus)
* You do not need jump host or vpn to connect. You can connect with the command: `ssh <your_NUS-ID>@vanda.nus.edu.sg`
* Here is an example script to run
```
#!/bin/bash
#PBS -j oe
#PBS -N my_job_name                                                                  #Select your job name
#PBS -q auto
##PBS -l select=1:ngpus=1                                                            #Select the number of GPUs you need
#PBS -l select=2:ncpus=4:mpiprocs=1:ompthreads=36:mem=30gb:ngpus=1                   #Select the number CPUs and CPU memory 
#PBS -l walltime=60:00:00                                                            #Select the run time needed
cd $PBS_O_WORKDIR                                                                    #These are boilerplate commands needed
image="/app1/common/singularity-img/hopper/cuda/cuda_12.1.0-cudnn8-devel-u20.04.sif"
module load singularity
singularity exec -e $image bash << EOF > stdout.$PBS_JOBNAME 2> stderr.$PBS_JOBNAME

python -c "print('LOADED SINGULARITY SUCCESSFULLY')"

source ~/.bashrc

python -c "print('SOURCED SUCCESS')"
conda activate my_conda_environment                                                  #Activate your conda environment
python -c "print('ACTIVATED ENV SUCCESS')"

scripts/my_training_script.sh                                                        #Run your training script

EOF
```
    

