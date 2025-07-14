# What is Genome Assembly?
Genome Assembly is a protocol for assembling a whole genome given reads.

# Why use this workflow?
Without a good understanding of both bash scripts and the Linux command line, it is difficult for scientists to use High Performance Computing (HPC) bioinformatics pipelines, such as for variant calling.
Therefore, this workflow allows scientists to run a workflow without needing to know how to code. Instead, we have implemented a Console User Interface (CUI) which has the various functionalities of allowing users to edit, run, view, etc. batch jobs and do genome assembly.

## File Structure

```
.
├── config.sh
├── CUI_merged.py
├── flye
│   ├── 0_setup
│   │   ├── flye_config.sh
│   │   ├── makeScripts.py
│   │   └── runScripts.py
│   ├── 1_quality
│   │   ├── 1A_quality_raw.sh
│   │   ├── 1BC_quality.sh
│   │   ├── 1B_filtered.sh
│   │   ├── 1C_quality_filtered.sh
│   │   ├── 1_quality.sh
│   │   ├── filtered_data
│   │   └── raw_data
│   ├── 2_assembly
│   │   ├── 2_assembly.sh
│   ├── 3_post_assembly
│   │   ├── 3A_quast.sh
│   │   ├── 3B_compleasm.sh
│   │   ├── 3C_bandage.sh
│   │   ├── 3_post_assembly.sh
│   └── docs
│       └── README.md
├── hifiasm
│   ├── 0_setup
│   │   ├── compleasm_lineages_list.txt
│   │   ├── config.sh
│   │   ├── CUI_Utils.py
│   │   ├── CUI_Write_Batch_Scripts.py
│   │   └── README.md
│   ├── 1_quality
│   │   ├── A_NanoPlot_raw.sh
│   │   ├── batch_run_A.sh
│   │   ├── batch_run_B.sh
│   │   ├── batch_run_C.sh
│   │   ├── B_Filtlong_filt.sh
│   │   ├── C_NanoPlot_filt.sh
│   │   ├── filtered_data
│   │   ├── raw_data
│   │   ├── README.md
│   ├── 2_assembly
│   │   ├── batch_run_D_E.sh
│   │   ├── D_HiFiasm_gen.sh
│   │   ├── E_HiFiasm_purge.sh
│   │   ├── README.md
│   ├── 3_post_assembly
│   │   ├── batch_run_F.sh
│   │   ├── batch_run_G.sh
│   │   ├── batch_run_H.sh
│   │   ├── batch_run_I.sh
│   │   ├── F_Awk_extract.sh
│   │   ├── G_Quast_assess.sh
│   │   ├── H_Compleasm_assess.sh
│   │   ├── I_Bandage_image.sh
│   │   └── README.md
│   ├── docs
│   │   └── README.md
│   └── README.md
├── README.md
└── src
    └── modules
        └── modules.sh
```