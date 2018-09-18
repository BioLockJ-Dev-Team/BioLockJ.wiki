**[biolockj.module.implicit.parser.r16s](https://msioda.github.io/BioLockJ/docs/biolockj/module/implicit/parser/r16s/package-summary.html)** is a sub package of [[module.implicit.parser]].<br><br>Package modules extend [ParserModuleImpl](https://msioda.github.io/BioLockJ/docs/biolockj/module/implicit/parser/ParserModuleImpl.html) to  generate OTU tables from 16S classifier output.<br>Implicit modules are ignored if included in the Config file unless *project.allowImplicitModules*=Y.<br><br>

| Module | Config | Description | 
| :--- | :--- | :--- | 
| [RdpParser](https://msioda.github.io/BioLockJ/docs/biolockj/module/implicit/parser/r16s/RdpParser.html) | *rdp.minThresholdScore* | Build OTU tables from [RDP](http://rdp.cme.msu.edu/classifier/classifier.jsp) reports. | 
| [QiimeParser](https://msioda.github.io/BioLockJ/docs/biolockj/module/implicit/parser/r16s/QiimeParser.html) | N/A | Build OTU tables from [QIIME](http://qiime.org) summarize_taxa.py otu_table text file reports. | 
