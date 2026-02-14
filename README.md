## Ad Hoc Retrieval Using Lexical Semantics

### Project Overview
This repository contains the implementation for NLP Homework Assignment #2 (Spring 2024). The project focuses on implementing and evaluating two distinct approaches for semantic similarity computation and their application in ad hoc information retrieval systems:
Knowledge-Based Approach: Utilizing WordNet lexical database and Wu-Palmer similarity metric
Corpus-Based Approach: Leveraging TF-IDF vectorization and cosine similarity on document collections

#### Learning Objectives
Understand lexical semantic relationships in WordNet (hypernymy/hyponymy hierarchies)
Implement Wu-Palmer similarity algorithm for measuring semantic relatedness between synsets
Design and implement TF-IDF weighting schemes for corpus-based similarity computation
Build a functional ad hoc retrieval system with query-document matching capabilities
Evaluate retrieval performance using standard IR metrics: MAP, MRR, NDCG@k, and Hit Rate
Analyze the impact of preprocessing techniques (stopword removal, stemming, case folding) on retrieval effectiveness

### Repository Structure

```
lexical-semantics/
├── README.md                   # Project documentation
├── Code.ipynb                  # Complete implementation (Jupyter Notebook)
├── data/                       # Dataset directory
│   ├── queries.txt            # Query set for evaluation
│   ├── documents/             # Document collection
│   └── qrels.txt              # Relevance judgments (query-document relevance)
├── requirements.txt           # Python dependencies
├── results/                   # Evaluation outputs and visualizations
│   ├── metrics_comparison.csv
│    └── similarity_heatmaps/
```

### Academic Integrity
This implementation is submitted as part of the academic requirements for NLP course (Spring 2024). All code is original work unless explicitly cited. Dataset sources and external libraries are properly acknowledged in the implementation notebook.