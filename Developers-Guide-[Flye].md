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
     │       │       │           ├── workflow_label_LengthvsQualityScatterPlot_kde.png
     │       │       │           ├── workflow_label_NanoPlot_20250617_1233.log
     │       │       │           ├── workflow_label_NanoPlot-report.html
     │       │       │           ├── workflow_label_NanoStats.txt
     │       │       │           ├── workflow_label_Non_weightedHistogramReadlength.html
     │       │       │           ├── workflow_label_Non_weightedHistogramReadlength.png
     │       │       │           ├── workflow_label_Non_weightedLogTransformed_HistogramReadlength.html
     │       │       │           ├── workflow_label_Non_weightedLogTransformed_HistogramReadlength.png
     │       │       │           ├── workflow_label_WeightedHistogramReadlength.html
     │       │       │           ├── workflow_label_WeightedHistogramReadlength.png
     │       │       │           ├── workflow_label_WeightedLogTransformed_HistogramReadlength.html
     │       │       │           ├── workflow_label_WeightedLogTransformed_HistogramReadlength.png
     │       │       │           ├── workflow_label_Yield_By_Length.html
     │       │       │           └── workflow_label_Yield_By_Length.png
     │       │       └── 📁 filtered_data
     │       │               └── workflow_label
     │       │                   ├── 📄 *filtered.fastq
     │       │                   ├── workflow_label_postLengthvsQualityScatterPlot_kde.png
     │       │                   ├── workflow_label_postNanoPlot_20250617_1233.log
     │       │                   ├── workflow_label_postNanoPlot-report.html
     │       │                   ├── workflow_label_postNanoStats.txt
     │       │                   ├── workflow_label_postNon_weightedHistogramReadlength.html
     │       │                   ├── workflow_label_postNon_weightedHistogramReadlength.png
     │       │                   ├── workflow_label_postNon_weightedLogTransformed_HistogramReadlength.html
     │       │                   ├── workflow_label_postNon_weightedLogTransformed_HistogramReadlength.png
     │       │                   ├── workflow_label_postWeightedHistogramReadlength.html
     │       │                   ├── workflow_label_postWeightedHistogramReadlength.png
     │       │                   ├── workflow_label_postWeightedLogTransformed_HistogramReadlength.html
     │       │                   ├── workflow_label_postWeightedLogTransformed_HistogramReadlength.png
     │       │                   ├── workflow_label_postYield_By_Length.html
     │       │                   └── workflow_label_postYield_By_Length.png
     │       ├── 📁 2_assembly
     │       │       ├── 📄 2_assembly.sh
     │       │       └── flye_output_workflow_label
     │       │           ├── 📁 00-assembly
     │       │           ├── 📁 10-consensus
     │       │           ├── 📁 20-repeat
     │       │           ├── 📁 30-contigger
     │       │           ├── 📁 40-polishing
     │       │           ├── assembly.fasta
     │       │           ├── assembly_graph.gfa
     │       │           ├── assembly_graph.gv
     │       │           ├── assembly_info.txt
     │       │           ├── flye.log
     │       │           └── params.json
     │       └── 📁 3_post_assembly
     │               ├── 📄 3A_quast.sh
     │               ├── 📄 3B_compleasm.sh
     │               ├── 📄 3C_bandage.sh
     │               ├── 📁 quast_output_workflow_label 
     │               │       ├── basic_stats
     │               │       ├── quast.log
     │               │       ├── report.text
     │               │       ├── report.tsv
     │               │       ├── report.txt
     │               │       ├── transposed_report.tex
     │               │       ├── transposed_report.tsv
     │               │       └── transposed-report.txt
     │               ├── 📁 comleasm_output_workflow_label 
     │               │       ├── 📁 lineage
     │               │       ├── 📁 mb_downloads
     │               │       ├── summary.txt
     │               ├── 📁 bandage_output_workflow_label 
     │               │       ├── bandage_visual_contigs.png
     │               │       ├── bandage_visual_edges.png
     │               │       ├── bandageinfo.txt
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

