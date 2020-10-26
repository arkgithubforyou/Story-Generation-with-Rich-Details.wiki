# Welcome to the A3_InScriptDataLoaders wiki!

## About
This repository collects all available resources about [InScript](https://www.aclweb.org/anthology/L16-1555/), including various data loaders and some unpublished annotations. These dataloaders fall into two categories.
1. those reformats InScript xmls to more machine accessible forms.
2. AllenNLP data readers.

## Dependencies
see ./wp120200722

## Parsing InScript xmls
`InScript.py` turns the xmls to text files, one token per line, with selected annotations.
1. Set up configurations in InScript.py.
* in lines 271 - 272, specify the scenarios that you need to export.
* in lines 275 - 279, specify the information that you want to include in the output file by setting the relevant value to `True`. Note that the flag for `'content'` marks whether the output should be uncased.
* lines 280 - 281 specify the output folder. Modify if needed.
* in line 285 you can supply a tokenizer. This is intended to work with the WordPiece tokenizer used by many models in the transformer family. The original corpus is already tokenized, but if you want to use a different tokenizer, you can supply it here. The code will tokenizer **each original token** with the new tokenizer and adjust the output accordingly. If an original token with a label is tokenized to more than 1 tokens, only the first one will inherit its labels, the rest will receive dummy placeholder 'X' in the output file. For more details about performing sequence labeling with transformer models' pretrained tokenizers, check [the BERT repository wiki](https://github.com/google-research/bert). Pass `extra_tokenizer=None` if you do not need this.

2. Execute InScript.py with python. 

## AllenNLP dataset readers
`dataset_readers.py` include AllenNLP dataset readers. Unless specifies otherwise, these readers expect files as is produced by InScript.py. Now includes the following readers.
1. `InScriptSequenceLabelingReader` for event / participant detection.

