# Natural Language Understanding Lab

Laboratory material for the Natural Language Understanding course of the University of Trento.

## Layout

| Path | Content |
| --- | --- |
| `notebooks/`, `solutions/`, `slides/`, `src/` | 2021-2022 edition |
| `2020-2021/` | 2020-2021 edition: notebooks, solutions and `src/` |

The `2020-2021` and `2021-2022` branches keep each year's original snapshot.

## Labs (2021-2022)

| # | Lab | Summary | Material |
| --- | --- | --- | --- |
| 1 | [Corpus and Lexicon](notebooks/01_corpus_and_lexicon.ipynb) | Corpus statistics, lexicons, frequency lists, cut-offs and stop words; tokenization and sentence segmentation with spaCy and NLTK. | [slides](slides/01_corpus_and_lexicon.pdf) · [solutions](solutions/01_corpus_and_lexicon.ipynb) |
| 2 | [Experimental Methodology](notebooks/02_experimental_methodology.ipynb) | Baselines, data splits, cross-validation and evaluation metrics; text classification with scikit-learn. | [slides](slides/02_experimental_methodology.pdf) · [solutions](solutions/02_experimental_methodology.ipynb) |
| 3 | [N-gram Language Modeling](notebooks/03_ngram_modeling.ipynb) | Counting n-grams, training language models with NLTK, scoring, generation, smoothing and evaluation. | [slides](slides/03_ngram_modeling.pdf) · [solutions](solutions/03_ngram_modeling.ipynb) |
| 4 | [Part-of-Speech Tagging](notebooks/04_sequence_labeling_pos.ipynb) | Sequence labeling with NLTK and spaCy taggers, including rule-based and HMM taggers and their comparison. | [slides](slides/04_sequence_labeling_pos.pdf) · [solutions](solutions/04_sequence_labeling_pos.ipynb) |
| 5 | [Constituency Grammars](notebooks/05_grammars_constituency.ipynb) | CFGs and PCFGs, treebank grammar learning, parsing, sentence generation and parser evaluation. | [slides](slides/05_grammars_constituency.pdf) |
| 6 | [Dependency Grammars](notebooks/06_grammars_dependency.ipynb) | Projective, non-projective, probabilistic and transition-based dependency parsing; spaCy and Stanza parsers. | [slides](slides/06_grammars_dependency.pdf) · [solutions](solutions/06_grammars_dependency.ipynb) |
| 7 | [Shallow Parsing and NER](notebooks/07_shallow_parsing_ner.ipynb) | IOB encoding, named entity recognition with NLTK and spaCy, and CRFs with feature engineering. | [slides](slides/07_sequence_labeling_ner.pdf) · [solutions](solutions/07_shallow_parsing_ner.ipynb) |
| 8 | [Word Sense Disambiguation](notebooks/08_wsd.ipynb) | WordNet, the Lesk algorithm, similarity-based methods and supervised classification. | [slides](slides/08_wsd.pdf) |
| 9 | [Vector Semantics](notebooks/09_vector_semantics.ipynb) | Co-occurrence matrices, TF-IDF, PPMI, cosine similarity, Word2Vec and pre-trained embeddings. | [slides](slides/09_vector_semantics.pdf) |
| 10 | [Neural Sequence Labeling and Classification](notebooks/10_sequence_nn.ipynb) | Slot filling and intent classification with PyTorch LSTMs, with an introduction to Hugging Face. | [slides](slides/10_sequence_nn.pdf) |
| 11 | [Sentiment Analysis](notebooks/11_sentiment_analysis.ipynb) | Supervised and lexicon-based polarity classification (SentiWordNet, VADER) and aspect-based analysis. | [slides](slides/11_sentiment_analysis.pdf) |

## Labs (2020-2021)

These notebooks are grouped by topic; the order is not necessarily the course schedule.

| Lab | Summary | Solutions |
| --- | --- | --- |
| [Corpus and Lexicon](2020-2021/notebooks/corpus.ipynb) | Corpus statistics, lexicon operations and basic pre-processing. | [corpus](2020-2021/solutions/corpus_solutions.ipynb) |
| [Evaluation](2020-2021/notebooks/evaluation.ipynb) | Evaluation types, metrics, data splits and scikit-learn experiments. | |
| [Weighted Finite State Machines](2020-2021/notebooks/wfsm_openfst.ipynb) | Acceptors, transducers and their operations with OpenFST. | |
| [Regular Grammars](2020-2021/notebooks/grammars_thrax.ipynb) | Writing regular grammars with Thrax. | |
| [N-gram Modeling](2020-2021/notebooks/ngram_modeling.ipynb) | N-gram language models implemented in plain Python, with smoothing and cache models. | [n-gram](2020-2021/solutions/ngram_modeling_solutions.ipynb) |
| [N-gram Modeling with OpenGRM](2020-2021/notebooks/ngram_modeling_opengrm.ipynb) | Building and using language models with the OpenGRM command-line tools. | [OpenGRM](2020-2021/solutions/ngram_modeling_opengrm_solutions.ipynb) |
| [Sequence Labeling](2020-2021/notebooks/sequence_labeling.ipynb) | Markov model tagging, POS tagging, shallow parsing and NER. | |
| [Sequence Labeling with CRFs](2020-2021/notebooks/sequence_labeling_crf.ipynb) | Language understanding (tagging) with CRFs and feature engineering. | |
| [Neural Sequence Labeling](2020-2021/notebooks/sequence_labeling_nn.ipynb) | Recurrent neural networks with Keras and pre-trained embeddings. | |
| [Constituency Grammars](2020-2021/notebooks/grammars_nltk_constituency.ipynb) | CFGs, PCFGs, parsing and generation with NLTK. | |
| [Dependency Grammars](2020-2021/notebooks/grammars_nltk_dependency.ipynb) | Dependency parsing with NLTK, spaCy and Stanza, with assignments. | [assignments](2020-2021/solutions/assignment_solutions.ipynb) |
| [Word Sense Disambiguation](2020-2021/notebooks/wsd_nltk.ipynb) | WordNet, Lesk, graph-based and supervised WSD. | |
| [Vector Semantics](2020-2021/notebooks/vector_semantics.ipynb) | Word vectors, similarity and embeddings with gensim and spaCy. | |
| [Sentiment Analysis](2020-2021/notebooks/sentiment_analysis.ipynb) | Supervised, lexicon-based and aspect-based sentiment analysis. | |
| [Shallow Discourse Parsing](2020-2021/notebooks/discourse_parsing.ipynb) | PDTB-style discourse relations and the parsing pipeline. | |

The [assignment solutions](2020-2021/solutions/assignment_solutions.ipynb) also cover a second assignment on evaluation, grouping and compounding.

## Requirements and data

Each notebook lists or imports the libraries it needs. Some need data or tools that are not in this branch:

- **NL2SparQL4NLU** (several 2020-2021 notebooks): <https://github.com/esrel/NL2SparQL4NLU>
- **Intent and slot data** (lab 10): <https://github.com/BrownFortress/IntentSlotDatasets>
- **OpenFST, OpenGRM and Thrax**: command-line tools, installed separately.
