PEGR checks every 15 min
 
**If:**

    There are new Runs in the queue AND

    Last run cegr-run-info.txt on the server which is removed AND

    New run folder has been created AND

    New run folder has RunCompletionStatus.xml 

**Then:**

    Creates the folder Cegr-Config and cegr-run-info.txt file AND 
    Changes the status of Run in PEGR website from queue to analyzing.


Note: cegr-run-info.txt will be removed by NGS pre-processing script.