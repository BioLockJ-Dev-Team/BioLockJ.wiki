### User Guide<br>
[[Getting Started]]<br>
[[Dependencies]]<br>
[[Installation]]<br>
[[Configuration]]<br>
[[Commands]]<br>
[[Example Pipeline]]<br>
[[Failure Recovery]]<br>
[[Building Modules]]<br>
[API](https://msioda.github.io/BioLockJ/docs)<br>
[[FAQ]]<br>

### Available BioModules

**[Sequence Processing Modules](../wiki/module.seq)**<br>
[AwkFastaConverter](../wiki/module.seq#AwkFastaConverter)<br>
[Gunzipper](../wiki/module.seq#Gunzipper)<br>
[KneadDataSanitizer](../wiki/module.seq#KneadDataSanitizer)<br>
[Multiplexer](../wiki/module.seq#Multiplexer)<br>
[PearMergeReads](../wiki/module.seq#PearMergeReads)<br>
[RarefySeqs](../wiki/module.seq#RarefySeqs)<br>
[SeqFileValidator](../wiki/module.seq#SeqFileValidator)<br>
[TrimPrimers](../wiki/module.seq#TrimPrimers)<br>

**[Classifier Modules](../wiki/module.classifier)**<br>
**[*for whole genome sequences*](../wiki/module.classifier.wgs)**<br>
[Humann2Classifier](../wiki/module.classifier.wgs#Humann2Classifier)<br>
[KrakenClassifier](../wiki/module.classifier.wgs#KrakenClassifier)<br>
[Kraken2Classifier](../wiki/module.classifier.wgs#Kraken2Classifier)<br>
[MetaphlanClassifier](../wiki/module.classifier.wgs#MetaphlanClassifier)<br>
**[*for 16S sequences*](../wiki/module.classifier.r16s)**<br>
[QiimeClosedRefClassifier](../wiki/module.classifier.r16s#QiimeClosedRefClassifier)<br>
[QiimeDeNovoClassifier](../wiki/module.classifier.r16s#QiimeDeNovoClassifier)<br>
[QiimeOpenRefClassifier](../wiki/module.classifier.r16s#QiimeOpenRefClassifier)<br>
[RdpClassifier](../wiki/module.classifier.r16s#RdpClassifier)<br>

**[Report Modules](../wiki/module.report)**<br>
**[*general*](module.report)**<br>
[Email](../wiki/module.report#Email)<br>
[JsonReport](module.report#JsonReport)<br>
**[*for otu tables*](module.report.otu)**<br>
[CompileOtuCounts](../wiki/module.report.otu#CompileOtuCounts)<br>
[RarefyOtuCounts](../wiki/module.report.otu#RarefyOtuCounts)<br>
[RemoveLowOtuCounts](../wiki/module.report.otu#RemoveLowOtuCounts)<br>
[RemoveScarceOtuCounts](../wiki/module.report.otu#RemoveScarceOtuCounts)<br>
[Gunzipper](../wiki/module.report.otu#Gunzipper)<br>
**[*for taxa tables*](module.report.taxa)**<br>
[AddMetadataToOtuTables](module.report.taxa#AddMetadataToOtuTables)<br>
[BuildTaxaTables](module.report.taxa#BuildTaxaTables)<br>
[LogTransformTaxaTables](module.report.taxa#LogTransformTaxaTables)<br>
[NormalizeTaxaTables](module.report.taxa#NormalizeTaxaTables)<br>
**[*for pathway tables*](module.report.humann2)**<br>
[AddMetadataToPathwayTables](module.report.humann2#AddMetadataToPathwayTables)<br>
[RemoveLowPathwayCounts](module.report.humann2#RemoveLowPathwayCounts)<br>
[RemoveScarcePathwayCounts](module.report.humann2#RemoveScarcePathwayCounts)<br>
**[*for statistics and visualization*](module.report.r)**<br>
[R_CalculateStats](module.report.r#R_CalculateStats)<br>
[R_PlotEffectSize](module.report.r#R_PlotEffectSize)<br>
[R_PlotMds](module.report.r#R_PlotMds)<br>
[R_PlotOtus](module.report.r#R_PlotOtus)<br>
[R_PlotPvalHistograms](module.report.r#R_PlotPvalHistograms)<br>



[[module.implicit]]<br>
[[module.implicit.parser]]<br>
[[module.implicit.parser.r16s]]<br>
[[module.implicit.parser.wgs]]<br>
[[module.implicit.qiime]]<br>
