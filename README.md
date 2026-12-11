# SANAD Legal - Arabic legal resources and question answering

Research resources for selected Saudi laws, developed for the thesis *Developing Arabic Legal Resources and a Question-Answering System for Saudi Laws (SanadLegal) Using AMR and Deep Learning*.

[Browse data](data/) · [Prompts](prompts/) · [Documentation](documentation/) · [Examples](examples/) · [Trained models](#trained-models) · [Download all files](https://github.com/samaalhathal/SANAD-Legal-QA/archive/refs/heads/main.zip)

## Study scope

The study covers the complete Civil Service Law (CSL), with 43 articles, and the first eight chapters of the Labor Law (LL), with 148 articles. Its resources include annotated datasets, AMR-based legal semantic graphs, and Arabic question–answer data.

The Gold and Silver labels reflect different levels of direct human supervision during resource construction. The Gold annotation archive contains expert annotations for CSL. The Silver annotation archive contains LLM annotations for LL, the two archives do not represent the same annotation or review process.

## Resource catalog

Each original resource has one location below. Original filenames and file contents are preserved.

| Resource | Contents | Browse | Download |
|---|---|---|---|
| Gold annotations | CSL annotations by experts | [Folder](data/annotations/) | [ZIP](data/annotations/Gold%20Dataset%20Civil_Service%20%28annotations%20by%20experts%29.zip?raw=true) |
| Silver annotations | LL annotations by an LLM | [Folder](data/annotations/) | [ZIP](data/annotations/Silver%20Dataset%20Labor%20Law%20%28annotations%20by%20LLM%29.zip?raw=true) |
| CSL AMR graphs | AMR-based semantic graphs for CSL | [JSON](data/amr_graphs/CSL_AMR_graphs_v5.json) | [JSON](data/amr_graphs/CSL_AMR_graphs_v5.json?raw=true) |
| LL AMR graphs | AMR-based semantic graphs for the covered LL articles | [JSON](data/amr_graphs/LL_AMR_graphs_v5.json) | [JSON](data/amr_graphs/LL_AMR_graphs_v5.json?raw=true) |
| Gold question–answer data | Complete CSV, 275 question–answer rows | [CSV](data/question_answer_data/gold_qa_COMPLETE.csv) | [CSV](data/question_answer_data/gold_qa_COMPLETE.csv?raw=true) |
| Silver question–answer data | Complete CSV, 1,105 question–answer rows | [CSV](data/question_answer_data/silver_qa_COMPLETE.csv) | [CSV](data/question_answer_data/silver_qa_COMPLETE.csv?raw=true) |
| Legal-review workbook | Lawyer comments and answer-generation training data | [Folder](data/legal_review/) | [XLSX](data/legal_review/Lawyer%20comments-%20training%20data%20of%20answer%20generation.xlsx?raw=true) |
| Question-generation prompt | Original prompt document used to create legal questions | [Folder](prompts/) | [DOCX](prompts/The%20Prompt%20Used%20to%20Create%20Legal%20Questions.docx?raw=true) |
| Expert lawyer guide | Arabic guide for the Saudi legal representation project | [PDF](documentation/دليل_المحامي_الخبير_لمشروع_تمثيل_القانون_السعودي.pdf) | [PDF](documentation/دليل_المحامي_الخبير_لمشروع_تمثيل_القانون_السعودي.pdf?raw=true) |
| Execution example | Original example workbook | [Folder](examples/) | [XLSX](examples/مثال_التنفيذ.xlsx?raw=true) |

Row counts exclude the CSV header. Both QA files use these columns:

```text
article_id, article_no, regulation_name, article_text, question, answer
```

## Trained models

The model weights are hosted on Hugging Face rather than duplicated in this repository.

| Task | Public model |
|---|---|
| Answer generation | [samafahaad/AraBART-Legal-QA](https://huggingface.co/samafahaad/AraBART-Legal-QA) |
| Question generation | [samafahaad/AraT5-Legal-Expert-QG](https://huggingface.co/samafahaad/AraT5-Legal-Expert-QG) |

Open each model page for its model files and available documentation.

## System described in the study

SANAD Legal uses article-level hybrid retrieval. It combines CAMeLBERT-mix embeddings indexed with FAISS, keyword matching, and approximate stem matching. AraBART generates an answer from the highest-ranked legal article, while AraT5 supports question generation.

This repository contains the research resources listed above. It does not currently contain the system implementation code or training notebooks.

## Repository structure

```text
SANAD-Legal-QA/
├── README.md
├── data/
│   ├── README.md
│   ├── amr_graphs/
│   │   ├── README.md
│   │   ├── CSL_AMR_graphs_v5.json
│   │   └── LL_AMR_graphs_v5.json
│   ├── annotations/
│   │   ├── README.md
│   │   ├── Gold Dataset Civil_Service (annotations by experts).zip
│   │   └── Silver Dataset Labor Law (annotations by LLM).zip
│   ├── legal_review/
│   │   ├── README.md
│   │   └── Lawyer comments- training data of answer generation.xlsx
│   └── question_answer_data/
│       ├── README.md
│       ├── gold_qa_COMPLETE.csv
│       └── silver_qa_COMPLETE.csv
├── documentation/
│   ├── README.md
│   └── دليل_المحامي_الخبير_لمشروع_تمثيل_القانون_السعودي.pdf
├── examples/
│   ├── README.md
│   └── مثال_التنفيذ.xlsx
└── prompts/
    ├── README.md
    └── The Prompt Used to Create Legal Questions.docx
```

## Access and use

Use the catalog to browse individual resources or download the original files. For the entire repository, use the download link above or GitHub's **Code → Download ZIP**. Extract the annotation ZIP archives locally before opening their contents. Download Word and Excel files to open them in a compatible application.

The resources and system are intended for research and education. They are not legal advice or a substitute for checking the applicable law and official sources.
