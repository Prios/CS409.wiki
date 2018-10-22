# Basic character based model

## Basic architecture

### File Manager

open train / test files and save newly pre-processed files

### Preprocessor

preprocess input text files in a format that the model can understand
* categorical data -> indexes
* all set to utf-8 encoding
* tabs and spacing sorted

### Tokenizer
each character is translated into indexes

### Sequencer
each comments are translated into sequence of tokens

### Padding adder
all comments are added padding so that input length is the same

### Model
basic model

![](https://i.imgur.com/u5PXi2s.png)

## Data used

* 150000 train data
* 30000 test data

## Results

![](https://i.imgur.com/txNbysj.png)

## Related Code

https://github.com/Prios/CS409/blob/char-model-basic/char_based_model_0.1.ipynb