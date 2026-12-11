# AI_ORZO_ITALIA - GraphSAGE GEO-V2

## Artificial Intelligence for Barley Yield Prediction in Italy

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24273321.svg)](https://doi.org/10.5281/zenodo.24273321)
![Version](https://img.shields.io/badge/Version-GEO--V2-blue)
![Python](https://img.shields.io/badge/Python-Scientific%20Computing-3776AB)
![PyTorch](https://img.shields.io/badge/PyTorch-Deep%20Learning-EE4C2C)
![GraphSAGE](https://img.shields.io/badge/GraphSAGE-Graph%20Neural%20Network-orange)
![Docker](https://img.shields.io/badge/Docker-Deployment-2496ED)
![Streamlit](https://img.shields.io/badge/Streamlit-GUI-FF4B4B)
![Status](https://img.shields.io/badge/Status-Research%20Software-green)

---

## Author and Scientific Software Designer

**Ing. Luigi Cocozza**

Electronic Engineer - Machine Learning Engineer

CREA - Council for Agricultural Research and Economics

Research Centre for Genomics and Bioinformatics

Fiorenzuola d'Arda, Italy

- ORCID: https://orcid.org/0009-0004-5698-0287
- GitHub: https://github.com/luigicocozza
- Scientific website: https://luigicocozza.github.io/

---

## 1. Scientific Overview

AI_ORZO_ITALIA GraphSAGE GEO-V2 is research software
designed to investigate artificial intelligence and
graph neural network approaches for barley
(Hordeum vulgare L.) yield prediction across
geographical locations in Italy.

The system integrates historical agronomic
observations, cultivar information, geographical
relationships and meteorological data into a
multisource data fusion framework.

The software includes a graphical interface for
inference using a pretrained GraphSAGE model.

The application supports retrospective analysis
and exploratory yield prediction for geographical
destinations, including virtual target locations.

---

## 2. Research Objectives

- Investigate geographical transfer of barley yield
  predictions between experimental locations.
- Integrate agronomic, cultivar and environmental
  information within a graph-based architecture.
- Evaluate Graph Neural Networks against a
  reference baseline.
- Investigate cold-start prediction using virtual
  target graphs.
- Provide a reproducible research software package
  with a pretrained model and graphical interface.
- Support agricultural research and exploratory
  decision-support applications.

---

## 3. Scientific Architecture

```mermaid
flowchart TD
    A[Historical agronomic data] --> D[Multisource Data Fusion]
    B[Cultivar information] --> D
    C[Geographical and ERA5 data] --> D
    D --> E[Unified SQLite Database]
    E --> F[Graph Construction]
    F --> G[GraphSAGE GEO-V2]
    G --> H[Pretrained Checkpoint]
    H --> I[Yield Prediction Engine]
    J[New geographical target] --> I
    K[Historical weather services] --> I
    I --> L[Streamlit Graphical Interface]
    L --> M[Barley Yield Prediction]
```

This diagram represents the functional software
architecture rather than an exact layer-by-layer
representation of the neural network.

---

## 4. Dataset and Environmental Integration

| Component | Documented value |
|---|---:|
| Total database UNIT records | 4,563 |
| Labelled UNIT records | 3,377 |
| Structural UNIT records | 1,186 |
| Experimental sites | 19 |
| ERA5 environments | 33 |
| Italian cold-start evaluation sites | 13 |
| Italian cold-start evaluation UNIT records | 1,322 |

### Data Families

| Data family | Labelled UNIT records |
|---|---:|
| AMAP | 462 |
| V3_SPATIAL | 2,810 |
| ZENODO_RSR | 105 |
| Total | 3,377 |

UNIT records are observational units defined
by the project's unified database. They should
not automatically be interpreted as statistically
independent experimental replicates.

The environmental component integrates historical
meteorological information and geographical
context.

For new geographical targets, the application
consults external geocoding services and
Open-Meteo historical ERA5-Seamless data.

---

## 5. Machine Learning Architecture

| Parameter | Documented configuration |
|---|---|
| Model | GraphSAGE GEO-V2 |
| Model family | Graph Neural Network |
| Hyperparameter optimization | Optuna TPE |
| Validation protocol | Nested Leave-One-Site-Out |
| Optimization trials | 10 |
| Inner sites | 8 |
| Random seed | 42 |
| Input dimension | 32 |
| Hidden dimension | 64 |
| Context dimension | 18 |
| Final training graph edges | 18,318 |
| Final effective training epochs | 30 |
| Final learning rate | 0.0027412122 |
| Final weight decay | 0.0013591292 |
| Final dropout | 0.40 |
| Final residual scale | 0.50 |

Reference training run:

`run_20261108T063952478431Z`

Pretrained inference checkpoint:

`MODELLO_FINALE_UNIFICATO.pt`

The distributed graphical application uses
the pretrained final checkpoint.

No additional training is required for normal
inference operations.

---

## 6. Geographical Validation

The documented optimization protocol uses
Nested Leave-One-Site-Out (LOSO) evaluation.

Inner geographical folds are used for
hyperparameter optimization, while the
corresponding outer target site is excluded
from that optimization.

The research objective prioritizes Italian
prediction performance through a weighted
combination of micro-site and macro-site errors.

Previous exploratory experiments included
the available geographical sites. Consequently,
the reported evaluation must not be interpreted
as fully independent external validation.

---

## 7. Experimental Results - TEST 06 Cold-Start

The retrospective cold-start evaluation
includes 1,322 UNIT records across 13
Italian experimental sites.

Site-specific LOSO checkpoints were used
without additional training during the test.

### Aggregate Prediction Performance

| Metric | Value |
|---|---:|
| Baseline MAE | 1.790370 t/ha |
| Historical GEO-V2 LOSO MAE | 1.743522 t/ha |
| GEO-V2 Cold-Start MAE | 1.738514 t/ha |
| Cold-Start RMSE | 2.122577 t/ha |
| Cold-Start Bias | -0.636030 t/ha |
| Cold-Start macro-site MAE | 1.362157 t/ha |
| Historical LOSO macro-site MAE | 1.356848 t/ha |
| Observed empirical coverage | 90.32% |
| Fraction outperforming baseline | 51.74% |

The aggregate Cold-Start MAE decreases by
approximately 2.90% relative to the baseline.

The improvement relative to historical LOSO
is marginal, approximately 0.29%.

### Geographical Performance

| Italian site | UNIT records | Baseline MAE | Cold-Start MAE |
|---|---:|---:|---:|
| Campiglia Marittima | 11 | 2.3126 | 3.1630 |
| Cigliano | 106 | 1.1806 | 1.0868 |
| Fiorenzuola | 778 | 2.2243 | 2.1053 |
| Foggia | 34 | 1.1595 | 1.4678 |
| Grosseto | 97 | 1.0311 | 1.1650 |
| Lonigo | 36 | 0.6870 | 0.5430 |
| Merlino | 37 | 2.1579 | 2.2855 |
| Monghidoro | 16 | 1.1131 | 1.0202 |
| Peccioli | 21 | 1.0378 | 0.9701 |
| Poirino | 70 | 0.4697 | 0.4683 |
| Torrita di Siena | 12 | 0.7035 | 0.5494 |
| Villasor | 36 | 0.9633 | 0.8980 |
| Voghera | 68 | 1.8556 | 1.9855 |

All MAE values are expressed in tonnes
per hectare (t/ha).

Performance is heterogeneous across sites.

Cold-start prediction improves over the
baseline at eight of the thirteen evaluated
Italian sites.

Fiorenzuola accounts for approximately
58.85% of the evaluated UNIT records.

Aggregate and macro-site metrics must
therefore be interpreted together.

---

## 8. Scientific Limitations

- The reported cold-start evaluation is
  retrospective and uses previously available
  experimental sites.

- It is not independent external validation
  on previously unobserved municipalities.

- Improvements over the baseline are
  heterogeneous across geographical locations.

- The aggregate MAE improvement does not
  demonstrate statistically significant
  superiority.

- Macro-site Cold-Start MAE is slightly higher
  than historical LOSO macro-site MAE.

- The observed empirical coverage does not
  guarantee 90% coverage at new locations.

- Results are exploratory and require
  prospective independent field validation.

- The packaged final checkpoint is distinct
  from the site-specific checkpoints used
  for retrospective LOSO evaluation.

- Individual LOSO checkpoints are not included
  in the inspected distribution archive.
  Full reproduction of TEST 06 therefore
  requires additional original artifacts.

The software is intended for scientific
research and exploratory decision support,
not guaranteed operational yield forecasts.

---

## 9. Software Technologies

- Python
- PyTorch
- GraphSAGE
- Graph Neural Networks
- Optuna
- NumPy
- Pandas
- SciPy
- Scikit-learn
- SQLite
- Streamlit
- Docker
- ERA5 meteorological data
- Open-Meteo

---

## 10. Official Software Download

The official GEO-V2 distribution is
archived on Zenodo.

**Version:** GEO-V2

**Publication date:** November 16, 2026

**Version DOI:**

https://doi.org/10.5281/zenodo.24273321

**All versions DOI:**

https://doi.org/10.5281/zenodo.24273320

**Official software archive:**

https://zenodo.org/records/24273321

Archive filename:

`AI_ORZO_ITALIA_GRAPHSAGE_GEO_V2_DOCKER_WINDOWS.zip`

The original package includes the application,
pretrained inference checkpoint, historical
database, environmental resources, Docker
configuration and experimental evidence.

---

## 11. Installation on Windows

### Requirements

- Windows 10 or Windows 11.
- Docker Desktop with Linux/WSL2 engine.
- Internet access for the initial image build.
- Internet access for external geographical
  and meteorological services.

### Installation Procedure

1. Download the original archive from Zenodo.
2. Extract the entire archive into a short
   directory path, for example:

   `C:\AI_ORZO_GEO_V2\`

3. Start Docker Desktop.
4. Execute `VERIFICA.bat`.
5. Execute `START.bat`.
6. Open the graphical interface:

   http://localhost:8514

### Application Management

| Command | Function |
|---|---|
| VERIFICA.bat | Installation and integrity verification |
| START.bat | Start application |
| STATUS.bat | Display container status |
| STOP.bat | Stop application |

The original documentation is included
in the archive as `README_WINDOWS.md`.

---

## 12. Software Integrity

Official archive MD5:

`426f8c91f5027b6acdf664194b7de278`

Locally calculated archive SHA-256:

`59bfa41d3af92f77cea049587dfe04ba09338a5b14578b9be30f46738e07a06f`

The archive MD5 was checked against the
official Zenodo record on December 11, 2026.

The package also includes an internal
`CHECKSUMS_SHA256.json` integrity manifest.

The published archive has not been modified
for this GitHub documentation repository.

---

## 13. Reproducibility and Data Provenance

The original distribution includes:

- Unified database.
- ERA5 audit and historical cache.
- Final pretrained model checkpoint.
- Model configuration manifest.
- Historical LOSO prediction results.
- Cold-start prediction evidence.
- Docker configuration.
- Software verification utilities.

The database and environmental signatures
are recorded in the original scientific
manifests.

The GitHub repository provides documentation
and references to the official archived
software distribution.

---

## 14. Citation

If you use or reference this research software,
please cite its official Zenodo record:

Cocozza, L. (2026).
AI_ORZO_ITALIA GraphSAGE GEO-V2 -
Software for Barley Yield Prediction in Italy
(Version GEO-V2) [Computer software].
Zenodo.

https://doi.org/10.5281/zenodo.24273321

### BibTeX

```bibtex
@software{cocozza2026aiorzo,
  author    = {Cocozza, Luigi},
  title     = {AI_ORZO_ITALIA GraphSAGE GEO-V2:
               Software for Barley Yield Prediction in Italy},
  year      = {2026},
  version   = {GEO-V2},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.24273321},
  url       = {https://doi.org/10.5281/zenodo.24273321}
}
```

---

## 15. Copyright and Usage Conditions

Public availability of this documentation
does not establish an open-source licence
for the archived software.

Software use is subject to the applicable
rights and conditions of the official
Zenodo distribution.

The Zenodo record specifies non-commercial
use of the software as distributed.

Commercial use and source-code modification
require prior written permission from the
respective rights holders, subject to mandatory
provisions of applicable law.

No additional permission to modify,
redistribute or commercially exploit the
software is granted by this GitHub README.

Third-party data and software components
remain subject to their respective rights
and licensing conditions.

Weather data obtained from Open-Meteo are
identified in the Zenodo record as subject
to the Creative Commons Attribution 4.0
International licence.

---

## 16. Research Areas

Artificial Intelligence, Machine Learning,
Deep Learning, Graph Neural Networks,
Precision Agriculture, Barley Yield Prediction,
Agricultural Data Science, Genomics,
Environmental Data Fusion, Geographical
Generalization and Scientific Computing.

---

## Contact and Scientific Profiles

**Ing. Luigi Cocozza**

Machine Learning Engineer

- Scientific website: https://luigicocozza.github.io/
- GitHub: https://github.com/luigicocozza
- ORCID: https://orcid.org/0009-0004-5698-0287
- Zenodo: https://doi.org/10.5281/zenodo.24273321

This repository is a personal scientific
software documentation resource and is not
an official institutional CREA website.
