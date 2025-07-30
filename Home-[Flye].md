# Flye Workflow Overview
### What is Flye?

Flye is a de novo assembler that uses repeat graphs for sequencing reads such as PacBio Reads or Oxford Nanopore Reads. In this particular workflow template, you should choose the flye option if you have **Oxford Nanopore Technologies (ONT) Reads**. 

### Why is Flye good for ONT reads?
ONT reads are error-prone, so an algorithm like Flye's that handles high error rates and maximizes accuracy is a good option.



For more information, the Flye documentation can be found [here](https://github.com/mikolmogorov/Flye?tab=readme-ov-file).

## Steps
The following steps outline what processes the workflow performs and with what tools.
1. Quality control
   * A. Quality assessment of raw reads with _Nanoplot_
   * B. Filtering raw reads with _Filtlong_
   * C. Quality assessment of filtered reads with _Nanoplot_
2. Assembly
   * A. Genome assembly with _Flye_
3. Post-assembly
   * A. Summary report of assembled genome with _Quast_
   * B. Genome completeness report with _Compleasm_
   * C. Summary and visuals with _Bandage_

## File Structure
The file structure shows the folders where the user places their data, the scripts, and the folders where the output will be.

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
       │       │       │       └── workflow_label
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
 