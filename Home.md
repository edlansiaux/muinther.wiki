muinther: relationship study between several variables
==

**Authors**: [Edouard Lansiaux](orcid.org/0000-0002-4342-8707), [Jean-Luc Caut](orcid.org/0000-0001-9020-2367), [Joachim Forget](orcid.org/0000-0002-0171-6436) and [Philippe Pierre Pébaÿ](orcid.org/0000-0002-2311-3775).

R package to compute Pearson correlation and mutual information theory outputs for multiple variables association study. Final outputs include a Pearson contingence heatmap, a theory information entropy outputs table and a theory information entropy heatmap.

[pearsontable](https://github.com/edlansiaux/muinther/wiki/pearsontable)

A typical call to `pearsontable` to apply the Pearson algorithm to study correlation between several variables (binary and/or quantitative) takes the following form:

```
library(muinther)
pearsontable(source)
```

where source represents a  matrix or data frame.

loop

A typical call to `loop` to compute the Shannon theory outputs to study association between several variables (binary and/or quantitative) takes the following form:

```
loop('I:/theorie_information/raw_data/data.csv',2,11)
```

where 
- 'I:/theorie_information/raw_data/data.csv'  is the path to source data csv file with variables studied beginning on the second column, 
- 2 is the first studied X variable column number,
- 11 the number of studied variables.

The output of the `loop` function is a csv object of Shannon theory outputs(X variable name, Y variable name, X information entropy, Y information entropy, Computed marginal EPMF of X, Computed marginal EPMF of Y, Chi2, Chi2 p-value, Information entropy of X, Information entropy of Y, Joint information entropy of X and Y, Conditional information entropy of Y given X, Conditional information entropy of X given Y, Mutual information of X and Y, Normalized mutual information of X and Y) on which standard plot and summary functions can be directly applied; the former uses functionalities from the ggplot2 package. The option of parallelization via the BiocParallel Bioconductor package is also provided.


A typical `call` to heatmap2 to compute the Shannon theory outputs to study association between several variables (binary and/or quantitative) takes the following form:

```
heatmap2(entropy_outputs)
```

where entropy_outputs is a matrix or a data frame with the loop outputs.


Reference
-
Lansiaux E, Caut J-L, Forget J, Pébaÿ PP. Assessing the efficiency of COVID-19 NPIs in France: a retrospective study using a novel methodology. March 2021. doi:10.6084/m9.figshare.14195228.v1 

License
-
The muinther package is free software; you can redistribute it and/or modify it under the terms of the GNU General Public License, version 3, as published by the Free Software Foundation.

This program is distributed in the hope that it will be useful, but without any warranty; without even the implied warranty of merchantability or fitness for a particular purpose. See the GNU General Public License for more details.

A copy of the GNU General Public License, version 3, is available at http://www.r-project.org/Licenses/GPL-3.

Others
-

**Encoding**: UTF-8

**LazyData**: true

**Roxygen**: list(markdown = TRUE)

**RoxygenNote**: 7.1.1

**Suggests**: knitr

**VignetteBuilder**: knitr

**Imports**: 
- reticulate,
- ggplot2,
- ggtext,
- readr,
- Hmisc,
- data.table,
- rmarkdown,
- scales