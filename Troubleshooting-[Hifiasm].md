
# List of possible errors:

## [4] Run Batch Jobs:
* ERROR: 'sbatch' command not found
   * Means that you need to ensure Slurm is installed and in your PATH.
* ERROR: sbatch: error: Batch job submission failed: Invalid account or account/partition combination specified
   * This means that the allocation ID is not correct. Go back to the **[1] Main Menu** page, click the **[Modify Script Variables]** button, select **[General]** then EITHER put in your "**anvil_username**" (ex. x-username) OR if you know your own allocation ID, put it into "**my_ID**".

## [5] Viewing & Cancelling Running Jobs:
* Please enter a valid id
   * This means that the run ID (i.e. JOBID), entered in to cancel that job, is incorrect or doesn't match up with any of the current run IDs. Please check it for any typos. 
   * TIP: You can press Shift in order to select text, then ctrl + c and ctrl + v to copy and paste it. This can be helpful for the long run IDs, if you want to copy and paste one from the result of the "Show the running jobs" button.