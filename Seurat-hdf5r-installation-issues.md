If you are having issues installing the Seurat package because of an error where you cannot install the hdf5r package then please run the following code:

```
install.packages('remotes')
library(remotes)
remotes::install_github("UCSF-TI/fake-hdf5r")
library(Seurat)
```

This will install a placeholder hdf5r package that will allow the installation of Seurat. You will want to install the hdf5r package sometime down the road as the placeholder is non-functional.