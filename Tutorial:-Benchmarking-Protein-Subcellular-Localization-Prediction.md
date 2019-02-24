# Tutorial on Benchmarking Performance of Protein Subcellular Localization Prediction by Different Methods

This tutorial assumes that the binary files are installed as instructed in the `README.md` file. We will use `MC_pipeline` tool to run a cross-validation on different configurations to be illustrated in this tutorial.
The help dialog of `MC_pipeline` lists the different options that will be explained in next parts:

```
$ ./MC_pipeline -h
usage:
  MC_pipeline [<input>] options

where options are:
  -T, --test <test>                         test file
  -m, --model <bmc|gmc|mc|vmc|zymc>         Markov Chains model, default:bmc
  -G, --grouping <diamond11|nogrouping      grouping method, default:
  |ofer15|ofer8>                            diamond11
  -f, --fformat <deeploc_loc|deeploc_sol    input file processor, default:
  |files1|psort|targetp|uniref>             deeploc_loc
  -c, --criteria <bhat|chi|cos|dot|dpd1     Similarity Criteria, default:bhat
  |dpd2|dpd3|dwcos|euclidean|gaussian
  |hell|intersection|itakura-saitu|kl
  |mahalanobis|max_intersection>
  -s, --strategy <acc|discretized|kmers     Classification Strategy, default:
  |knn_mcp|knn_mcs|knn_stack|propensity     acc
  |rf_mcp|rf_mcs|rf_mcs_sp|segmentation
  |svm_mcp|svm_mcs|svm_stack|voting>
  -o, --order <MC order>                    Specify MC of higher order o,
                                            default:3
  -k, --k-fold <k-fold>                     cross validation k-fold, default:
                                            10
  -?, -h, --help                            display usage information
```


## Downloading Datasets

The following repository contains important datasets that are used extensively in literature:

```
git clone https://github.com/A-Alaa/protein-localization-datasets.git
```

### DeepLoc

In this tutorial, we will benchmark different methods using a dataset generated in [this work](https://www.ncbi.nlm.nih.gov/pubmed/29036616). The data consists of 13858 proteins entries categorized into 10 subcellular locations, distributed as following:

| Location | #Sequences | Location | #Sequences |
|-|-|-|-|
| Nucleus | 4043 | Cytoplasm | 2542 |
| Extracellular | 1973 | Mitochondrion |  1510 |
| Cell membrane |  1340 | Endoplasmic reticulum |  862 |
| Plastid | 757 | Golgi apparatus |  356 |
| Lysosome/Vacuole | 321 | Peroxisome | 154 |

In order to use this dataset in the pipeline, we need to specify a format processor to retrieve the sequences and their associated labels, so the command now should contain the following parameters:

```
./MC_pipeline (other options..) -f deeploc_loc DATASET_FOLDER/deeploc/deeploc_data.fasta 
```

## Markov Model Selection

## Similarity/Dissimilarity Metric Selection

| Parameter name | Interpretation |
|-|-|
| `cos` | Cosine similarity |
| `kl` | Kullback-Leibler Divergence |
| `euclidean` | Euclidean Distance |
| `chi` | Chi-squared Distance |
| `gaussian` | Gaussian Radial Basis Function |
| `mahalanobis` | Mahalanobis Distance |
| `hell` | Hellinger Distance |
| `intersection` | Intersection Similarity |

For implementation details and other metrics that are not listed in the table, see: 

## Classification Method

## Amino Acids Grouping

## Cross-Validation Settings