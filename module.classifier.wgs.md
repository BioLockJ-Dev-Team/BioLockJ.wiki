**[biolockj.module.classifier.wgs](https://msioda.github.io/BioLockJ/docs/biolockj/module/classifier/wgs/package-summary.html)** is a sub-package of [[module.classifier]].<br><br>Package modules categorize whole genome sequence micbrobial samples into Operational Taxonomic Units (OTUs) either by reference or with clustering algorithms.<br>

| Module | Config | Description | 
| :--- | :--- | :--- |
| [KrakenClassifier](https://msioda.github.io/BioLockJ/docs/biolockj/module/classifier/wgs/KrakenClassifier.html) | *kraken.db* | Classify WGS samples with [KRAKEN](http://ccb.jhu.edu/software/kraken/). | 
| [Kraken2Classifier](https://msioda.github.io/BioLockJ/docs/biolockj/module/classifier/wgs/KrakenClassifier.html) | *kraken2.db* | Classify WGS samples with [KRAKEN 2](https://ccb.jhu.edu/software/kraken2/). | 
| [MetaphlanClassifier](https://msioda.github.io/BioLockJ/docs/biolockj/module/classifier/wgs/MetaphlanClassifier.html) | *exe.python* | Classify WGS samples with [MetaPhlAn](http://bitbucket.org/biobakery/metaphlan2).  | 
| [SlimmClassifier](https://msioda.github.io/BioLockJ/docs/biolockj/module/classifier/wgs/SlimmClassifier.html) | *exe.bowtie*<br> *exe.bowtieParams*<br> *exe.samtools*<br> *slimm.db*<br> *slimm.refGenomeIndex*  | Classify WGS samples with [SLIMM](http://github.com/seqan/slimm/wiki). | 
