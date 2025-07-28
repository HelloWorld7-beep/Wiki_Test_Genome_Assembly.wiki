This page details how the full Flye Genome Assembly Workflow works.

# Overview
The workflow works by allowing the user to utilize the interface on the frontend to change the config file variables on the backend. The config contains variables like the user's username, email, allocation id, the paths to each set of data, and the user's preferences for the bioinformatics tools. Scripts are created and use the variables from the flye config file for each step. The scripts are then able to be run by pressing a button on the frontend that calls `sbatch` on the backend thus submitting the job. The detailed explanation for each file's function is listed below.

# File Structure

     ├── 📄 CUI_merged.py
     ├── 📁 flye
     │       ├── 📁 0_setup
     │       │       ├── 📁 __pycache__
     │       │       ├── 📄 flye_config.sh
     │       │       ├── 📄 makeScripts.py
     │       │       └── 📄 runCommands.py
     │       ├── 📁 1_quality
     │       │       ├── 📄 1A_quality_raw.sh
     │       │       ├── 📄 1B_filtered.sh
     │       │       ├── 📄 1C_quality_filtered.sh
     │       │       ├── 📁 raw_data
     │       │       │       └── workflow_label
     │       │       │           ├── 📄 *.fastq
     │       │       └── 📁 filtered_data
     │       │               └── workflow_label
     │       │       │           ├── 📄 *filtered.fastq
     │       ├── 📁 2_assembly
     │       │       ├── 📄 2_assembly.sh
     │       │       └── flye_output_workflow_label
     │       └── 📁 3_post_assembly
     │               ├── 📄 3A_quast.sh
     │               ├── 📄 3B_compleasm.sh
     │               └── 📄 3C_bandage.sh
     └── 📁 hifiasm
             ├── ...

# Files

## General Files
* CUI_merged.py
* flye_config.sh
* makeScripts.py
* runCommands.py

## Step 1 Files
* 1A_quality_raw.sh
* 1B_filtered.sh
* 1C_quality_filtered.sh

## Step 2 Files
* 2_assembly.sh

## Step 3 Files
* 3A_quast.sh
* 3B_compleasm.sh
* 3C_bandage.sh

# File Explanation

***

## CUI_merged.py
Location: HPC-Genome-Assembly

Function: The python file that runs the console user interface. The user interface is created with Urwid.

***

## flye_config.sh
Location: HPC-Genome-Assembly/flye/0_setup

Function: Stores the variables for the workflow.

***

## makeScripts.py
Location: HPC-Genome-Assembly/flye/0_setup

Function: Writes the scripts into their appropriate directory.

***

## runCommands.py
Location: HPC-Genome-Assembly/flye/0_setup

Function: Runs command-line commands like sbatch, squeue, scancel, userinfo, mkdir, and ls to assist the functionality in the interface. It also handles reading and writing to the config file.

***

## 1A_quality_raw.sh
**Location:** 

      HPC-Genome-Assembly/flye/1_quality

**Function:** 

     Runs quality assessment reads of the user's raw reads.

**Tools:**

     Nanoplot

**Options:**

     Plot: A choice for which kind of plot should be used for the quality assessment.
           - kde
           - dot

     DPI: A choice for the dots per inch (DPI) for the resolution of the images produced for the quality assessment.
   
**Input:**

     1_quality/raw_data/workflow_label/*.fastq :  the user's raw data in fastq format

**Output:**

     1_quality/raw_data/workflow_label : html, png, txt, and log files of quality assessments

                                         workflow_label_LengthvsQualityScatterPlot_kde.html
                                         workflow_label_LengthvsQualityScatterPlot_kde.png
                                         workflow_label_NanoPlot_20250617_1233.log
                                         workflow_label_NanoPlot-report.html
                                         workflow_label_NanoStats.txt
                                         workflow_label_Non_weightedHistogramReadlength.html
                                         workflow_label_Non_weightedHistogramReadlength.png
                                         workflow_label_Non_weightedLogTransformed_HistogramReadlength.html
                                         workflow_label_Non_weightedLogTransformed_HistogramReadlength.png
                                         workflow_label_WeightedHistogramReadlength.html
                                         workflow_label_WeightedHistogramReadlength.png
                                         workflow_label_WeightedLogTransformed_HistogramReadlength.html
                                         workflow_label_WeightedLogTransformed_HistogramReadlength.png
                                         workflow_label_Yield_By_Length.html
                                         workflow_label_Yield_By_Length.png  