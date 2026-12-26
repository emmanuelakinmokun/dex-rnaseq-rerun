# Reproducing a dexamethasone RNA-seq result in Python

A partial reproduction of Himes et al. (2014), *PLOS ONE*: "RNA-Seq transcriptome profiling identifies CRISPLD2 as a glucocorticoid responsive gene that modulates cytokine function in airway smooth muscle cells".

## Question
Which genes in human airway smooth muscle cells change expression when treated with the steroid dexamethasone?

## Data
From GEO, accession [GSE52778](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE52778):

- `GSE52778_raw_counts_GRCh38.p13_NCBI.tsv.gz` (NCBI-generated raw counts)
- `Human.GRCh38.p13.annot.tsv.gz` (gene annotation)

I used 8 of the 16 samples: untreated and dexamethasone-treated cells from 4 donors. Sample labels are in `samples.csv`.

## Methods
1. Removed genes with fewer than 10 reads in total across the 8 samples.
2. Checked total read counts and ran PCA on log2(count + 1) values.
3. Ran differential expression with PyDESeq2, using the design `~donor + treatment` so that each donor is compared with themselves.
4. Removed genes with no adjusted p-value.
5. Made a volcano plot, highlighting genes with adjusted p < 0.05 and an absolute log2 fold change above 1.

## Results
*CRISPLD2* expression increased with dexamethasone, matching the direction and approximate size of the published result.

| CRISPLD2 (dex vs untreated) | This analysis | Authors' GEO file |
| --- | --- | --- |
| log2 fold change | 2.63 | 2.70 |
| Approximate fold increase | 6.2 | 6.5 |
| Significant | Yes | Yes |

The most significant genes included *SPARCL1*, *SAMHD1*, *MAOA*, *GPX3* and *DUSP1*.

### PCA
![PCA plot](pca.png)

In the PCA, treated and untreated samples separated mainly along the second component, with substantial variation between donors. This supports including donor in the model.

### Volcano plot
![Volcano plot](volcano.png)

1177 genes passed both cut-offs.

## Differences from the paper
The authors used Cufflinks-based tools. I used PyDESeq2 on NCBI-generated counts. These differ in read processing and statistical modelling, so exact values are not expected to match.

## Limitations
- Only 4 donors, so there is limited statistical information. PyDESeq2 also warned about low residual degrees of freedom.
- One dose and time point, in cultured cells.
- I compared only *CRISPLD2* with the authors' results, not the full gene list.
- I did not align raw reads or reproduce the laboratory experiments.
- The PCA was not corrected for differences in sequencing depth.

## How to run
1. Download the two data files into this folder.
2. Install the packages:
   ```
   pip install pandas numpy pydeseq2 scikit-learn matplotlib ipykernel
   ```
3. Run the cells in `eda.ipynb` from top to bottom.