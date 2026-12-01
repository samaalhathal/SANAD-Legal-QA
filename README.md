# SANAD-Legal-QA

Resources and implementation materials for **SANAD Legal**, a research prototype for Arabic legal question answering over selected Saudi laws.

## Overview

This repository accompanies the study **Developing Arabic Legal Resources and a Question-Answering System for Saudi Laws (SanadLegal) Using AMR and Deep Learning**. The project focuses on building reviewed Arabic legal resources and examining how they can support retrieval and answer generation for Saudi legal provisions.

The study covers the complete Saudi Civil Service Law (CSL), consisting of 43 articles, and 148 articles from the first eight chapters of the Saudi Labor Law (LL). The legal provisions are represented using Abstract Meaning Representation (AMR)-based semantic graphs. The graphs describe important concepts and relations in the provisions, including participants, actions, conditions, and exceptions.

## Data and Resources

The repository contains:

- AMR graph files for the selected CSL and LL provisions.
- Gold and Silver question-answer data used for development and evaluation.
- Compressed datasets containing the original annotation resources.
- A legal-expert annotation guide and an example of the annotation format.
- The prompt used to create the Arabic legal questions.
- A sample legal review file for selected system outputs.

The Gold data were prepared with direct legal review for the CSL collection. The Silver data were prepared for the LL collection with a different level of supervision and were evaluated separately. The two collections should therefore not be treated as identical datasets.

## Retrieval and Answer Generation

The final system uses hybrid article retrieval. Dense semantic representations are produced with CAMeLBERT-mix and indexed using FAISS. The retrieval score combines embedding similarity, keyword matching, and approximate stem matching. The selected legal article is then used as the source context for answer generation.

AraBART was adapted to the legal domain using verified Arabic legal question-answer data. AraT5 was used in the question-generation stage. The repository also provides the main implementation and research notebooks when available in the corresponding folders.

## Trained Models

The trained and domain-adapted models used in the project are hosted on Hugging Face:

- **AraBART-Legal-QA** — AraBART adapted for Arabic legal answer generation: [Hugging Face model](https://huggingface.co/samafahaad/AraBART-Legal-QA)
- **AraT5-Legal-Expert-QG** — AraT5 used for Arabic legal question generation: [Hugging Face model](https://huggingface.co/samafahaad/AraT5-Legal-Expert-QG)

## Repository Structure

```text
data/
 amr_graphs/ AMR graph resources for CSL and LL
 question_answer_data/ Gold and Silver QA data
 legal_review/ Annotation and legal-review resources
prompts/ Prompts used during data creation
documentation/ Annotation guidance and related documentation
examples/ Examples of the data and annotation format
README.md Project description and resource guide
```

## Research Use

The files are provided to support research on Arabic legal NLP, AMR-based legal representation, hybrid retrieval, and legal question answering. Please cite the related thesis when using these resources in academic work.

## Important Note

SANAD Legal is a research prototype and is not a substitute for official legal sources, professional legal advice, or an official interpretation of Saudi law. Users should consult the current official versions of the relevant laws and qualified legal professionals.
