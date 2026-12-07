# Assignment 1: Detecting Scientific Conflicts with Prompting

Engineering with Generative AI, Winter Semester 2026/27.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hanieveysian/Gen_AI_Assignment/blob/main/Assignment1_Prompting.ipynb)

`Assignment1_Prompting.ipynb` gives an LLM the abstracts of two papers, asks it to identify the scientific conflict between them, and saves its answer as JSON (`conflicting_claim`, `conflict_type`, `explanation`). It compares three prompting strategies (zero-shot, few-shot, Chain-of-Thought) on three paper pairs with the same model and settings, so that differences in the results come from the prompts.

- **Model:** OpenAI's open-weight `gpt-oss-120b` on the Groq API (free tier), with `gpt-oss-20b` as fallback; temperature 0.
- **Input:** the two abstracts of each pair (`inputs/`), labelled Paper A and Paper B.
- **Output:** one JSON file per pair and strategy (`outputs/`).

## Paper pairs

| Pair | Paper A | Paper B | Conflict type (gold) |
|---|---|---|---|
| 1. Do managers trust algorithms? | Dietvorst, Simmons & Massey (2015), *Algorithm Aversion* ([PDF](https://faculty.wharton.upenn.edu/wp-content/uploads/2016/11/20-Dietvorst-Simmons-Massey-2015.pdf)) | Logg, Minson & Moore (2019), *Algorithm Appreciation* ([PDF](https://escholarship.org/content/qt9v38k9m6/qt9v38k9m6.pdf)) | methodological_disagreement |
| 2. Who benefits from generative AI at work? | Noy & Zhang (2023), *Experimental Evidence on the Productivity Effects of Generative AI* ([PDF](https://economics.mit.edu/sites/default/files/inline-files/Noy_Zhang_1_0.pdf)) | Otis et al. (2024), *The Uneven Impact of Generative AI on Entrepreneurial Performance* ([PDF](https://escholarship.org/content/qt0fb001r8/qt0fb001r8.pdf)) | definition_scope_mismatch |
| 3. How big are AI's productivity gains? | Dell'Acqua et al. (2023), *Navigating the Jagged Technological Frontier* ([PDF](https://mitsloan.mit.edu/sites/default/files/2023-10/SSRN-id4573321.pdf)) | Humlum & Vestergaard (2025), *Large Language Models, Small Labor Market Effects* ([PDF](https://bfi.uchicago.edu/wp-content/uploads/2025/04/BFI_WP_2025-56-3.pdf)) | effect_size_disagreement |

Full bibliographic details, evidence locations and reference explanations are in each pair's gold-label file. The PDFs are linked rather than stored here, because not all of them may be redistributed.

## Folder layout

```
Assignment1_Prompting.ipynb    the code (prompts, model calls, evaluation)
report/                        the 2-page report (PDF and Word)
requirements.txt               Python packages
inputs/                        pairN_paper_a.txt / pairN_paper_b.txt: abstracts given to the model
Pair 1 .../Gold_Label_1.JSON   gold labels, one folder per pair
Pair 2 .../Gold_Label_2.json
Pair 3 .../Gold_Label_3.json
outputs/                       created by the notebook
  pairN_<strategy>.json          model answer per pair and strategy (9 files)
  raw/                           the model's unedited answers
  results_table.csv              comparison with the gold labels, one row per pair and strategy
```

## How to run

You need a free Groq API key from https://console.groq.com (API Keys).

### In Google Colab (recommended)

1. Click the **Open in Colab** badge at the top of this page.
2. Add the key: 🔑 **Secrets** → **Add new secret** → name `GROQ_API_KEY` → paste the key → switch on **Notebook access**.
3. **Runtime → Run all.** The notebook downloads the repository, runs 9 model calls (about a minute) and writes `outputs/`. The last cell downloads `outputs.zip`.

### Locally (Jupyter or VS Code)

```
pip install -r requirements.txt
```
Set the key as an environment variable (`$env:GROQ_API_KEY = "your-key"` in PowerShell), or paste it when the notebook asks. Open `Assignment1_Prompting.ipynb` from this folder and run all cells.

## Evaluation

`outputs/results_table.csv` compares each answer with the gold label. The conflict type is checked automatically (`type_correct`), together with whether the answer had the required JSON format (`format_ok`). The columns `claim_correct` and `explanation_score_1_to_5` were scored by hand: whether the conflicting claim is correct, and the explanation from 1 (wrong) to 5 (as good as the gold explanation).

| Strategy | Valid JSON | Type correct | Claim correct | Mean explanation score |
|---|---|---|---|---|
| Zero-shot | 3/3 | 0/3 | 3/3 | 3.0 |
| Few-shot | 3/3 | 0/3 | 1.5/3 | 2.0 |
| Chain-of-Thought | 3/3 | 0/3 | 3/3 | 3.3 |

Results are from one run with `openai/gpt-oss-120b` on the Groq API at temperature 0.
