**[biolockj.module.implicit.parser.wgs](https://msioda.github.io/BioLockJ/docs/biolockj/module/implicit/parser/wgs/package-summary.html)** is a sub package of [[module.implicit.parser]].<br><br>Package modules extend [ParserModuleImpl](https://msioda.github.io/BioLockJ/docs/biolockj/module/implicit/parser/ParserModuleImpl.html) to  generate OTU tables from WGS classifier output.<br>Implicit modules are ignored if included in the Config file unless *project.allowImplicitModules*=Y.<br>

| Module | Config | Description | 
| :--- | :--- | :--- | 
| [Humann2Parser](https://msioda.github.io/BioLockJ/docs/biolockj/module/implicit/parser/wgs/Humann2Parser.html) | N/A | Build OTU tables from [HumanN2](https://bitbucket.org/biobakery/humann2) output. | 
| [KrakenParser](https://msioda.github.io/BioLockJ/docs/biolockj/module/implicit/parser/wgs/KrakenParser.html) | N/A | Build OTU tables from [KRAKEN](http://ccb.jhu.edu/software/kraken/) mpa-format reports. | 
| [Kraken2Parser](https://msioda.github.io/BioLockJ/docs/biolockj/module/implicit/parser/wgs/Kraken2Parser.html) | N/A | Build OTU tables from [KRAKEN 2](https://ccb.jhu.edu/software/kraken2/) mpa-format reports. | 
| [MetaphlanParser](https://msioda.github.io/BioLockJ/docs/biolockj/module/implicit/parser/wgs/MetaphlanParser.html) |  N/A | Build OTU tables from [MetaPhlAn](http://bitbucket.org/biobakery/metaphlan2) reports.  | 
| [SlimmParser](https://msioda.github.io/BioLockJ/docs/biolockj/module/implicit/parser/wgs/SlimmParser.html) | N/A | Build OTU tables from [SLIMM](http://github.com/seqan/slimm/wiki) reports. |
