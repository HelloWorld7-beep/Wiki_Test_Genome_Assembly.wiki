The following outlines possible fixes to errors.

***

### Command-line errors
Errors that may occur in the command-line.
| Error | Solution |
| --- | --- |
|-bash: python: command not found | Try module load conda or ml conda.|

***

### Sbatch errors
Errors that occur when trying to run a job.
| Error | Solution |
| --- | --- |
|sbatch: error: Batch job submission failed: Invalid qos specification| Check to make sure there is a valid allocation id.|

***

### Job errors
Errors that occur during setup or after running a job.
| Error | Solution |
| --- | --- |
|OOM - out of memory| In the header of the script, change the amount of memory or use a wholenode partition instead of shared.|
| [0] Unable to get the allocation id or email with the username {}.| Make sure you typed in your ACCESS id correctly and re-enter it or manually type in your allocation or email.