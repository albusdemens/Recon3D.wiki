With DFXRM, data are collected in the European Data Format (EDF), first introduced in 1992 by [Kemp et al](http://linkinghub.elsevier.com/retrieve/pii/0013469492900097). Each EDF file consists of a header and a set of different signals, known as a polygraphic signal. 

Below the commands to load EDF files in different languages (MATLAB, python, R via RStudio) are presented.

### Using [RStudio](https://www.rstudio.com/):

`> install.packages("devtools")`

`> library(devtools)`

`> install_github("pisca46/edfReader", build_vignettes = TRUE)`

`> A <- 'path_to_file.edf'`

