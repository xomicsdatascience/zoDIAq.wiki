# Quantification Methods in zoDIAq

## General values
* The ‘ionCount’ column in `zodiaq id` output is the basis of all quantification. It is summarizing the intensity of peaks that had an m/z value greater than the precursor m/z. This selective choosing of peaks makes each selected peak less likely to be a shared m/z value with another PSM match. It is possible this filtering will result in an ionCount of 0.
* peptide quantification output (`commonPeptides.csv`) just inserts the ionCount for each peptide in each sample all in one graph. A '0' generally indicates that peptide was not found in a given sample.
* protein quantification output (`commonProteins.csv`) has 2 methods of calculation possible. In both methods, the first step is looping through all possible proteins and extracting all peptides connected to that protein from the commonPeptides.csv file.
  * Old way, "sum" method summary: Filter only to peptides that are found in all samples. Sum these values for each sample.
  * New way, "maxlfq" method summary: Each sample's peptides are compared to every other sample's peptides. If 2 samples have matching peptides (at least 2 by default, but can be set to 1), they are considered a "match," and contribute to the calculation of quantification for that protein.

It is generally advised one read [the original maxLFQ paper](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4159666/) to grasp the purpose and process of this calculation. For reader comprehension, the first step of this process as implemented is zodiaq is as follows.

For each protein, a table of samples (index) and peptides (columns) is generated, comprising only of peptides related to the protein. Two vectors, `A` and `B`, are created from this table. These vectors have the following basic structure.

Vector `A`: a 'number of samples' X 'number of samples' matrix. In the below diagram, assume there are therefore 5 samples. The diagonal (1) indicates how many other samples matched to this sample (minimum 0). All other values (2) have either a -1 (indicating a match between samples indicated by the indices) or 0 (no match between the samples).

![Screenshot 2023-12-12 at 5 35 23 PM](https://github.com/xomicsdatascience/zoDIAq/assets/11773171/18e9ea41-7c74-40d8-9bd6-40302b1f173d)

Vector `B`: a 'number of samples' 1D array. This array comprises the cumulative difference between matching samples. Specifically, when comparing samples that match, the difference between the ionCount value of each peptide is calculated (sample0-sample1 for peptideA, for instance). The median of all peptide differences is considered the true "difference" between the samples. The difference is then added to the first sample and subtracted from the second. If the second is larger than the first, this would switch the signs naturally. This is done for every matching sample.

These are the first variables calculated in the maxLFQ implementation. This demonstrates how each sample's quantification is impacted by how frequently they identified peptides also found in other samples for any given protein.

![Screenshot 2023-12-12 at 5 35 32 PM](https://github.com/xomicsdatascience/zoDIAq/assets/11773171/b177c2ba-437d-4dd1-8070-9f7fc6f3280b)

_**What does it mean when a protein has a 0 quantification in the maxlfq calculation method?**_ It means that none/too few of the peptides for a given protein found in the sample were also found in another sample. This lack of “matches” indicated that the sample could not contribute to calculating the quantity of that protein.

It is also possible that the protein was not originally identified when calculating the protein FDR scoring earlier, at which point the sample is automatically excluded from the calculations.

_**What does it mean when a protein has ALL 0 quantifications in the maxlfq calculation method?**_ This suggests that none of the samples had sufficient matches with any other sample to contribute to a calculation. It is possible to have all 0’s – it is NOT possible to have only 1 sample have a value and all the others don’t. So while the protein was identified in at least one of the samples, it was not found in significant enough abundance to be quantified. Some scenarios where you would expect all 0’s to be guaranteed to occur:
1. The protein was only found in one sample. Because we require these calculations to be made only for samples in which a given protein was found, it is impossible to compare this sample to any other sample, and therefore no quantification calculations can be made.
2. The protein was identified by a single unique peptide. In the maxLFQ method, we require by default at least 2 peptide matches between samples to do any quantification calculations. If only one peptide exists, these calculations would not be run, and you would see all 0’s.

These are situations in which you would definitely get all 0’s, but it’s likely you will see a mixture of these among the all-zero proteins. Not enough samples identified the protein, and the protein didn’t have many peptides for identifying it, making accurate quantification across samples unlikely if not impossible.

You can change the required number of matching peptides to 1 by adding ‘-min 1’ to the end of the command line. Two is generally required to improve accuracy, but one is possible.

_**What does it mean when a protein has ALL 0 quantifications in the sum calculation method?**_ Note that in the sum method output it is also possible to get all 0’s. This indicates that there were no peptides found in all samples for a given protein. This method has no mixing and matching – either every sample has a quantification for the protein, or none of them do.