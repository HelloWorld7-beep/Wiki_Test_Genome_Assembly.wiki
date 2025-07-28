This page details how the full Flye Genome Assembly Workflow works.

# Overview
The workflow works by allowing the user to utilize the interface on the frontend to change the config file variables on the backend. The config contains variables like the user's username, email, allocation id, the paths to each set of data, and the user's preferences for the bioinformatics tools. Scripts are created and use the variables from the flye config file for each step. The scripts are then able to be run by pressing a button on the frontend that calls `sbatch` on the backend thus submitting the job. The detailed explanation for each file's function is listed below.

# File Structure


# Files

## General Files
* CUI_merged.py
* flye_config.sh
* makeScripts.py
* runCommands.py