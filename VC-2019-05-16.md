# Project setup

*  Who's who
* Communication channel (Slack)
* Working hours and timezone difference
* Weekly call. Activity report sent beforhand, and minutes / plan for the next week shared right after
* Compute infrastructure. We have access to a big farm and we can run stuff like alignments etc (but it's still expensive !). Otherwise, Google's guidelines are to set up our own (e.g. Google Colab etc).
* GitHub set up, with "Projects", "Issues", etc to record and track the work

# Project

## Alignment

* Recomputing alignments is going to be computationally expensive. Can instead use information from the Compara database
* MP explained we have annotated all the genes with gene-family information (using HMMs). Genes that are in the same family are homologous. Genes that are in different families are not homologous
8 MP will provide the file

## Gene-trees

* MP can also provide all the trees in a single file (that can be read with the ETE3 library)
* Discussion about biases in the analysis: if we use trees, the model will be biased by the errors of the gene-tree reconstruction.
* Using the raw data (sequences, coordinates, etc) as inputs, we are not subject to those biases, but we don't have access to variables / features that come from high-level analyses such as the gene-trees

## Species-tree

* Is there a species-tree to use ?
* Yes, MP can provide it. But it only gives information between species. 
Won't give power to discriminate between genes


## Negative data

* Will that be available ?
* Basically, any pair of genes that are not orthologous can be considered negative data. That would be the vast majority of the possible pairs of genes
* Can use the HMM classification that MP will provide
* We refined this idea and what the model could predict as genes are either orthologous, or homologous, or not homologous.


## Size of the dataset

* Ensembl has ~200 species and several millions of sequences. May need to restrict to a subset of species

## Gene orientation

* How to consider genes that are in different orientations ?
* Add their "strand" information to the model. What matters is the relative orientation of genes