# Welcome to the `bngal` wiki!

## What is `bngal`?

**B**iological **N**etwork **G**raph **A**nalysis and **L**earning (`bngal`) is a package written in R to create high-quality, complex correlation networks from biological data. Currently, `bngal` only supports taxonomic count data (such as an ASV/OTU table from 16S rRNA gene data) as an input, but future releases are planned support other types of biological data (e.g., metagenomic gene or mass spec counts) as well.

`bngal` creates separate correlation networks at every level of taxonomic classification (phylum-ASV) from an ASV/OTU count table to visualize complex co-occurrence substructures in the data via [edge betweenness clustering](https://igraph.org/r/doc/cluster_edge_betweenness.html). Numeric variables from a corresponding metadata can be optionally included to explore environmental-taxonomic correlations. "Subcommunity networks" can be created in parallel to explore different correlation patterns within a dataset in addition to a global comparison. For example, one may want to examine separate networks for the human skin, oral, and gut microbiomes from the same dataset, while also examining microbial co-occurrence patterns across the whole body. Another may want to do the same thing for subsurface environments that span distinct geological contexts! As such, microbial ecologists from a wide range of backgrounds may be interested in applying `bngal` to model microbial niche space in the habitats they study!

## Installation

Although `bngal` is released as a standalone R package and can be interactively used in an IDE such as RStudio, I strongly recommend running the [command-line utility](https://github.com/mselensky/bngal-cli) wrapper (`bngal-cli`) to simplify its use, especially for first-time users. You can quickly install both the `bngal` R package and its command-line utility wrapper via the following instructions:

### Command line utility
1. `bngal-cli` requires miniconda to successfully install. [Install the appropriate miniconda version](https://docs.conda.io/en/latest/miniconda.html) for your operating system if you don't have it already.
2. clone bngal-cli GitHub repository into directory of choice (`my-directory`) and run setup script

```
cd my-directory
git clone mselensky/bngal-cli
cd bngal-cli
bash $bngal/bngal-setup.sh
```

And that's it! Sit tight and grab a coffee while `bngal-cli` installs.

### R package only

If you only want to use the `bngal` R package interactively, you can install it and its dependencies within an active R session via:
```
suppressMessages(if (!require("pacman")) install.packages("pacman", repos="https://cran.r-project.org/"))
suppressPackageStartupMessages(library(tidyverse))
suppressPackageStartupMessages(library(dplyr))
pacman::p_load(parallel, tidyr, plyr, Hmisc, RColorBrewer, igraph,
               visNetwork, ggpubr, grid, gridExtra, plotly,
               purrr, viridis)
if (!require("bngal")) pacman::p_install_gh("mselensky/bngal")
```

## Example use case



