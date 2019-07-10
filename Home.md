# MMWR Python ReadMe
2019-07-08

This folder contains results of explorations carried out by Sam Prausnitz-Weinbaum under guidance from Chad Heilig. Sam's work continues and extends earlier efforts by Matt Maenner and Scott Lee, in 3 directions: (1) use Python to harvest and preprocess all MMWR HTML files from 1982 to present, (2) train latent Dirichlet allocation topic models on the updated MMWR corpus, and (3) train word2vec and doc2vec distributional representations (also known as embeddings) on the MMWR corpus. This readme file links to a PowerPoint presentation and visual products from the topic and embedding models. All visual products are best viewed using Google Chrome; Mozilla Firefox and might also render well, but Microsoft Internet Explorer and Edge might not.

* Text as data: making MMWR computable (text-as-data-mmwr-20190708-present.pptx)
* Latent Dirichlet allocation models produced using gensim and pyLDAvis
  * [9-topic model](https://github.com/cmheilig/MMWR-Python/blob/master/pyLDAvis/vis09.html)
  * 10-topic model
  * 11-topic model
  * 12-topic model
  * 13-topic model
  * zip archive containing all 5 topic models
* Word and document embeddings produced using gensim and TensorFlow Embedding Projector
  * MMWR word2vec embedding projector
  * MMWR doc2vec embedding projector