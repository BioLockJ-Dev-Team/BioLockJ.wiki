**[biolockj.module.report.taxa](https://msioda.github.io/BioLockJ/docs/biolockj/module/report/package-summary.html)** modules process [ParserModule](https://msioda.github.io/BioLockJ/docs/biolockj/module/implicit/parser/ParserModule.html) output, merges the OTU tables with the metadata, and can generate various reports and notifications.

| Module | Config | Description | 
| :--- | :--- | :--- | 
| [AddMetadataToOtuTables](https://msioda.github.io/BioLockJ/docs/biolockj/module/report/AddMetadataToOtuTables.html) | *metadata.columnDelim*<br> *metadata.commentChar*<br> *metadata.filePath*<br> *metadata.nullValue*<br> *report.taxonomyLevels* | Map metadata onto OTU tables using sample ID. | 
| [BuildTaxaTables](https://msioda.github.io/BioLockJ/docs/biolockj/module/report/taxa/BuildTaxaTables.html) | *N/A* | TODO. | 
| [LogTransformTaxaTables](https://msioda.github.io/BioLockJ/docs/biolockj/module/report/taxa/LogTransformTaxaTables.html) | *report.logBase* | Log-transform the raw OTU counts on Log10 or Log-e scales. | 
| [NormalizeTaxaTables](https://msioda.github.io/BioLockJ/docs/biolockj/module/report/Normalizer.html) | *report.logBase*<br> *report.taxonomyLevels* | Normalize OTU tables. | 
