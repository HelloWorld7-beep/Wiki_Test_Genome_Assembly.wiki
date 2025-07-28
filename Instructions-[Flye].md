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

* a. Select the flye option
![](https://github.com/user-attachments/assets/1a300011-adfb-4058-930c-3c44acb79028)
