Pipeline execution is controlled by the BioLockJ configuration file.  The following list of properties are used to define all runtime parameters, software dependancies, and external inputs.  Properties are defined as name-value pairs or for list properties, as comma separated lists.

Configuration file templates for each supported classifier can be found [here]( https://github.com/mikesioda/BioLockJ/tree/master/resources/config_templates ).    

 
| Property| Description |
| :--- | :--- |
| *project.name*| Each pipeline execution generates a timestamped directory: *project.name*_yyyyMondd  |
| *project.rootDir* | Parent directory for BioLockJ project pipeline directories |
| *project.defaultProps* | Path to a default BioLockJ configuration file containing default property values that are overridden if defined in the primary configuration file  |
| *project.logLevel* | Options: DEBUG, INFO, WARN, ERROR.  Determines Java log level sensitivity |
| *project.copyInput* | Options: Y/N.  If Y, copy input.dirs into the project directory |
| *project.deleteTempFiles* | Options: Y/N.  If Y, delete module temp dirs after execution |
| *input.dirs* | Must contain files expected by the first module executed.  Multiple directories must be comma-separated. |
| *input.ignoreFiles* | Files listed here will be ignored if found in input.dirs.  Multiple files must be comma-separated. |
| *input.demultiplex* | If *input.demultiplex*=Y, provide 1st character in the sequence header after ID |
| *input.pairedReads* | Options: Y/N.  If Y, file names must include *input.forwardFileSuffix* or *input.reverseFileSuffix* |
| *input.forwardFileSuffix* | File name suffix to indicate a forward read |
| *input.reverseFileSuffix* | File name suffix to indicate a reverse read |
| *input.trimPrefix* | For files named by Sample ID, provide the prefix preceding the ID to trim when extracting Sample ID. If *input.demultiplex*=Y, provide any characters in the sequence header preceding the ID. For fastq, typically “@” |
| *input.trimSuffix* | For files named by Sample ID, provide the suffix after the ID, often this is just the file extension.  Do not include read direction indicators listed in *input.forwardFileSuffix/reverseFileSuffix*. If *input.demultiplex*=Y, provide 1st character in the sequence header after ID, for fastq, typically “:” char |
| *input.rarefyMin* | Discard samples without minimum number of sequences  |
| *input.rarefyMax* | Randomly select maximum number of sequences per sample |
| *input.trimSeqPath* | Path to file containing one primer sequence per line. | 
| *input.metadata* | Metadata file path, must have unique column headers |
| *input.nullValue* | Define how null values are represented in metadata |
| *input.commentDelim* | Define how comments are indicated in metadata |
| *input.columnDelim* | Define column delimiter for *input.metadata* |
| *cluster.host* | Cluster host address |
| *cluster.batchCommand* | The command to submit jobs on the cluster |
| *cluster.params* | Include in header of scripts submitted on cluster |
| *cluster.validateParams* | Options: Y/N.  If Y, validate procs=*script.numThreads* |
| *cluster.modules* | List of modules to load before execution.  Adds “module load” command to bash scripts. |
| *cluster.downloadModule* | The email notification will include an scp command to download this BioModule outputDir |
| *cluster.downloadDir* | A directory on the local workstation where the *cluster.downloadModule* will be downloaded |
| *script.runOnCluster* | Options: Y/N.  If Y, cluster properties is required |
| *script.exitOnError* | Options: Y/N.  If Y, program exits if any script failures occur, otherwise failures logged to failure directory |
| *script.batchSize* | Number of sequence files to process per script |
| *script.chmodCommand* | Command to grant script execute permissions |
| *script.numThreads* | Passed to number of threads parameter in classifier |
| *report.numHits* | Options: Y/N.  If Y, and add Num_Hits to metadata |
| *report.numReads* | Options: Y/N.  If Y, and add Num_Reads to metadata |
| *report.fullTaxonomyNames* | Options: Y/N.  If Y, use full taxonomy names in output files |
| *report.addGenusToSpeciesName* | Options: Y/N.  If Y, ParserModule adds genus prefix to species name in output files |
| *report.useGenusFirstInitial* | Options: Y/N.  If Y, ParserModule adds genus 1st initial prefix to species name in output tables |
| *report.minOtuCount* | ParserModule ignores OTU counts below min count |
| *report.taxonomyLevels* | Options: domain, phylum, class, order, family, genus, species.  Generate reports for listed taxonomy levels |
| *report.logBase* | Options: 10/e.  If e, use natural log (base e), otherwise use log base 10 |
| *mail.encryptedPassword* | Encrypted password from email.from account.  If BioLockJ is passed a 2nd parameter (in addition to the config file), the 2nd parameter should be the clear-text password.  The password will be encrypted and stored in the prop file for future use.  **WARNING: Base64 encryption is only a trivial roadblock for malicious users.  This functionality is intended merely to keep clear-text passwords out of the configuration files and should only be used with a disposable email.from account.** |
| *mail.from* | Notification emails sent from this account, provided *email.encryptedPassword* is valid |
| *mail.to* | Comma-separated email recipients list |
| *mail.smtp.host* | Email SMTP Host |
| *mail.smtp.port* | Email SMTP Host |
| *mail.smtp.auth* | Options: Y/N. Set the SMTP authorization property. |
| *mail.smtp.starttls.enable* | Options: Y/N. Set the SMTP start TLS property. |
| *r.debug* | Options: Y/N.  If Y, will generate R Script log files  |
| *r.nominalData* | R script adds nominal statistical models for the listed metadata attributes  |
| *r.numericData* | R script adds numeric statistical models for the listed metadata attributes  |
| *r.rareOtuThreshold* | If >1, R will filter OTUs below value provided.  If <1, R will interperate the value as a percentage and discard OTUs not found in at least that percentage of samples |
| *r.filterAttributes* | Ordered list of attributes to report on in R script |
| *r.filterOperators* | Ordered list of logical operators to apply to *r.filterAttributes* |
| *r.filterValues* | Ordered list of values to compare with *r.filterAttributes* |
| *r.filterNaAttributes* | Filter out rows with "NA" values for these attributes in R |
| *r.numHistogramBreaks* | Number of breaks in P-value histograms output by R script |
| *r.adjPvalsScope* | Options: GLOBAL, LOCAL, TAXA, ATTRIBUTE.  Used to set the p.adjust "n" parameter for how many simultaneous p-value calculations |
| *r.baseColor* | This is the base color used for labels & headings in the PDF report |
| *r.highlightColor* | This color is used to highlight significant attributes |
| *r.pointColor* | Sets the color of scatterplot points |
| *r.pAdjMethod* | Sets the p.adjust "method" parameter |
| *r.pValFormat* | Sets the format used in R sprintf() function |
| *r.pvalCutoff* | Sets p-value cutoff used to assign label *r.highlightColor* |
| *r.pch* | Sets R plot pch parameter for PDF report |
| *r.plotWidth* | Sets PDF report plot label maximum width |
| *r.topRowAdj* | Sets PDF report plot label position |
| *r.bottomRowAdj* | Sets PDF report plot label position |
| *r.leftColAdj* | Sets PDF report plot label position |
| *r.rightColAdj* | Sets PDF report plot label position |
| *r.headingLabelSize* | Sets the size of histogram & boxplot headings in PDF reports |
| *r.attributeLabelSize* | Sets the size of metadata attribute names in PDF reports |
| *r.timeout* | # minutes before R Script times out |
| *exe.classifier* | Classifier executable command |
| *exe.classifierParams* | Optional classifier parameters, excluding parameters generated by BioLockJ (input files, output files, numThreads, etc. ) |
| *exe.rScript* | Executable RScript command |
| *exe.java* | Executable java command |
| *exe.python* | Executable python command |
| *exe.gzip* | Executable gzip command |
| *exe.awk* | Executable awk command |
| *exe.bowtie* | Executable bowtie2 command |
| *exe.bowtieParams* | Optional bowtie2 parameters |
| *exe.pear* | Executable pear command |
| *exe.pearParams* | Optional pear parameters |
| *exe.samtools* | Executable samtools command |
| *exe.vsearch* | Executable vsearch command |
| *exe.vsearchParams* | Optional vsearch parameters |
| *rdp.minThresholdScore* | Required RDP minimum threshold score for valid OTUs |
| *qiime.alphaDiversityMetrics* | Options listed online: [scikit-bio.org](scikit-bio.org/docs/latest/generated/skbio.diversity.alpha.html) |
| *qiime.removeChimeras* | Options: Y/N.  If Y, remove chimeras after open or de novo OTU picking using *exe.vsearch* |
| *kraken.db* | Path to Kraken database |
| *slimm.db* | Path to SLIMM database |
| *slimm.refGenomeIndex* | Path the bowtie2 reference genome index |