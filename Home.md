# Welcome to the BioLockJ wiki!
---
This software generates and executes bash scripts to preprocess raw sequence data, assign taxonomy, and output standardized OTU raw count and relative abundance tables.  If a metadata is provided, generate R scripts to report significant metadata-OTU associations for both parametric and non-parametric univariate statistical models, which are assigned based on data type.

To deploy this Java application, [download the JAR file](https://github.com/mikesioda/BioLockJ/tree/master/dist), at least one classifier, and the classifier's [software dependencies](https://github.com/mikesioda/BioLockJ/wiki/Software-Dependencies).  

![alt text](https://github.com/mikesioda/BioLockJ/blob/master/doc/img/BioLockJ_Flowchart.png "BioLockJ System Diagram")
---
### To launch BioLockJ, pass the configuration file to run.sh
---
Example: 
* ./run.sh ./resources/config_templates/rdpTemplate.properties
---
### To restarting a failed pipeline, add a 2nd parameter ("restart" or "r")
---
Examples:
* ./run.sh ./resources/config_templates/rdpTemplate.properties r
* ./run.sh ./resources/config_templates/rdpTemplate.properties restart

