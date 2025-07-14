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
│   │   ├── __pycache__
│   │   │   ├── makeScripts.cpython-312.pyc
│   │   │   └── runScripts.cpython-312.pyc
│   │   └── runScripts.py
│   ├── 1_quality
│   │   ├── 1A_quality_raw.sh
│   │   ├── 1BC_quality.sh
│   │   ├── 1B_filtered.sh
│   │   ├── 1C_quality_filtered.sh
│   │   ├── 1_quality.sh
│   │   ├── filtered_data
│   │   │   ├── test_1
│   │   │   └── test_2
│   │   │       ├── test_2post_LengthvsQualityScatterPlot_kde.html
│   │   │       ├── test_2post_LengthvsQualityScatterPlot_kde.png
│   │   │       ├── test_2post_NanoPlot_20250617_1501.log
│   │   │       ├── test_2post_NanoPlot-report.html
│   │   │       ├── test_2post_NanoStats.txt
│   │   │       ├── test_2post_Non_weightedHistogramReadlength.html
│   │   │       ├── test_2post_Non_weightedHistogramReadlength.png
│   │   │       ├── test_2post_Non_weightedLogTransformed_HistogramReadlength.html
│   │   │       ├── test_2post_Non_weightedLogTransformed_HistogramReadlength.png
│   │   │       ├── test_2post_WeightedHistogramReadlength.html
│   │   │       ├── test_2post_WeightedHistogramReadlength.png
│   │   │       ├── test_2post_WeightedLogTransformed_HistogramReadlength.html
│   │   │       ├── test_2post_WeightedLogTransformed_HistogramReadlength.png
│   │   │       ├── test_2post_Yield_By_Length.html
│   │   │       └── test_2post_Yield_By_Length.png
│   │   └── raw_data
│   │       └── test_2
│   │           ├── test_2LengthvsQualityScatterPlot_kde.html
│   │           ├── test_2LengthvsQualityScatterPlot_kde.png
│   │           ├── test_2NanoPlot_20250617_1233.log
│   │           ├── test_2NanoPlot-report.html
│   │           ├── test_2NanoStats.txt
│   │           ├── test_2Non_weightedHistogramReadlength.html
│   │           ├── test_2Non_weightedHistogramReadlength.png
│   │           ├── test_2Non_weightedLogTransformed_HistogramReadlength.html
│   │           ├── test_2Non_weightedLogTransformed_HistogramReadlength.png
│   │           ├── test_2WeightedHistogramReadlength.html
│   │           ├── test_2WeightedHistogramReadlength.png
│   │           ├── test_2WeightedLogTransformed_HistogramReadlength.html
│   │           ├── test_2WeightedLogTransformed_HistogramReadlength.png
│   │           ├── test_2Yield_By_Length.html
│   │           └── test_2Yield_By_Length.png
│   ├── 2_assembly
│   │   ├── 2_assembly.sh
│   │   ├── assembly_run.e12040325
│   │   ├── assembly_run.o12040325
│   │   └── flye_output_test_2
│   │       └── flye.log
│   ├── 3_post_assembly
│   │   ├── 3A_quast.sh
│   │   ├── 3B_compleasm.sh
│   │   ├── 3C_bandage.sh
│   │   ├── 3_post_assembly.sh
│   │   ├── bandage_output_test_2
│   │   │   ├── bandageinfo.txt
│   │   │   ├── bandage_visual_contigs.png
│   │   │   └── bandage_visual_edges.png
│   │   ├── compleasm_output_test_2
│   │   │   └── summary.txt
│   │   └── quast_output_test_2
│   │       ├── quast.log
│   │       ├── report.tex
│   │       ├── report.tsv
│   │       ├── report.txt
│   │       ├── transposed_report.tex
│   │       ├── transposed_report.tsv
│   │       └── transposed_report.txt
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