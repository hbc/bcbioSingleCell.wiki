Set `script: true` in `.travis.yml`.

## Build 1

Replace `DESCRIPTION` with:

```
Package: bcbioSingleCell
Title: TRAVIS BIOCONDUCTOR CACHE
Description: TRAVIS BIOCONDUCTOR CACHE
Version: 0.0.0.9000
Depends:
    R (>= 3.4)
Imports:
    SingleCellExperiment,
    Rcpp,
    dplyr
```


## Build 2

Replace `DESCRIPTION` with:

```
Package: bcbioSingleCell
Title: TRAVIS BIOCONDUCTOR CACHE
Description: TRAVIS BIOCONDUCTOR CACHE
Version: 0.0.0.9000
Depends:
    R (>= 3.4)
Imports:
    zinbwave
```


## Build 3

Replace `DESCRIPTION` with:

```
Package: bcbioSingleCell
Title: TRAVIS BIOCONDUCTOR CACHE
Description: TRAVIS BIOCONDUCTOR CACHE
Version: 0.0.0.9000
Depends:
    R (>= 3.4)
Imports:
    Seurat
```


## Build 3

```
Package: bcbioSingleCell
Title: TRAVIS BIOCONDUCTOR CACHE
Description: TRAVIS BIOCONDUCTOR CACHE
Version: 0.0.0.9000
Depends:
    R (>= 3.4)
Imports:
    DESeq2,
    edgeR,
    zinbwave,
    zingeR
Remotes:
    statOmics/zingeR
```

Once these pass, it's safe to reenable actual build checks.