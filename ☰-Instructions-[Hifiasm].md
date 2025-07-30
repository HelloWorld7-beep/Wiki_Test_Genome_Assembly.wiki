# How To Use This Workflow

Follow the steps below to set up and operate the workflow efficiently:

## Setup

**1. Clone the Repository**
- Use `git clone` to download this repository to your local machine.

**2. Navigate to the Repository Folder**
- Change directories into the main repository folder:
  ```bash
  cd HPC-Variant-Calling
  ```

**3. Start the Program**
- Run the following command to start the interface:
  ```bash
  python CUI.py
  ```
- The "**Welcome to the Genome Assembly Workflow**" page will then appear. If you want to assemble PacBio Hifi reads, then click the **[hifiasm (choose if you have PacBio HiFi reads)]** button. Otherwise, go to the Flye wiki instructions page.

## Running Jobs

**4. Configure Script Variables**
- Click on the **[Modify Script Variables]** button, which will take you to the "**[2] Variable Configuration Menu**" page. 
- On that page, first click the **[General]** button. Then modify the following values:
   - **curr_ID**: Enter the ID you want to denote your current run through the workflow.
      - After entering your curr_ID, the CUI will automatically create a folder in the `1_qual_control/raw_data/` directory.
   - **anvil_username**: Enter the username you use for SSH access to Anvil (e.g., `x-someusername`). Press Enter to receive a completion message. This will automatically fill in your Anvil allocation ID.
   - **my_ID**: If you want to specify a different allocation ID, enter it here.
   - **Other Variables**: Adjust the additional mandatory values on this page. For help, click the **[Help]** button next to each variable.
- ***NOTE: For the input, you must follow format guidelines. In general symbols such as !@#$%... or spaces are not allowed, only letters, numbers, dashes, periods, and underscores. If the variables is strictly numerical, please enter only numbers without spaces, letters, or other symbols.

**5. Modify Other Script Variables (Optional)**
- Click the **[Back]** button at the bottom to return to the "**[2] Variable Configuration Menu**".
- Select another script to modify, following the same steps as above.
- If you do not change a value, the default will be used. You can view defaults via the **[Help]** buttons.
- Some variables have a dropdown option. To use this, click the < ▼ > button then click whichever option you want on the scrollable popup.

**6. Add Data**
- Open another tab of the command line (that you haven't ssh'd into yet).
- Use `sftp` to transfer your data into the `1_qual_control/raw_data/curr_ID` folder (replace `curr_ID` with the value you chose).  
  If you need help with SFTP, refer to this page: [SFTP guide](https://github.com/HelloWorld7-beep/Wiki_Test_Genome_Assembly/wiki/Miscellaneous#how-to-use-sftp)

**7. Review Your Configuration**
- On the "**[1] Main Menu**" page, click **[View Current Config Choices]**.
- This opens the "**[3] View All Configurations**" page, where you can scroll through all the updated variable values from the config file.

**8. Run Batch Script Jobs**
- From the main menu, click **[Run Batch Jobs]**, which opens the "**[4] Run Batch Jobs**" page. 
- From there, select any task to execute the corresponding script.
  - For help with any task, click the **[Help]** button next to it.
  - After starting a script, a message (e.g., "Running batch job for batch_run_smth") will confirm the action.

## Other Functionality

**9. View or Cancel Running Jobs**
- From the main menu, select **[View/Cancel Job Runs]**. This will take you to the "**[5] Viewing & Cancelling Running Jobs**" page. From there:
  - This is the page where you can see your jobs running, including the ID, name, time, etc.
  - Click **Update** to update the screen. For instance if a job is currently running, you will see the TIME column change. If nothing changes, then your job must not yet be running, as the TIME will always change while it is running.
  - Click any job to **CANCEL** it.

**10. Viewing the Generated Output Files**
- From the main menu, select **[View Output Files]**. This will take you to the "**[6] Show what output files are in the folders currently**" page. From there"
  - Scroll down to see all the output folders that have been generated from each part in the pipeline.
  - If there is not yet any output, there will be a "There is currently no output from this step. Please run the script." or "This output folder does not yet exist" message in place of the output.
    - The reason behind the different messages is that some scripts generate the output folder. So either the output folder is empty, or it has not even been generated yet.
  - This page is intended to be used to have an overview of which output has been generated, which parts have succeeded and which parts have not yet been done.
  - ***NOTE: Changing the "curr_ID" config variable will change the paths, so make sure that the curr_ID in the config file is the one you currently want to see.

**11. View Error and Log Files**
- From the main menu, select **[View Error/Log Files]** to open the "**[6] Viewing Error & Output Logs**" page.
  - To view all the logs, scroll down.
  - To view one log for a part, click the < ▼ > button next to that part and then select the log. If there are no logs yet, then a "There are no logs yet for Part _ " will show.

---