Function: Stores the variables for the workflow. This includes:
* allocation id
* email
* username
* workflow label
* raw data name
* genome size of the raw data species
* data paths to the workflow folder (flye folder), raw data folder, raw data, and filtered data folder
* plot type for nanoplot plots (dot or kde)
* dpi for nanoplot plots
* the bases to retain for filtering
* the percentage of reads to keep for filtering
* the minimum length for reads to be retained for filtering
* the BUSCO lineage database to be used for checking genome completeness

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

|   |   |
|---|---|
|**Location:** |HPC-Genome-Assembly/flye/1_quality|
|**Function:** | Runs quality assessment reads of the user's raw reads.|
|**Tools:**    | Nanoplot |
|**Options:**  |Plot: Which kind of plot should be used for the quality assessment. <br />- kde <br />- dot<br /><br /> DPI: The dots per inch (DPI) for the resolution of the images produced for the quality assessment.
|**Input:**    |The user's raw data in fastq format:<br /><br />*.fastq
|**Output:**   |Various quality assessments:<br /><br />workflow_label_LengthvsQualityScatterPlot_kde.html<br />workflow_label_LengthvsQualityScatterPlot_kde.png<br />workflow_label_NanoPlot_20250617_1233.log<br />workflow_label_NanoPlot-report.html<br />workflow_label_NanoStats.txt<br />workflow_label_Non_weightedHistogramReadlength.html<br />workflow_label_Non_weightedHistogramReadlength.png<br />workflow_label_Non_weightedLogTransformed_HistogramReadlength.html<br />workflow_label_Non_weightedLogTransformed_HistogramReadlength.png<br />workflow_label_WeightedHistogramReadlength.html<br />workflow_label_WeightedHistogramReadlength.png<br />workflow_label_WeightedLogTransformed_HistogramReadlength.html<br />workflow_label_WeightedLogTransformed_HistogramReadlength.png<br />workflow_label_Yield_By_Length.html<br />workflow_label_Yield_By_Length.png  

## 1B_filtered.sh
|   |   |
|---|---|
|**Location:** |HPC-Genome-Assembly/flye/1_quality|
|**Function:** | Runs quality assessment reads of the user's raw reads.|
|**Tools:**    | Filtlong |
|**Options:**  |Bases to retain: The number of bases to retain when filtering the raw reads. <br /><br />Percentage of reads to keep: The percentage of reads to keep when filtering. <br /><br />Minimum read length: The minimum length a read can have to be kept. Reads with a length below the minimum are thrown out.
|**Input:**    | The user's raw data in fastq format:<br /><br />*.fastq |
|**Output:**   | A fastq file of the reads after being filtered:<br /><br />*-filtered.fastq : filtered reads|

## 1C_quality_filtered
|   |   |
|---|---|
|**Location:** |HPC-Genome-Assembly/flye/1_quality|
|**Function:** | Runs quality assessment reads of the user's filtered reads.|
|**Tools:**    | Nanoplot |
|**Options:**  |Plot: Which kind of plot should be used for the quality assessments. <br />- kde <br />- dot<br /><br /> DPI: The dots per inch (DPI) for the resolution of the images produced for the quality assessments.
|**Input:**    |The user's raw data in fastq format:<br /><br />*.fastq
|**Output:**   |Various quality assessments:<br /><br />workflow_label_postLengthvsQualityScatterPlot_kde.html<br />workflow_label_postLengthvsQualityScatterPlot_kde.png<br />workflow_label_postNanoPlot_20250617_1233.log<br />workflow_labelpost_NanoPlot-report.html<br />workflow_label_postNanoStats.txt<br />workflow_label_postNon_weightedHistogramReadlength.html<br />workflow_label_postNon_weightedHistogramReadlength.png<br />workflow_label_postNon_weightedLogTransformed_HistogramReadlength.html<br />workflow_label_postNon_weightedLogTransformed_HistogramReadlength.png<br />workflow_label_postWeightedHistogramReadlength.html<br />workflow_label_postWeightedHistogramReadlength.png<br />workflow_label_postWeightedLogTransformed_HistogramReadlength.html<br />workflow_label_postWeightedLogTransformed_HistogramReadlength.png<br />workflow_label_postYield_By_Length.html<br />workflow_label_postYield_By_Length.png  

