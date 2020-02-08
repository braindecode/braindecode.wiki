This page lists variable naming conventions.

## Conventions
* Objects that modify continuous or windowed data are called "transforms" and should be put under `/braindecode/datautils/transforms.py`

## To be discussed/decided
* To indicate a variable that specifies an index/counter, e.g., the index of a trial, should we prefix with i(=i_trial) or with idx=idx_trial?
* Use n_xxx to denote cardinalities (n_samples, n_features, n_epochs etc.)
* "windows, annotation/segment" vs "supercrops, trials"
* `import torch` vs. `import torch as th`