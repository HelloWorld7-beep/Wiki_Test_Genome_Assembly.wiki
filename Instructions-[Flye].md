These are the instructions for using the Flye workflow. This workflow should be used if you have **Oxford Nanopore Reads**, otherwise use the Hifiasm workflow.

# Table of Contents
* [Getting Started](https://github.com/HelloWorld7-beep/Wiki_Test_Genome_Assembly/wiki/Instructions-%5BFlye%5D#getting-started)
* [Using the Console User Interface](https://github.com/HelloWorld7-beep/Wiki_Test_Genome_Assembly/wiki/Instructions-%5BFlye%5D#using-the-console-user-interface)
* [Retrieving the Output](https://github.com/HelloWorld7-beep/Wiki_Test_Genome_Assembly/wiki/Instructions-%5BFlye%5D#retrieving-the-output)

# Getting Started

***

### 1. Clone the github repository

  - **a.** Connect to Anvil through a terminal. If you don't have ssh keys setup, you can login to [Open On demand] (https://ondemand.anvil.rcac.purdue.edu/pun/sys/dashboard) and go to Clusters located at the top, then select Anvil Shell Access.
   
    ![image](https://github.com/user-attachments/assets/035eb153-9228-475a-99ff-92e287a27b00)

  - **b.** Navigate to an appropriate directory to clone the repository. We recommend the project directory for Anvil.

    * To change to the project directory, type `cd $PROJECT`. 

    * If you would like to see what is in your project directory, type `ls`.

    * To change to a subfolder in the project directory, type `cd` and the name of a directory that you see in `ls`. Additional commands can be found [here](https://github.com/HelloWorld7-beep/Wiki_Test_Genome_Assembly/wiki/%F0%9F%9B%88-Miscellaneous#basic-linux-commands).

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

* b. Fill in the required information. Optionally, you may type in your email to receive updates on jobs or your allocation id if you would like to use a different one than the default.
    * Your **username** is in the format x-username. It is listed in the top right of onDemand.
    * The **workflow label** will be used to create new folders to keep track of your data for this run of the workflow. For example, if you are using Drosophila Melanogaster data, then you might call your workflow label drosophila_melanogaster or fruit_fly.
    * Put the name of your fastq file containing your **raw data** such as SRR13070625_Nanopore_sequencing_Drosophila_melanogaster.fastq.
    * Put the **genome size** of the sample in millions of base pairs. For example, the genome size for Drosophila Melanogaster would be 180m.

  ![](https://github.com/user-attachments/assets/45059b0a-1e50-4a3f-ae93-b4beacf8bb5f)

* c. Select the Submit button. If the information is invalid, an error message may appear. Otherwise, you will be taken back to the main menu.
![](https://github.com/user-attachments/assets/ecd73241-0c03-4f68-98c2-09847f43295e)

* d. Place your fastq file into the folder named after your _workflow label_ located in 1_quality/raw_data/_workflow_label_/.
  
  Detailed instructions can be found [here](https://github.com/HelloWorld7-beep/Wiki_Test_Genome_Assembly/wiki/%E2%80%8F%F0%96%A6%B9-Using-OnDemand#importing-data).


***

### 3. Going through the steps
The following shows how a user can run the steps. Some steps allow you to edit options. Options that are required are indicated by a *. All steps allow you to 'run' the step, which sends a job to Anvil that performs the step.

* a. Select Step 1
![](https://github.com/user-attachments/assets/dad6b470-ac37-4514-8c99-996af5ab6b92)

* b. Select Step A (Raw Reads Quality Assessment)
![](https://github.com/user-attachments/assets/259fc83e-b1a4-4f09-b2e7-9046d3a3d298)

* c. You may fill in the information for running the step. If you don't fill an option out, the default value will be kept. If you want additional info about each option or want to know what the default values are, select the help button.
![](https://github.com/user-attachments/assets/c63aa03b-6750-46e3-8f12-4a2f97552b86)

* d. Select the run button. This will send your job with the options you selected to the job queue on Anvil.
![](https://github.com/user-attachments/assets/4f7e798c-67ee-4da9-aa16-cb18be2b2541)
![](https://github.com/user-attachments/assets/28f4ce7b-2c5f-4fdc-9171-27b19a81d381)

* e. Select the View/Cancel jobs button and view your job
![](https://github.com/user-attachments/assets/f68644a4-de2d-4ecd-b091-5359b482016d)
![](https://github.com/user-attachments/assets/19457d57-6a70-4abf-9ff9-36d603914b08)

The job will disappear from the queue when completed or if canceled.
***

# Retrieving the output
If your job was successful then you may retrieve the output. Otherwise, check the error and output logs to identify the problem.

There are multiple ways to get the output of each step. The first thing to note is the basic file structure of the workflow:

       ├── 📄 CUI_merged.py
       ├── 📁 flye
       │       ├── 📁 0_setup
       │       │       ├── 📄 flye_config.sh
       │       │       ├── 📄 makeScripts.py
       │       │       └── 📄 runCommands.py
       │       ├── 📁 1_quality
       │       │       ├── 📄 1A_quality_raw.sh
       │       │       ├── 📄 1B_filtered.sh
       │       │       ├── 📄 1C_quality_filtered.sh
       │       │       ├── 📁 raw_data
       │       │       │       └── ⭐workflow_label⭐
       │       │       └── 📁 filtered_data
       │       │               └── workflow_label
       │       ├── 📁 2_assembly
       │       │       ├── 📄 2_assembly.sh
       │       │       └── flye_output_workflow_label
       │       └── 📁 3_post_assembly
       │               ├── 📄 3A_quast.sh
       │               ├── 📄 3B_compleasm.sh
       │               └── 📄 3C_bandage.sh
       └── 📁 hifiasm
               ├── ...

For each step, you can find the associated output under the folder that matches the step. For example, the step 1A output which includes quality assessments of your raw reads will be located under the folder 1_quality. You will find the assessments inside the raw_data folder under a folder named after your workflow label as indicated by the ⭐s on the diagram.

Below are steps for retrieving Step 1A's output using On Demand. More guided steps can be found [here](https://github.com/HelloWorld7-beep/Wiki_Test_Genome_Assembly/wiki/%E2%80%8F%F0%96%A6%B9-Using-OnDemand#exporting-data).

       1. Select Files at the top from the On demand dashboard.
       2. Select the directory that you put the Genome Assembly workflow in. If you followed the previous instructions, this will be the Project directory.
       3. Select the HPC-Genome_Assembly folder.
       4. Select flye.
       5. Select 1_quality.
       6. Select raw_data.
       7. Select the folder that matches your workflow label,  ex: fruit_fly
       8. Select the three dots next to your desired file.
       9. Select download
      *For multiple files, select the checkbox next to each desired file and select download at the top of the page.
