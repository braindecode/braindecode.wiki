## High-Level Use Cases

###  Application
*Users with little knowledge of deep learning can easily try out deep learning on their EEG decoding task.*
For example, see https://braindecode.github.io/braindecode/notebooks/Trialwise_Decoding.html

### Comparison, Reproduction, Convenience
*Deep Learning EEG researchers can reproduce results, compare models, get useful functionalities.*
Through reproduction code, different models, data iteration methods etc.

### Attract Deep Learning Practitioners to EEG
*Users with little knowledge of EEG can easily try out deep learning on their EEG decoding task.*
Through EEG deep learning examples.


## Package description
| package  |  description | example |
|---|---|---|
|  [datasets](https://github.com/braindecode/braindecode/tree/b0cff5a4b1ca36d5d4097024878066dbfb07328c/braindecode/datasets)  | Loading code or meta info for specific datasets  | BCI Competition IV 2a loading code and sensor positions  |  
|  [datautil](https://github.com/braindecode/braindecode/tree/b0cff5a4b1ca36d5d4097024878066dbfb07328c/braindecode/datautil) |  Data iteration, train/valid/test splitting, some trial cutting, signal processing | Create mini-batches that are class-balanced, create mini-batches from time windows (crops) on an EEG trial with correct overlap  | 
| [experiments](https://github.com/braindecode/braindecode/tree/b0cff5a4b1ca36d5d4097024878066dbfb07328c/braindecode/experiments)  |  Run deep learning experiments: training loop, monitoring/metrics, stopping criteria, etc. | Experiment class that implements whole training loop  |
|[mne_ext](https://github.com/braindecode/braindecode/tree/b0cff5a4b1ca36d5d4097024878066dbfb07328c/braindecode/mne_ext)|Some signal processing and utility functions we needed in braindecode|Resampling with a different library, concatenating raw arrays with events|
|[models](https://github.com/braindecode/braindecode/tree/b0cff5a4b1ca36d5d4097024878066dbfb07328c/braindecode/models)|Collection of models and simpler deep learning experiment/training loop|Deep4 model, EEGNet model|
|[torch_ext](https://github.com/braindecode/braindecode/tree/b0cff5a4b1ca36d5d4097024878066dbfb07328c/braindecode/torch_ext)|Some deep learning classes/functions we needed in braindecode|AdamW optimizer, Cosine annealing, Expression (Lambda) module|
|[visualization](https://github.com/braindecode/braindecode/tree/b0cff5a4b1ca36d5d4097024878066dbfb07328c/braindecode/visualization)|EEG deep learning visualizations |Amplitude perturbation visualization|
