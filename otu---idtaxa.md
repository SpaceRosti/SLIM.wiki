This module use the assignment function of the Idtaxa tool, using a training set for classification.

### Module Interactions

### Main inputs

* Reference sequences: A FASTA file containing all the reference sequences for the OTU that you want to annotate. Each OTU in the table must have a corresponding sequence in the FASTA file.

* Input OTU table: a tsv file where lines are OTU and columns samples. The first line contain the sample names. The first column contain the OTU id.

* Training set:  The result of the training phase in the IDTAXA algorithm. You can train your own with the DECIPHER package following this tutorial: http://www2.decipher.codes/Documentation/Documentation-ClassifySequences.html
or you can download pre-trained training set here : http://www2.decipher.codes/Downloads.html

* Assigned sequences: A tsv file containing the OTU table followed by 2 fields.

### Options
* Threshold: Numeric specifying the confidence at which to truncate the output taxonomic classifications. Lower values of threshold will classify deeper into the taxonomic tree at the expense of accuracy, and vise-versa for higher values of threshold.

## References

* DECIPHER home page : http://www2.decipher.codes/index.html
