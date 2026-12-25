# SUMMIT user guide

SUMMIT estimates SNP heritability (h²) and genetic correlation (rg) from GWAS
summary statistics and LD scores. It can also compute both inputs from genotypes.
The LD scores can come from the GWAS sample or from a reference panel, and one pass
over the genotypes gives the GWAS of many traits. The same estimator extends to
gene-by-environment (G×E) interaction, binary traits on the liability scale,
genetic covariance across the quantiles of a trait, related individuals, local
ancestry and admixed samples. Polygenic scores and gene-by-gene interaction
models have their own commands.

## Commands

Each command makes one kind of output. They are listed in the order of a
typical analysis.

| Command | What it does |
|---|---|
| [`summit ldscore`](https://github.com/sriramlab/SUMMIT/wiki/LD-scores) | computes LD scores, genome-wide or by SNP class, and the LD scores that the keywords below need |
| [`summit ldmatrix`](https://github.com/sriramlab/SUMMIT/wiki/LD-matrices) | computes the LD matrix of a region for fine-mapping |
| [`summit sumstats`](https://github.com/sriramlab/SUMMIT/wiki/Summary-statistics) | runs the GWAS of many traits in one pass over the genotypes |
| [`summit fit`](https://github.com/sriramlab/SUMMIT/wiki/Heritability-and-genetic-correlation) | estimates h², rg and the other variance-component models |
| [`summit finemap`](https://github.com/sriramlab/SUMMIT/wiki/Fine-mapping) | finds the variants likely to be behind the associations of a region |
| [`summit propagate`](https://github.com/sriramlab/SUMMIT/wiki/Propagate) | predicts the genetic covariance that a fitted model implies for derived phenotypes |
| [`summit report`](https://github.com/sriramlab/SUMMIT/wiki/Reports) | describes and checks SUMMIT outputs, and tests whether genetic effects differ across the quantiles of a trait |
| [`summit pgs`](https://github.com/sriramlab/SUMMIT/wiki/Polygenic-scores) | fits polygenic-score weights and computes scores |
| [`summit epistasis`](https://github.com/sriramlab/SUMMIT/wiki/Epistasis) | runs gene-by-gene interaction analyses |

## Keywords, options and status

A command line reads `summit COMMAND [KEYWORD ...] --option value ...`.
Keywords name parts of the model and come before the first option. Options
name data and settings. The shared options, such as `--geno`, `--pheno`,
`--covar`, `--sumstats`, `--ldscores` and `--out`, have the same name and meaning
in every command. A few options of single steps differ, and
[Commands and options](https://github.com/sriramlab/SUMMIT/wiki/Commands-and-options) lists them.

| Keyword | Model | Guide |
|---|---|---|
| `gxe` | gene-by-environment interaction with one context, an exposure such as age, sex or a treatment, with residual variance that depends on the context | [G×E models](https://github.com/sriramlab/SUMMIT/wiki/GxE-models) |
| `nxe` | accepted after `gxe` and changes nothing, because `gxe` always lets the residual variance depend on the context | [G×E models](https://github.com/sriramlab/SUMMIT/wiki/GxE-models) |
| `quantile` | genetic covariance across the quantiles of a trait, measured through 11 phenotypes derived from its ranks | [Quantile genetics](https://github.com/sriramlab/SUMMIT/wiki/Quantile-genetics) |
| `longitudinal` | the level of a trait and its change within people, from repeated readings | [Longitudinal traits](https://github.com/sriramlab/SUMMIT/wiki/Longitudinal-traits) |
| `genes` | rare variants, gene by gene | [Rare variants](https://github.com/sriramlab/SUMMIT/wiki/Rare-variants) |
| `loco` | after `summit pgs`: what the variants of each chromosome predict of a trait, for GWAS with more power | [Whole-genome predictors](https://github.com/sriramlab/SUMMIT/wiki/Whole-genome-predictors) |
| `binary` | 0/1 traits, with logistic GWAS and liability-scale models of one trait or a pair | [Binary traits](https://github.com/sriramlab/SUMMIT/wiki/Binary-traits-and-PCGC) |
| `relatives` | GWAS samples that include related people | [Related individuals](https://github.com/sriramlab/SUMMIT/wiki/Related-individuals) |
| `direct` | direct genetic effects estimated from siblings | [Related individuals](https://github.com/sriramlab/SUMMIT/wiki/Related-individuals) |
| `ancestry` | local ancestry in admixed samples | [Local ancestry](https://github.com/sriramlab/SUMMIT/wiki/Local-ancestry) |
| `admixed` | LD scores of an admixed GWAS sample, built from reference panels when its genotypes are not available | [Admixed samples](https://github.com/sriramlab/SUMMIT/wiki/Admixed-cohorts-without-in-sample-LD) |

Each combination of command and keywords has a status. Validated analyses have
been checked in simulations and on real data. Experimental analyses run
normally, write one line about their status to the log and record it with the
output. Each command page says what has been checked for its experimental
analyses. Combinations that are not defined, such as the ranks of a 0/1 trait,
are refused with the reason. `--help` prints the status, and `--dry-run` prints
it with the steps and inputs of the command without running anything.

Given a context table with several columns, `summit ldscore gxe` computes the LD
scores of a separate one-context model for each column. A single model with several
contexts is fitted with `summit fit binary gxe` for 0/1 traits and through the
Python interface for other traits
([Multiple environments](https://github.com/sriramlab/SUMMIT/wiki/Multiple-environments),
[Contextual Python API](https://github.com/sriramlab/SUMMIT/wiki/Contextual-Python-API)). Models of how the genetic
effects on two traits respond to the same context also run through the Python
interface ([Cross-trait response models](https://github.com/sriramlab/SUMMIT/wiki/Cross-trait-analysis)).

## Where to start

Install SUMMIT ([Installation](https://github.com/sriramlab/SUMMIT/wiki/Installation)) and run the
[Quick start](https://github.com/sriramlab/SUMMIT/wiki/Quick-start). It generates synthetic data and estimates h² and rg
in three ways, in a few seconds. [Input files](https://github.com/sriramlab/SUMMIT/wiki/Input-files) describes the
formats for your own data. Older command lines such as `summit --h2 ...` keep
working, and [Previous commands](https://github.com/sriramlab/SUMMIT/wiki/Previous-commands) gives the new form of each.

## Reference and background

| Page | Contents |
|---|---|
| [Commands and options](https://github.com/sriramlab/SUMMIT/wiki/Commands-and-options) | shared options, defaults and the options of single steps |
| [Input files](https://github.com/sriramlab/SUMMIT/wiki/Input-files) | formats of genotypes, summary statistics, LD scores, annotations and participant tables |
| [Batch analyses](https://github.com/sriramlab/SUMMIT/wiki/Batch-analyses) | many traits, many pairs and many annotation models |
| [Real-data results](https://github.com/sriramlab/SUMMIT/wiki/Real-data-results) | genetic-variance estimates from UK Biobank, with aggregate figures and downloadable plot data |
| [Benchmarks](https://github.com/sriramlab/SUMMIT/wiki/Benchmarks) | runtime, memory, reproduction commands and accuracy in simulations |
| [Methods](https://github.com/sriramlab/SUMMIT/wiki/Methods) | model definitions and estimating equations |
| [Troubleshooting](https://github.com/sriramlab/SUMMIT/wiki/Troubleshooting) | input, installation and fitting errors |
