# Complete question–answer data

[Repository home](../../) · [All data](../) · [AMR graphs](../amr_graphs/) · [Question-generation prompt](../../prompts/) · [Trained models](../../README.md#trained-models)

These are the complete original question–answer CSV files, not shortened samples.

| Dataset | Rows, excluding header | Browse | Download |
|---|---:|---|---|
| Gold — CSL | 275 | [gold_qa_COMPLETE.csv](gold_qa_COMPLETE.csv) | [CSV](gold_qa_COMPLETE.csv?raw=true) |
| Silver — LL | 1,105 | [silver_qa_COMPLETE.csv](silver_qa_COMPLETE.csv) | [CSV](silver_qa_COMPLETE.csv?raw=true) |

Both files contain the following six columns:

```text
article_id, article_no, regulation_name, article_text, question, answer
```

Gold and Silver reflect different levels of direct human supervision during resource construction. The number of question–answer rows is different from the number of legal articles.
