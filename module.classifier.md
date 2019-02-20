**[biolockj.module.classifier](https://msioda.github.io/BioLockJ/docs/biolockj/module/classifier/package-summary.html)** modules categorize micbrobial samples into Operational Taxonomic Units (OTUs) either by reference or with clustering algorithms.<br><br>  This package contains 3 sub-packages:<br>

1. [[module.classifier.r16s]] contains the RDP classifier.
1. [[module.classifier.r16s.qiime]] contains multiple QIIME classifier modules.
1. [[module.classifier.wgs]] contains whole genome sequence classifiers.

| Module | Config | Description | 
| :--- | :--- | :--- |
| [ClassifierModuleImpl](https://msioda.github.io/BioLockJ/docs/biolockj/module/classifier/ClassifierModuleImpl.html)  | *exe.classifier*<br> *exe.classifierParams* | Abstract implementation of the [ClassifierModule](https://msioda.github.io/BioLockJ/docs/biolockj/module/classifier/ClassifierModule.html) interface that the other classifier modules extend to inherit standard functionality.<br>  Abstract modules cannot be included in the pipeline run order. | 
