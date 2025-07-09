
# List of possible errors:

## [4] Run Batch Jobs:
* ERROR: 'sbatch' command not found
   * Means that you need to ensure Slurm is installed and in your PATH.
* ERROR: The script was unable to run. Check the GitHub wiki troubleshooting page for solutions.
   * The most plausible reason for this error is that the allocation ID is not correct. Go back to the **[1] Main Menu** page, click the **[Modify Script Variables]** button, select **[General]** then EITHER put in your anvil_username (ex. x-username) OR if you know your allocation ID, put it into my_ID.