## 2_assembly.sh
|   |   |
|---|---|
|**Location:** |HPC-Genome-Assembly/flye/2_assembly|
|**Function:** | Runs genome assembly on the user's filtered reads.|
|**Tools:**    | Flye |
|**Options:**  | None |
|**Input:**    | The user's filtered data in fastq format:<br /><br />*-filtered.fastq |
|**Output:**   | A folder containing all of the output from flye:<br /><br />00-assembly : draft assembly output<br />10-consensus : consensus refinement output<br />20-repeat : repeat graph construction and analysis output<br />30-contigger : final contig creation output<br />40-polishing : final polishing step for improving assembly quality output <br />assembly.fasta : final polished assembly sequence<br />assembly_graph.gfa : final polished assembly graph in GFA format<br />assembly_graph.gv : visualization of final assembly graph<br />assembly_info.txt : summary information about the assembly.<br />flye.log : Flye run log<br />params.json|

## 3A_quast.sh
|   |   |
|---|---|
|**Location:** |HPC-Genome-Assembly/flye/3_post_assembly|
|**Function:** | Runs quast to determine assembly contiguity of the assembled genome.|
|**Tools:**    | Quast |
|**Options:**  | None |
|**Input:**    | The user's assembled genome file in fasta format:<br /><br />assembly.fasta |
|**Output:**   | A folder containing all of the output from quast:<br /><br />basic_stats : an empty folder<br />quast.log : a log of when quast ran<br />report.tex : the report.txt file in tex format<br />report.tsv : the report.txt file in TSV format<br />report.txt : a statistics report on the final assembled genome including number of contigs, total length, N50, L50, etc.<br />transposed_report.tex : the transposed-report.txt file in tex format<br />transposed_report.tsv: the transposed-report.txt file in TSV format<br />transposed-report.txt: the transposed version of the report.txt file|

## 3B_compleasm.sh
|   |   |
|---|---|
|**Location:** |HPC-Genome-Assembly/flye/3_post_assembly|
|**Function:** | Runs compleasm to determine the genome completeness.|
|**Tools:**    | Compleasm |
|**Options:**  | Lineage: The BUSCO lineage database |
|**Input:**    | The user's assembled genome file in fasta format:<br /><br />assembly.fasta |
|**Output:**   | A folder containing assessments from compleasm:<br /><br />lineage : a folder containing the information for the lineage<br />mb_downloads: the downloads required to complete the assessment<br />summary.txt: a file containing the following statistics<br /><br /> - S (Single Copy Complete Genes): The BUSCO genes that can be entirely aligned in the assembly, with only one copy present.<br />- D (Duplicated Complete Genes): The BUSCO genes that can be completely aligned in the assembly, with more than one copy present.<br />- F (Fragmented Genes, subclass 1): The BUSCO genes which only a portion of the gene is present in the assembly, and the rest of the gene cannot be aligned.<br />- I (Fragmented Genes, subclass 2): The BUSCO genes in which a section of the gene aligns to one position in the assembly, while the remaining part aligns to another position.<br />- M (Missing Genes): The BUSCO genes with no alignment present in the assembly.|

## 3C_bandage.sh
|   |   |
|---|---|
|**Location:** |HPC-Genome-Assembly/flye/3_post_assembly|
|**Function:** | Runs bandage to get visuals of the contigs and edges of the completed genome.|
|**Tools:**    | Bandage |
|**Options:**  | None |
|**Input:**    | The user's assembled genome file in fasta and gfa format:<br /><br />assembly.fasta<br />assembly-graph.gfa |
|**Output:**   | A folder containing all of the output from bandage:<br /><br />bandage_visual_contigs.png : an image showing the individual contigs<br />bandage_visual_edges.png : an image showing the edges<br />bandageinfo.txt : a summary file of the nodes and edges from the gfa file|

