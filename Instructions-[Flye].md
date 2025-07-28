These are the instructions for using the Flye workflow. This workflow should be used if you have **Oxford Nanopore Reads**, otherwise use the Hifiasm workflow.

# Table of Contents
* [Getting Started](https://github.com/HelloWorld7-beep/Wiki_Test_Genome_Assembly/wiki/Instructions-%5BFlye%5D#getting-started)
* [Using the Console User Interface](https://github.com/HelloWorld7-beep/Wiki_Test_Genome_Assembly/wiki/Instructions-%5BFlye%5D#using-the-console-user-interface)
* Retrieving the output

# Getting Started

***

### 1. Clone the github repository

  - **a.** Connect to Anvil through a terminal. If you don't have ssh keys setup, you can login to [Open On demand] (https://ondemand.anvil.rcac.purdue.edu/pun/sys/dashboard) and go to Clusters located at the top, then select Anvil Shell Access.
   
    ![image](https://github.com/user-attachments/assets/035eb153-9228-475a-99ff-92e287a27b00)

  - **b.** Navigate to an appropriate directory to clone the repository. We recommend the project directory for Anvil.

    * To change to the project directory, type `cd $PROJECT`. 

    * If you would like to see what is in your project directory, type `ls`.

    * To change to a subfolder in the project directory, type `cd` and the name of a directory that you see in `ls`. Additional commands can be found [here](https://github.com/HelloWorld7-beep/Wiki_Test_RNA_seq/wiki/Basic-Linux-Commands).

  - **c.** Once in your desired folder, you can now clone the repo. 

    + Type `git clone (add link here)`.


***

### 2. Change to the Genome Assembly workflow directory

  - **a.** Type `cd HPC-Genome-Assembly`.


***

### 3. Run the console user interface.

  - **a.** Type `module load conda`

  - **b.** Type `python CUI_merged.py`

Congrats! This user interface will take you through all of the steps of the workflow. It is recommended to put the terminal to full screen when using the user interface.


***
# Using the Console User Interface

### 1. Starting the Workflow
* a. Select the flye option
![](https://github.com/user-attachments/assets/1a300011-adfb-4058-930c-3c44acb79028)


***
### 2. Setup the workflow

We will call the following page containing the steps our main menu for the remainder of the instructions.

* a. Select the Setup button
![](https://github.com/user-attachments/assets/b589ce50-fa94-4e8d-b2b6-1c8f6fc00e6a)

* b. Type in your username, a label for your workflow, the name of your fastq file, and the genome size of the sample. Optionally, you may type in your email to receive updates on jobs or your allocation id if you would like to use a different one than the default.
    * Your **username** is in the format x-username. It is listed in the top right of onDemand.
    * The **workflow label** will be used to create new folders to keep track of your data for this run of the workflow. For example, if you are using Drosophila Melanogaster data, then you might call your workflow label drosophila_melanogaster or fruit_fly.
    * Put the name of your fastq file containing your **raw data** such as SRR13070625_Nanopore_sequencing_Drosophila_melanogaster.fastq.
    * Put the **genome size** of the sample in millions of base pairs. For example, the genome size for Drosophila Melanogaster would be 180m.

  ![](https://github.com/user-attachments/assets/45059b0a-1e50-4a3f-ae93-b4beacf8bb5f)

* c. Select the Submit button. If the information is invalid, an error message may appear. Otherwise, you will be taken back to the main menu.
![](https://github.com/user-attachments/assets/ecd73241-0c03-4f68-98c2-09847f43295e)

* d. Place your fastq file into the folder named after your _workflow label_ located in 1_quality/raw_data/_workflow_label_/.


***

### 3. Going through the steps
The following shows how a user can run the steps. Some steps allow you to edit options. Options that are required are indicated by a *. All steps allow you to 'run' the step, which sends a job to Anvil that performs the step.

a. Select Step 1
