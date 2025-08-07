The following outlines possible fixes to errors.

***

### Command-line errors
Errors that may occur in the command-line (ex: trying to start the console user interface, changing directories)
| Error | Solution |
| --- | --- |
|-bash: python: command not found | Try module load conda or ml conda.|

***

### Sbatch errors
Errors that occur when trying to run a job (when pressing the run button).
| Error | Solution |
| --- | --- |
|sbatch: error: Batch job submission failed: Invalid qos specification| Check to make sure there is a valid allocation id.|

***

### Job errors
Errors that occur during setup or after running a job that may be seen in the error logs.
| Error | Solution |
| --- | --- |
| [0] Unable to get the allocation id or email with the username {}.| Make sure you typed in your ACCESS id correctly and re-enter it or manually type in your allocation or email. <br />If you are in a python environment, there can be issues automatically getting your id and email.
| [1A] File provided doesn't exist or the path is incorrect:|Check to make sure files have been placed in the correct folder and that your workflow label is correct|
| [1B] Error: cannot find file: |Check to make sure files have been placed in the correct folder and that your workflow label is correct|
| [1C] Fatal: No reads found in input.| Check to make sure files have been placed in the correct folder, your workflow label is correct, and you have run step 1B|
|[3A] ERROR! File not found (contigs): |Check to make sure files have been placed in the correct folder, your workflow label is correct, and you have run step 2|
|[3B] [ERROR]?[failed to open/build the index... |Check to make sure files have been placed in the correct folder, your workflow label is correct, and you have run step 2|
|[3C] Bandage error: file.. does not exist|Check to make sure files have been placed in the correct folder, your workflow label is correct, and you have run step 2|
|[1 - 3] slurmstepd: error: *** JOB ##### ON #### CANCELLED AT 2025-07-30T11:23:54 DUE TO TIME LIMIT *| Increase the amount of time under Edit Options for the step you are running and press submit.|
|[1 - 3] slurmstepd: error: Detected 1 oom_kill event in StepId=#######.batch. Some of the step tasks have been OOM Killed| Increase the number of tasks or use a wholenode node type instead of shared for the step you are running and press submit. For step 2, it is suggested to use a wholenode.|