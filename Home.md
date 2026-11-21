# SUMMIT user guide

SUMMIT estimates heritability and genetic correlation, computes reference LD
scores, and fits gene–environment interaction models and polygenic scores.

Start with [Installation](https://github.com/sriramlab/SUMMIT/wiki/Installation), try the synthetic
example below, then choose an analysis guide. [Input files](https://github.com/sriramlab/SUMMIT/wiki/Input-files)
describes the formats needed for your own data.
[Commands and options](https://github.com/sriramlab/SUMMIT/wiki/Commands-and-options) lists the commands and shared controls.

```bash
python example/prepare_example_inputs.py
bash example/estimate_partitioned_gwldscore.sh
bash example/h2_ldscore.sh
```

Run these commands from an installed SUMMIT checkout. Generated inputs and
results go to `example/out/`.

## Choose an analysis

| Analysis | Guide |
|---|---|
| Genome-wide or windowed LD scores | [LD scores](https://github.com/sriramlab/SUMMIT/wiki/LD-scores) |
| Total or partitioned h² and rg | [Heritability and genetic correlation](https://github.com/sriramlab/SUMMIT/wiki/Heritability-and-genetic-correlation) |
| h² and rg keeping related individuals | [Related individuals](https://github.com/sriramlab/SUMMIT/wiki/Related-individuals) |
| SNP and local-ancestry heritability in admixed samples | [Local ancestry](https://github.com/sriramlab/SUMMIT/wiki/Local-ancestry) |
| LD scores, fine-mapping matrices and local-ancestry correlations of an admixed GWAS sample from summary statistics and source panels (SUMMIT-MIX) | [Admixed cohorts without in-sample LD](https://github.com/sriramlab/SUMMIT/wiki/Admixed-cohorts-without-in-sample-LD) |
| Many traits or annotation models | [Batch analyses](https://github.com/sriramlab/SUMMIT/wiki/Batch-analyses) |
| One environment, including heterogeneous residual variance | [G×E models](https://github.com/sriramlab/SUMMIT/wiki/GxE-models) |
| Joint continuous and categorical environments | [Multiple environments](https://github.com/sriramlab/SUMMIT/wiki/Multiple-environments) |
| Supplied epistasis targets and backgrounds | [Quantitative epistasis](https://github.com/sriramlab/SUMMIT/wiki/Epistasis) |
| Shared genetic responses across traits | [Cross-trait response models](https://github.com/sriramlab/SUMMIT/wiki/Cross-trait-analysis) |
| Context-dependent covariance involving binary traits | [Generalized cross-trait PCGC](https://github.com/sriramlab/SUMMIT/wiki/Generalized-cross-trait-PCGC) |
| Binary traits with case–control ascertainment | [Additive PCGC](https://github.com/sriramlab/SUMMIT/wiki/Binary-traits-and-PCGC), [generalized G×E PCGC](https://github.com/sriramlab/SUMMIT/wiki/Generalized-GxE-PCGC) |
| Context-dependent genetic prediction | [Polygenic scores](https://github.com/sriramlab/SUMMIT/wiki/Polygenic-scores) |
| Python model construction and mathematical details | [PGS API](https://github.com/sriramlab/SUMMIT/wiki/PGS-API), [Methods](https://github.com/sriramlab/SUMMIT/wiki/Methods) |
| Research extensions | [Contextual Python API](https://github.com/sriramlab/SUMMIT/wiki/Contextual-Python-API) |

## Results and background

- [Real-data results](https://github.com/sriramlab/SUMMIT/wiki/Real-data-results): genetic-variance estimates from
  UK Biobank, with aggregate figures and downloadable plot data.
- [Benchmarks](https://github.com/sriramlab/SUMMIT/wiki/Benchmarks): runtime, memory, and reproduction commands.
- [Methods](https://github.com/sriramlab/SUMMIT/wiki/Methods): model definitions and estimating equations.
- [Troubleshooting](https://github.com/sriramlab/SUMMIT/wiki/Troubleshooting): input, installation, and fitting errors.

The main `summit` command supports LD scores, h²/rg, one-environment G×E,
and additive or generalized G×E PCGC. Quantitative generalized G×E fitting
uses Python; `summit reference` provides planning and inspection. Epistasis
uses `summit epistasis`, and PGS uses `summit pgs`. Each guide describes the
available interfaces and statistical assumptions.
