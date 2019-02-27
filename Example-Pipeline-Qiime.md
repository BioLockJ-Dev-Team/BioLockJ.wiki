
### Typical QIIME Pipeline
*  The following pipeline is generated from the Config file: [chinaQiimeClosedPaired.properties]( https://github.com/msioda/BioLockJ/blob/master/resources/config/china/r16s/chinaQiimeClosedPaired.properties?raw=true).
*  Only 6 BioModules are listed in the Config file
*  The pipeline executes 15 BioModules at runtime after 6 implicit and 3 dependent modules are added by the system.

1. [ImportMetadata](https://msioda.github.io/BioLockJ/docs/biolockj/module/implicit/ImportMetadata.html) is a prerequisite implicit module that is always run as the 1st module.
1. [RegisterNumReads](https://msioda.github.io/BioLockJ/docs/biolockj/module/implicit/RegisterNumReads.html) counts the number of reads per sample and stores the total in the metadata file in a field named Num_Reads.
1. [PearMergeReads](https://msioda.github.io/BioLockJ/docs/biolockj/module/seq/PearMergeReads.html) is a prerequisite module added when *input.dirs* contains paired sequence files since QIIME only accepts forward reads.
1. [AwkFastaConverter](https://msioda.github.io/BioLockJ/docs/biolockj/module/seq/AwkFastaConverter.html) is a prerequisite module added when *input.dirs* contains fastq sequence files since QIIME only accepts fasta format.
1. [BuildQiimeMapping](https://msioda.github.io/BioLockJ/docs/biolockj/module/implicit/qiime/BuildQiimeMapping.html) is an implicit module added to all QIIME pipelines to convert the metadata file into a [QIIME mapping file](http://qiime.org/documentation/file_formats.html#mapping-file-overview).
1. Select 1 OTU picking module [ [QiimeClosedRefClassifier](https://msioda.github.io/BioLockJ/docs/biolockj/module/classifier/r16s/QiimeClosedRefClassifier.html) / [QiimeDeNovoClassifier](https://msioda.github.io/BioLockJ/docs/biolockj/module/classifier/r16s/QiimeDeNovoClassifier.html) / [QiimeOpenRefClassifier](https://msioda.github.io/BioLockJ/docs/biolockj/module/classifier/r16s/QiimeOpenRefClassifier.html) ]
    * Each runs [add_qiime_labels.py](http://qiime.org/scripts/add_qiime_labels.html) to create the required multiplexed input file before calling the OTU picking script.
    * Each outputs 1+ otu_table.biom files.
1.  [MergeQiimeOtuTables](https://msioda.github.io/BioLockJ/docs/biolockj/module/implicit/qiime/MergeOtuTables.html) is a post-requisite module after [QiimeClosedRefClassifier](https://msioda.github.io/BioLockJ/docs/biolockj/module/classifier/r16s/QiimeClosedRefClassifier.html) (if selected) used to combine batched output into a single otu_table.biom file.
    * Cannot be run after other OTU picking modules.
    * Only necessary if #samples > script.batchSize. 
1. [QiimeClassifier](https://msioda.github.io/BioLockJ/docs/biolockj/module/implicit/qiime/QiimeClassifier.html) is an implicit post-requisite module that runs after the OTU-picking module to produce taxonomy-level OTU reports.
1. [QiimeParser](https://msioda.github.io/BioLockJ/docs/biolockj/module/implicit/parser/r16s/QiimeParser.html) is a post-requisite module that runs after the classifier to create OTU abundance tables from the taxonomy-level reports.
1. [Normalizer](https://msioda.github.io/BioLockJ/docs/biolockj/module/report/Normalizer.html) log-normalizes the OTU abundance tables.
1. [AddMetadataToOtuTables](https://msioda.github.io/BioLockJ/docs/biolockj/module/report/AddMetadataToOtuTables.html) is a pre-requisite module that runs before the 1st R module.
1. [CalculateStats](https://msioda.github.io/BioLockJ/docs/biolockj/module/r/CalculateStats.html) is a pre-requisite module that runs before any other R module.
1. [BuildMdsPlots](https://msioda.github.io/BioLockJ/docs/biolockj/module/r/BuildMdsPlots.html) generates PCOA analysis and plots the top MDS axis.
1. [BuildPvalHistograms](https://msioda.github.io/BioLockJ/docs/biolockj/module/r/BuildPvalHistograms.html) plots p-value histograms to identify significant metadata fields.
1. [BuildOtuPlots](https://msioda.github.io/BioLockJ/docs/biolockj/module/r/BuildOtuPlots.html) generates box plots and scatterplots to identify significant OTU-metadata correlations.
