# GMMs + 52 PLPs

## Single gaussian, averaged over all time frames // 3 _distinct_ languages: [AR, MA, HI]
_from miniClassifier.py_

All results with Stratified K-Fold (non-randomized), average over 4 folds. 

- **Tied: 0.466154835441**
- Diagonal: 0.417112083244
- Full: 0.367693739161
- Spherical: 0.417470624915

## Multiple gaussians, all frames used (independently) // 3 _distinct_ languages: [AR, MA, HI]

All results with Stratified K-Fold (non-randomized), average over 4 folds. 

### 1 gaussian

- **Tied**: 0.4717789223
- Diagonal: 0.424462366
- **Full: 0.47309648358**
- Spherical: 0.420459168846

### 2 gaussians

- **Tied: 0.510738157512**
- Diagonal: 0.458209822726 (~5.5 min)
- **Full**: 0.502746294982 (~11 min)
- Spherical: 0.442102586457 (~6 min)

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

Chance = 0.0434783

### 1 gaussian

- Tied: 0.0698482189013
- **Full: 0.0769544478673**

### 2 gaussians

- Tied: 0.0672087482988
- **Full: 0.0781736287677**

### 4 gaussians

- Tied: 
- Full:

### 8 gaussians

- Tied:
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
