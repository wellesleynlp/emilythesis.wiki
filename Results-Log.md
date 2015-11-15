# GMMs + 52 PLPs

## Averaged over all time frames 

_from `miniClassifier.py`_

Results with Stratified K-Fold (non-randomized), average over 4 folds. 

### 3 _distinct_ languages: [AR, MA, HI]

| Covariance | Accuracy |
------------ |----------|
| Tied | **46.6155%** |
| Diagonal | 41.7112% |
| Full | 36.7694% |
| Spherical | 41.7471% |

## All frames used (independently) 

_from `gmmClassifier.py`_

Results with Stratified K-Fold (non-randomized), average over 4 folds. 

### 3 _distinct_ languages: [AR, MA, HI]

Number of Gaussians along columns.

| Covariance | 1 | 2 | 4 | 8 |
| ---------- | --- | --- | --- | --- |
| Tied | **47.1779%** | **51.0738** | 49.3236% | 49.7261% |
| Diagonal | 42.4462% | 45.8210 | ? | ? |
| Full | **47.3096%** | 50.2746 | **51.2053%** | **51.2090%** |
| Spherical | 42.0459% | 44.2103 | ? | ? |

### 3 _similar_ languages: [HU, PO, RU]

| Covariance | 1 | 2 | 
| ---------- | --- | --- | 
| Tied | **37.5627%** | **40.1607%** | 
| Diagonal | 31.9075% | 30.8366% | 
| Full | **36.7930%** | **40.6198%** | 
| Spherical | **36.9445%** | **40.2981%** | 

### All languages

Results with the single split in `traintestsplit`

Chance = ~4.3478%

Number of Gaussians along rows.

| Gaussians | Tied | Diagonal | 
| ---------- | --- | --- | 
| 1 | 6.8237% | 6.6613% | 
| 2 | 7.3111% | 7.2298% | 
| 4 | 7.5548% | 8.2859% | 
| 8 | 7.1487% | ? | 
