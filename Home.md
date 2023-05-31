# Welcome to the `bngal` wiki!

## What is `bngal`?

**B**iological **N**etwork **G**raph **A**nalysis and **L**earning (`bngal`) is a package primarily written in R to create high-quality, complex correlation networks from biological data.

`bngal` can create correlation networks at each level of taxonomic classification (phylum to ASV) from a taxonomic count table to visualize complex co-occurrence substructures in the data via [edge betweenness clustering](https://igraph.org/r/doc/cluster_edge_betweenness.html). Numeric variables from a corresponding metadata table can be optionally included to explore environmental-taxonomic correlations. "Subcommunity networks" can also be created in parallel to explore different correlation patterns within a dataset in addition to a global comparison. For example, one may want to examine separate networks for the human skin, oral, and gut microbiomes from the same dataset, while also examining microbial co-occurrence patterns across the entire body. Another may want to do the same thing for subsurface environments that span distinct geological contexts. As such, microbial ecologists from a wide range of backgrounds may be interested in applying `bngal` to model microbial niche space in the habitats they study with network analysis!

## Installation

Although `bngal` is released as a standalone R package and can be interactively used in an IDE such as RStudio, I strongly recommend running the [command-line utility](https://github.com/mselensky/bngal-cli) wrapper (`bngal-cli`) to simplify its use, especially for first-time users. `bngal-cli` currently only works on MacOS and Linux, but Windows support will be included in a future release.

You can quickly install both the `bngal` R package and its command-line utility wrapper via the following instructions:

### Command line utility (recommended)

1. `bngal-cli` requires Anaconda to successfully install. [Install the appropriate Anaconda version](https://www.anaconda.com/products/distribution) for your operating system if you don't have it already.
2. Clone the `bngal-cli` GitHub repository into your directory of choice (`my-directory`) and run the setup script in a bash or zsh shell session. This will install the `bngal` R package within a new conda environment called "bngal":

```
cd my-directory
git clone https://github.com/mselensky/bngal-cli
cd bngal-cli
bash bngal-setup.sh
```

And that's it! Sit tight and grab a coffee while `bngal-cli` installs. It may take a few minutes.

Once you successfully install and activate the `bngal` environment, you can remove the `bngal-cli` folder. When the `bngal` environment is active, you will have access to two `bngal` functions:

Function | Application
:--- | :---
`bngal-build-nets` | Build network model(s) according to defined cutoffs
`bngal-summarize-nets` | Summarize and visualize network statistics from `bngal-build-nets`

### R package only

If you only want to use the `bngal` R package interactively, you can install it and its dependencies within an active R session via:
```
source("https://raw.githubusercontent.com/mselensky/bngal-cli/main/R/install-R-pkgs.R")
```
Please refer to the internal documentation when using the standalone R package.

## Example use case 1: global network

### Step 1: `bngal-build-nets`

The first step in the `bngal` pipeline, `bngal-build-nets`, creates co-occurrence networks a specified level of taxonomic classification (phylum-ASV) and exports the output data for downstream processing. ***Critically, the first column of the ASV/OTU table must be named "sample-id", while the remaining columns are taxonomic IDs. One of the metadata file's columns must also be named "sample-id"*** _(position does not matter)_. Both files must be in CSV format and contain unique "sample-id" values. 

If you use [qiime2](https://qiime2.org/) to process your sequencing data like many microbial ecologists do, I recommend using the read_qza() function from the [qiime2R](https://github.com/jbisanz/qiime2R) package to import a [collapsed ASV-level table](https://docs.qiime2.org/2022.2/plugins/available/taxa/collapse/) into R and export it as a CSV file for use in `bngal`:
```
# import ASV table from qiime2
library(tidyverse)
library(qiime2R)
read_qza("collapsed-table-l7.qza") %>%
  .[["data"]] %>%
  t() %>%
  as.data.frame() %>%
  write_csv("example-asv-table.csv")
``` 

There are only three required options for `bngal-build-nets`: `--asv-table`, a *rarefied* ASV/OTU table, `--metadata`, sample metadata corresponding to `asv-table`, and `--output`, a directory path that must exist. By default, `bngal` will only create networks from pairwise associations that have at least 5 observations across the dataset and have an absolute correlation coefficient of at least 0.6 (_p_ <= 0.05). `bngal` also assumes by defaults that co-occurrences will be analyzed at the ASV level from an ASV-level taxonomic count table, but users may tweak this and many other parameters to their liking - see the [`bngal-build-nets` Wiki page](https://github.com/mselensky/bngal/wiki/bngal-command-details#bngal-build-nets) for more details.

The simplest use case is to create a global network of the entire input ASV table without including any metadata variables. By default, the "observational threshold", or number of unique observations required per pairwise relationship to be included in the network, is set to `5`. Building such a network looks like: 

```
conda activate bngal

cd data-directory
OUT_DR=`pwd`/all-communities
mkdir -p $OUT_DR

bngal-build-nets \
  --asv_table="example-asv-table.csv" \
  --metadata="example-metadata.csv" \
  --output=$OUT_DR
```
The above command results in several [output subfolders](https://github.com/mselensky/bngal/wiki/Output-subfolders#bngal-cli-output-subfolders). The subfolder `network-plots` contains publication-ready network visualizations with nodes colored by phylum and edge between cluster (EBC) in the `network-plots/pdfs` subfolder:

Nodes colored by phylum:

<img width="867" alt="Screen Shot 2023-05-31 at 1 52 10 PM" src="https://github.com/mselensky/bngal/assets/48727421/dea812c1-2ab4-433c-bb71-ed415c8d44bf">

Nodes colored by EBC:

<img width="901" alt="Screen Shot 2023-05-31 at 1 51 50 PM" src="https://github.com/mselensky/bngal/assets/48727421/84ca8c52-f426-456d-9f4c-2fae36513760">

Nodes can also be colored by "functional groupings" from a [curated list](https://github.com/mselensky/bngal/blob/main/data/16S_families.csv) of family-level functions defined in the literature. _Note: be very careful with any conclusions you might draw from this! Remember that phylogeny != function._ Functional categories are based on the nearest cultured relative. When multiple major biogeochemical functions are represented within a given family, the grouping is marked as "multiple". Refer to [this key](https://github.com/mselensky/bngal/blob/main/data/groupings.csv) for Grouping legend names. This feature is only available at the taxonomic level of "family" or below:

<img width="914" alt="Screen Shot 2023-05-31 at 1 52 39 PM" src="https://github.com/mselensky/bngal/assets/48727421/aaf660d2-722c-48d7-a89e-2757319d4ef1">

To facilitate network structure exploration, `network-plots/html` contains the same plots as interactive HTML figures that users can manually manipulate and re-save as PDFs:

<img width="982" alt="Screen Shot 2023-05-31 at 1 53 24 PM" src="https://github.com/mselensky/bngal/assets/48727421/d671dc49-7acb-4219-9619-a7151a135a4c">

The `pairwise-summaries` output subfolder contains a list of pairwise node statistics for each sample included in network analysis.

### Step 2: `bngal-summarize-nets`

The second step in the `bngal` pipeline, [`bngal-summarize-nets`](https://github.com/mselensky/bngal/wiki/bngal-command-details#bngal-summarize-nets), outputs more useful network summary data and plots. `bngal-summarize-nets` takes the output directory path of `bngal-build-nets` as its input. While `bngal-build-nets` constructs the networks and identifies edge betweenness clusters (EBC) in the data, `bngal-summarize-nets` calculates the relative abundance of each EBC per sample in the dataset. These summary data, alongside the distribution of each EBC and taxon in the dataset, are exported to the `network-summary-tables` subfolder. Notably, the "*_tax_spread.csv" output file reports the EBC assigned to a given taxon along with its abundance distribution in the data set.

`bngal-summarize-nets` is also useful to visualize biogeographic patterns of taxonomic and EBC distributions. For example, imagine that your samples are categorized by the metadata column `region` and you want to examine whether certain EBCs are associated with certain regions. By including the `--fill_ebc_by` option below, `bngal-summarize-nets` will produce "EBC composition" plots that summarize which `region` the majority of the taxa comprising each EBC originate:

```
 bngal-summarize-nets \
  --asv_table="example-asv-table.csv" \
  --metadata="example-metadata.csv" \
  --network_dir=$OUT_DR \
  --fill_ebc_by="region"
```

By examining the contents of `ebc-composition-plots` at the ASV level, we see that EBCs 1 and 10 are both highly central clusters in the network, but tend to be most abundant in `region4` and `region1`, respectively:

<img width="761" alt="Screen Shot 2022-09-10 at 9 32 13 AM" src="https://user-images.githubusercontent.com/48727421/189488024-7ba0a668-dcb7-48d6-89ac-3ee04b8ba3f8.png">

To visualize the distribution of EBCs across each sample, `bngal-summarize-nets` also produces clustered taxa barplots. By examining the contents of `taxa-barplots/ebc`, more biogeographic patters are revealed; EBC 1 is almost exclusive to `region4`, EBC 10 is most abundant in a subset of `region1` communities, and EBC 3 appears to be fairly well-distributed throughout the dataset:

<img width="759" alt="Screen Shot 2022-09-10 at 9 45 43 AM" src="https://user-images.githubusercontent.com/48727421/189488516-d6a62d8e-9031-42db-8121-c3e3dde44754.png">

Similar clustered barplots filled by taxonomic phylum and family-level functional groupings at `taxa-barplots/phylum` and `taxa-barplots/groupings`, respectively. For example, this is the same clustered barplot filled by phylum:

<img width="742" alt="Screen Shot 2022-09-10 at 9 59 51 AM" src="https://user-images.githubusercontent.com/48727421/189489121-7a795549-d7bd-4977-a478-8741b8877f57.png">

***

## Example use case 2: subnetworks defined by metadata column

We see from the first use case that some EBCs, such as EBCs 1 and 10, are most abundant within certain "regions" as defined by the sample metadata column `region`. By examining the clustered taxa barplots and the contents of the [`network-summary-tables`](https://github.com/mselensky/bngal/wiki/Output-subfolders) output subfolder, you notice that the abundance of some EBCs also appear to show variability within a given region. As such, you have reason to believe that taxonomic co-occurrence patterns may differ significantly from region to region. In other words, the global network described in the first example use case is likely "smoothing" the pairwise relationships you see as an average across the dataset.

To explore "regional"-scale networks, you can pass the `--subnetworks` option to `bngal-build-nets` and `bngal-summarize-nets` to build and summarize separate networks for each region. As both commands require the same option, I recommend saving the metadata column name as a shell variable in your script (`SUBNETS` in the example below). Since we are inherently reducing the total number of samples included in each network, we will also reduce the observational threshold to 3 to include more relationships. Additionally, we can add 7 numeric environmental variables from our metadata into the network with the `--corr_columns` option. `bngal-build-nets` can build subnetworks in parallel if the `--cores` option is defined. 

Assuming each sample is also classified by the categorical `zone` variable as defined in the metadata, we can pass the `--fill_ebc_by="zone"` option to `bngal-summarize-nets`. This will produce "EBC composition" plots that summarize which `zone` the majority of the taxa comprising each EBC originate from each regional network:

```
conda activate bngal

cd data-directory
OUT_DR=`pwd`/region-communities
SUBNETS="region"
mkdir -p $OUT_DR

bngal-build-nets \
  --asv_table="example-asv-table.csv" \
  --metadata="example-metadata.csv" \
  --subnetworks=$SUBNETS \
  --obs_threshold=3 \
  --corr_columns='env_var1,env_var2,env_var3,env_var4,env_var5,env_var6,env_var7' \
  --cores=4 \
  --output=$OUT_DR

 bngal-summarize-nets \
  --asv_table="example-asv-table.csv" \
  --metadata="example-metadata.csv" \
  --subnetworks=$SUBNETS \
  --network_dir=$OUT_DR \
  --fill_ebc_by="zone"
```

Visually, we can see clear differences in the ASV-level network structures between `region1` and `region4`. Note the differences in how the environmental metadata (squares) fit into the networks:

<img width="666" alt="Screen Shot 2022-09-15 at 11 35 48 AM" src="https://user-images.githubusercontent.com/48727421/190459225-5dfdd49a-2401-4e0a-8238-69091d90e894.png">

<img width="671" alt="Screen Shot 2022-09-15 at 11 36 07 AM" src="https://user-images.githubusercontent.com/48727421/190459264-70cea7cc-de45-4725-8a81-ca06afb0bc5c.png">





