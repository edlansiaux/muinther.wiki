Loop to computate all entropy metrics outputs
Loop to computate all entropy metrics outputs
Loop to computate all entropy metrics outputs
Loop to computate all entropy metrics outputs





#Loop to computate all entropy metrics outputs
Description
_
Table of mutual information theory coefficients for variables association study. Computated outputs gather: X variable name, Y variable name, X information entropy, Y information entropy, Computed marginal EPMF of X, Computed marginal EPMF of Y, Chi2, Chi2 p-value, Information entropy of X, Information entropy of Y, Joint information entropy of X and Y, Conditional information entropy of Y given X, Conditional information entropy of X given Y, Mutual information of X and Y, Normalized mutual information of X and Y.

Usage
_
`loop(fn, m, n)`

Arguments
_
`fn`	is the path to source data csv file

`m`	is the first studied X variable column number

`n`	is the studied variables number

References
-
Shannon, C. A mathematical theory of communication. Bell Labs Tech. J. 27, 379–423, DOI: 10.1002/j.1538-7305.1948.tb01338.x (1948).

Examples
-
loop('I:/muinther/R/muinther/docs_phenotype_file_1.csv',1,7)
