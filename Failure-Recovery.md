---
**Failed pipelines can be restarted after addressing the root cause**

To determine the root cause of the failure:

*  Review the notification email for Java stack trace & script failure details

*  Check project log file for additional context 

*  If R failures occur, execute the scp command found in the notification the email to download the taxonomy tables, R script, & R debug log files.  Review the log files, and run the R script locally to investigate.

*  Fix the problem and resume your pipeline by adding "r" or "restart" (not case sensitive) when calling run.sh

