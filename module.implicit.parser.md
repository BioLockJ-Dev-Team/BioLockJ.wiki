**[biolockj.module.implicit.parser](https://msioda.github.io/BioLockJ/docs/biolockj/module/implicit/parser/package-summary.html)** modules parse classifier output to generate OTU tables.<br>Implicit modules are ignored if included in the Config file unless *project.allowImplicitModules*=Y.<br><br>There are 2 sub-packages of parser modules:<br>
1. [[module.implicit.parser.r16s]] modules parse [[module.classifier.r16s]] reports.
1. [[module.implicit.parser.wgs]] modules parse [[module.classifier.wgs]] reports.

| Module | Config | Description | 
| :--- | :--- | :--- | 
| [ParserModuleImpl](https://msioda.github.io/BioLockJ/docs/biolockj/module/implicit/parser/ParserModuleImpl.html)  | *report.logBase*<br> *report.minOtuCount*<br> *report.minOtuThreshold*<br> *report.numHits*<br> *report.taxonomyLevels* | Abstract implementation of [ParserModule](https://msioda.github.io/BioLockJ/docs/biolockj/module/implicit/parser/ParserModule.html) that the other modules extend to inherit standard functionality.<br>  Abstract modules cannot be added to a pipeline, but the r16s & WGS sub-packages contain modules that inherit standard parser functionality from this class. | 
