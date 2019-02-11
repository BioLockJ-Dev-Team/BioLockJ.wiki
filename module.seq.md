**[biolockj.module.seq](https://msioda.github.io/BioLockJ/docs/biolockj/module/seq/package-summary.html)**  modules prepare sequence data or metadata prior to classification.<br>If included, seq modules must be ordered to run before modules from any of the other packages.

| Module | Config | Description | 
| :--- | :--- | :--- | 
| [AwkFastaConverter](https://msioda.github.io/BioLockJ/docs/biolockj/module/seq/AwkFastaConverter.html) | *exe.awk*<br> *exe.gzip* | Convert fastq files into fasta format (required by [QIIME](http://qiime.org)). | 
| [Gunzipper](https://msioda.github.io/BioLockJ/docs/biolockj/module/seq/Gunzipper.html) | *exe.gzip* | Decompress gzipped files. | 
| [Multiplexer](https://msioda.github.io/BioLockJ/docs/biolockj/module/seq/Multiplexer.html) | *metadata.barcodeColumn* <br> *metadata.filePath* | Multiplex samples into a single file, or two files (one with forward reads, one with reverse reads) if multiplexing paired reads.<br>  BioLockJ modules require demultiplexed data, so if included, this must be the last module in the pipeline other than [[module.report]] modules. | 
| [PearMergeReads](https://msioda.github.io/BioLockJ/docs/biolockj/module/seq/PearMergeReads.html) | *exe.pear*<br> *exe.pearParams*<br> | Merge paired reads (required for [RDP](http://rdp.cme.msu.edu/classifier/classifier.jsp) & [QIIME](http://qiime.org)). | 
| [RarefySeqs](https://msioda.github.io/BioLockJ/docs/biolockj/module/seq/Rarefier.html) | *rarefySeqs.max*<br> *rarefySeqs.min*  | Randomly select samples to reduce all samples to the configured maximum.<br> Samples with less than the minimum number of reads are discarded. | 
| [SeqFileValidator](https://msioda.github.io/BioLockJ/docs/biolockj/module/seq/SeqFileValidator.html) | *input.seqMaxLen*<br> *input.seqMinLen* | This BioModule validates fasta/fastq file formats are valid and enforces min/max read lengths. | 
| [TrimPrimers](https://msioda.github.io/BioLockJ/docs/biolockj/module/seq/TrimPrimers.html) |  *trimPrimers.filePath* <br>*trimPrimers.requirePrimer* | Remove primers from reads, option to discard reads unless primers are attached to both forward and reverse reads. | 
