[pearsontable](https://github.com/edlansiaux/muinther/wiki/pearsontable)
-
A typical call to `pearsontable` to apply the Pearson algorithm to study correlation between several variables (binary and/or quantitative) takes the following form:

```
library(muinther)
pearsontable(source)
```

where `source` represents a  matrix or data frame.

[loop](https://github.com/edlansiaux/muinther/wiki/loop)
-
A typical call to `loop` to compute the Shannon theory outputs to study association between several variables (binary and/or quantitative) takes the following form:

```
loop('I:/theorie_information/raw_data/data.csv',2,11)
```

where 
- `'I:/theorie_information/raw_data/data.csv'`  is the path to source data csv file with variables studied beginning on the second column, 
- `2` is the first studied X variable column number,
- `11` the number of studied variables.

The output of the `loop` function is a csv object of Shannon theory outputs(X variable name, Y variable name, X information entropy, Y information entropy, Computed marginal EPMF of X, Computed marginal EPMF of Y, Chi2, Chi2 p-value, Information entropy of X, Information entropy of Y, Joint information entropy of X and Y, Conditional information entropy of Y given X, Conditional information entropy of X given Y, Mutual information of X and Y, Normalized mutual information of X and Y) on which standard plot and summary functions can be directly applied; the former uses functionalities from the ggplot2 package. The option of parallelization via the BiocParallel Bioconductor package is also provided.


[heatmap2](https://github.com/edlansiaux/muinther/wiki/heatmap2)
-

A typical call to `heatmap2` to compute the Shannon theory outputs to study association between several variables (binary and/or quantitative) takes the following form:

```
heatmap2(entropy_outputs)
```

where `entropy_outputs` is a matrix or a data frame generated with the loop outputs.
