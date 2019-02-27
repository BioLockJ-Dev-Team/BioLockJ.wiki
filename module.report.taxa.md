Modules in the **[biolockj.module.report.taxa](https://msioda.github.io/BioLockJ/docs/biolockj/module/report/package-summary.html)** package process [ParserModule](https://msioda.github.io/BioLockJ/docs/biolockj/module/implicit/parser/ParserModule.html) output to produce or process taxa tables.

---

#### AddMetadataToOtuTables
`#BioModule biolockj.module.report.taxa.AddMetadataToOtuTables`

[**Description:**](https://msioda.github.io/BioLockJ/docs/biolockj/module/report/taxa/AddMetadataToOtuTables.html "view javadoc")  Map metadata onto taxa tables using sample ID.

[**Options:**](../wiki/Configuration#metadata "view option descriptions")

   - *metadata.columnDelim* 
   - *metadata.commentChar*
   - *metadata.filePath*
   - *metadata.nullValue*
   - *[report](../wiki/Configuration#report "view option descriptions").taxonomyLevels*

---

#### BuildTaxaTables
`#BioModule biolockj.module.report.taxa.BuildTaxaTables`

[**Description:**](https://msioda.github.io/BioLockJ/docs/biolockj/module/report/taxa/BuildTaxaTables.html "view javadoc")  Process [ParserModule](https://msioda.github.io/BioLockJ/docs/biolockj/module/implicit/parser/ParserModule.html) output to produce taxa tables.

[**Options:**](../wiki/Configuration#report "view option descriptions") 

  - *report.taxonomyLevels*

---

#### LogTransformTaxaTables
`#BioModule biolockj.module.report.taxa.LogTransformTaxaTables`

[**Description:**](https://msioda.github.io/BioLockJ/docs/biolockj/module/report/taxa/LogTransformTaxaTables.html "view javadoc")  Log-transform the raw taxa counts on Log10 or Log-e scales.

[**Options:**](../wiki/Configuration#report "view option descriptions")

   - *report.logBase* 

---

#### NormalizeTaxaTables
`#BioModule biolockj.module.report.taxa.NormalizeTaxaTables`

[**Description:**](https://msioda.github.io/BioLockJ/docs/biolockj/module/report/taxa/NormalizeTaxaTables.html "view javadoc")  Normalize taxa tables

[**Options:**](../wiki/Configuration#report "view option descriptions")

   - *report.logBase* 

---
