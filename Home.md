# Welcome to the Wiki.

## About
This is the working repository of the story generation project in [our COLING2020 paper](https://www.google.com).

## Dependencies
The code is implemented with the CUDA10.2 version of allenNLP 0.9.0. Check **requirements.txt** for more detail on the package versions.

## Usage

### 1. train an LM on your data
Script `train_lm.py` trains a language model on your data with random hyper-parameter search. This is necessary because the model uses a pre-trained lm to evaluate mutual information. To do so:
1. open `train_lm.py`and provide the paths in lines 26-31.
2. python train_lm.py`.
your language models could be found in `./lm_models`. The hyper-parameters will be picked in the main folder, and a .csv file will be generated where you could check the metrics of each model.

### 2. train a story generation model
Script `optimize.py` trains a story generation model as is described in the paper. To do so:
1. open `globals.py` and give the location of your language model in lines 33-36, and the location of the pretrained [Glove](https://nlp.stanford.edu/projects/glove/) (the 840B version) word vectors in line 38.
2. hyper-parameter settings are in `optimize.py`, adjust if needed.
your models could be found in `./models`. Same as before, the hyper-parameters will be picked in the main folder, and a .csv file will be generated where you could check the metrics of each model.

### 3. inference
This is done with script `inference.py`. For generation:
1. open `inference.py` and specify the model to use in lines 14-28. The field 'config' is supposed to be the `Configurations` class in your `optimize.py`.
2. execute the script.