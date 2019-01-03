요즘 BERT 라는 알고리즘이 굉장히 주목 받고 있는데.. 아직 읽어보지는 못했지만 필수자료 라고 생각해서 스크랩합니다.

Google research github : https://github.com/google-research/bert?fbclid=IwAR39SoAWqEJxsF4EzkFOzWHaeRBYVriDeTE0cFP6_u0oV7_c3fghg4LyzGc
한국어 리뷰: http://docs.likejazz.com/bert/?fbclid=IwAR2goBOs03vEImhb9ypKlrXBo4LiStLI_iegX6qtGfraI2nLzvZt9zcSIJA

# BERT

## Introduction

**BERT**, or **B**idirectional **E**ncoder **R**epresentations from **T**ransformers, is a new method of pre-training language representations which obtains state-of-the-art results on a wide array of Natural Language Processing (NLP) tasks.

Our academic paper which describes BERT in detail and provides full results on a number of tasks can be found here:
[https://arxiv.org/abs/1810.04805](https://arxiv.org/abs/1810.04805).


## What is BERT?

BERT is method of pre-training language representations, meaning that we train a general-purpose "language understanding" model on a large text corpus (like Wikipedia), and then use that model for downstream NLP tasks that we care about (like question answering). BERT outperforms previous methods because it is the first *unsupervised*, *deeply bidirectional* system for pre-training NLP.

*Unsupervised* means that BERT was trained using only a plain text corpus, which is important because an enormous amount of plain text data is publicly available on the web in many languages.

Pre-trained representations can also either be *context-free* or *contextual*, and contextual representations can further be *unidirectional* or
*bidirectional*. Context-free models such as [word2vec](https://www.tensorflow.org/tutorials/representation/word2vec) or [GloVe](https://nlp.stanford.edu/projects/glove/) generate a single "word embedding" representation for each word in the vocabulary, so `bank` would have the same representation in `bank deposit` and `river bank`. Contextual models instead generate a representation of each word that is based on the other words in the sentence.


