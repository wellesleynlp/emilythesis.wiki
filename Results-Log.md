# GMMs + 52 PLPs

## Averaged over all time frames // 3 _distinct_ languages: [AR, MA, HI]

_from `miniClassifier.py`_

Results with Stratified K-Fold (non-randomized), average over 4 folds. 

| Covariance | Accuracy |
------------ |----------|
| Tied | **46.6155%** |
| Diagonal | 41.7112% |
| Full | 36.7694% |
| Spherical | 41.7471% |

## All frames used (independently) // 3 _distinct_ languages: [AR, MA, HI]

_from `gmmClassifier.py`_

Results with Stratified K-Fold (non-randomized), average over 4 folds. 

Number of Gaussians along columns.

| Covariance | 1 | 2 |
| ---------- | --- | --- |
| Tied | **47.1779%** | **51.0738** |
| Diagonal | 42.4462% | **45.8210** |
| Full | **47.3096%** | **50.2746** |
| Spherical | 42.0459% | **44.2103** |

### 4 gaussians

- Tied: 0.493235977913 (19 min)
- Diagonal:
- **Full: 0.512053182214** (24 min)
- Spherical:

### 8 gaussians

- Tied: 0.497260970648 (31 min)
- Diagonal:
- **Full: 0.512089508864** (45 min)
- Spherical:

## Multiple gaussians // 3 _similar_ languages: [HU, PO, RU]

All results with Stratified K-Fold (non-randomized), average over 4 folds. 

### 1 gaussian

- **Tied: 0.375626589855**
- Diagonal: 0.319074517432
- Full: 0.367929821936
- **Spherical**: 0.369444860093

### 2 gaussians 

- Tied: 0.401606688613
- Diagonal: 0.308366377375
- **Full: 0.406198563519**
- Spherical: 0.402981445459

## Multiple gaussians // all languages

All results with the single split in `traintestsplit`

Chance = 4.3478%

### 1 gaussian

- Tied: 6.8237%
- Full: 6.6613%

### 2 gaussians

- Tied: 7.3111%
- Full: 7.2298%

### 4 gaussians

- Tied: 7.5548%
- Full: 8.2859%

### 8 gaussians

- Tied: 7.1487%
- Full:

### 16 gaussians

- Tied:
- Full:

### 32 gaussians

- Tied:
- Full:

### 64 gaussians

- Tied:
- Full:

### 128 gaussians

- Tied:
- Full:

### 256 gaussians

- Tied:
- Full:

### 512 gaussians

- Tied:
- Full:

### 1024 gaussians

- Tied:
- Full:
