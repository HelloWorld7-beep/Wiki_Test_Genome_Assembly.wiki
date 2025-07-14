# What is Hifiasm?
HiFiasm is a de novo (from scratch) assembler that can be used for PacBio reads.

# How is it different from Flye?
The difference between Hifiasm and Flye is the data that they use to perform genome assembly. Hifiasm is used for PacBio HiFi reads (high-fidelity, long reads), whereas Flye is used for Oxford Nanopore Technologies (ONT) reads, which can be more error-prone than HiFi reads.

## File Structure ('hifiasm' folder in the main repo)

```
.
├── 0_setup
│   ├── compleasm_lineages_list.txt
│   ├── config.sh
│   ├── CUI_Utils.py
│   ├── CUI_Write_Batch_Scripts.py
│   └── README.md
├── 1_quality
│   ├── A_NanoPlot_raw.sh
│   ├── batch_run_A.sh
│   ├── batch_run_B.sh
│   ├── batch_run_C.sh
│   ├── B_Filtlong_filt.sh
│   ├── C_NanoPlot_filt.sh
│   ├── filtered_data
│   ├── raw_data
│   ├── README.md
│   └── run_A.txt
├── 2_assembly
│   ├── batch_run_D_E.sh
│   ├── D_HiFiasm_gen.sh
│   ├── E_HiFiasm_purge.sh
│   └── README.md
├── 3_post_assembly
│   ├── batch_run_F.sh
│   ├── batch_run_G.sh
│   ├── batch_run_H.sh
│   ├── batch_run_I.sh
│   ├── F_Awk_extract.sh
│   ├── G_Quast_assess.sh
│   ├── H_Compleasm_assess.sh
│   ├── I_Bandage_image.sh
│   └── README.md
├── docs
│   └── README.md
└── README.md
```