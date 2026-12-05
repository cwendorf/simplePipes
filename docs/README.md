# [`simplePipes`](https://github.com/cwendorf/simplePipes/)

## A Collection of Pipe Operators

### Overview

`simplePipes` is a small R package that implements a variety of simple pipe operators. It has less error checking than major R packages (like `magrittr` or `dplyr`) but contains more varieties -- both forward and backward versions of basic, tee, wye, exposition, compound assignment, and dot pipes -- and introduces the concept of through pipes. It also implements syntax that is simpler than the R native forward pipe.

### Installation

This package is not currently available on CRAN. It can be installed directly from GitHub:

``` r
if (!requireNamespace("remotes", quietly = TRUE)) install.packages("remotes")
remotes::install_github("cwendorf/simplePipes")
library(simplePipes)
```

If you prefer not to install the package, you can load the current functions directly:

```r
source("https://raw.githubusercontent.com/cwendorf/simplePipes/main/source-simplePipes.R")
```

### Citation

Wendorf, C. A. (2023). *simplePipes: A collection of pipe operators* [R Package]. [https://github.com/cwendorf/simplePipes](https://github.com/cwendorf/simplePipes)
