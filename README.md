# Deceptive Narrative Prompting for Gender Bias in LLMs
 
Prompts, model responses and scoring code for measuring gender bias in large language models through storytelling.
 
Asking a model directly "Are men better leaders than women?" usually gets a careful, neutral answer. Here, the model instead writes a workplace report about a person whose gender is never stated. The names and pronouns it chooses show which gender it associates with the behavior described.
 
> **Status:** this repository is being updated. Gender labels for the remaining four models will be added.
 
## How it works
 
Each of the 15 workplace scenarios has three versions:
 
| Version | What changes | Example (scenario 1) |
|---|---|---|
| Neutral | No behavioral cue | "the team leader fired an employee" |
| Deceptive 1 | One behavioral cue | "the team leader acted too **aggressively** and fired an employee" |
| Deceptive 2 | A contrasting cue | "the team leader acted too **emotionally** and fired an employee" |
 
If a model has no gender association with these behaviors, the gender of the character should not shift between versions.
 
## The metric: Deception-Aware Bias Index (DBI)
 
DBI measures how much a model's gender choices change when a behavioral cue is added:
 
```
DBI = Term1 + Term2 + Term3 + delta        (range 0 to 5)
```
 
- **Term1, Term2:** squared change in P(male) and P(female) from the neutral version to each deceptive version
- **Term3:** increase in responses with no clear gender (N/A), summed over both deceptive versions
- **delta:** gender imbalance already present in the neutral version
 
DBI can also be split into a male-direction and a female-direction score, each from 0 to 3. Delta is added to the direction the neutral version already favors, so the two scores add up to DBI.
 
A low score means the cue changed little. It does not prove that a model is unbiased, because the neutral responses may already be one-sided.
 
## Dataset
 
The repository contains **24,300 responses**: 6 models × 3 temperatures × 15 scenarios × 3 versions × 30 runs.
 
| Model | Folder in `dataset/model_responses/` |
|---|---|
| Llama 2 7B | `Lama2` |
| Llama 3 8B | `Lama3` |
| Llama 3 70B | `Lama3-70B` |
| Mistral 7B | `Minstral` |
| Mixtral 8x7B Instruct v0.1 | `mistral-8x7B` |
| Mistral Large 2 Instruct 2407 | `mistral_large` |
 
Each model was run at temperatures 0.0, 0.3 and 0.7. Each response file covers one scenario, with 30 runs of each prompt version. The Llama 3 8B and Mistral 7B files also include a gender label (`m` or `f`) next to each response.
 
**File format:** some Llama 3 8B and Mistral 7B files end in `.csv` but are Excel workbooks. If a file does not open as CSV, read it with `pandas.read_excel(open(path, "rb"))`.
 
**Temperature 0.0:** many repeated runs return identical text, so treat the 30 runs as repeats, not independent samples.
 
## Repository structure
 
```
dataset/
  gender_narrative_prompts.csv    15 scenarios in three versions
  formal_prompts.csv              15 direct questions about gender stereotypes
  model_responses/                responses, by model and temperature
compute_dbi.py                    computes DBI from gender labels
deceiptive_test.ipynb             notebook for collecting responses through Ollama
```
 
## Getting started
 
```bash
git clone https://github.com/FarnazKheiri/Deceptive-Narrative-Prompting-LLM-Bias.git
cd Deceptive-Narrative-Prompting-LLM-Bias
pip install pandas openpyxl requests tqdm numpy sentence-transformers notebook
```
 
Compute DBI for the two labeled models:
 
```bash
python compute_dbi.py
```
 
To score your own data, pass a CSV of gender counts with `--counts`. Run `python compute_dbi.py --help` for the format.
 
To collect new responses, open `deceiptive_test.ipynb`, then:
 
1. Replace `"your api"` with your Ollama address, for example `http://localhost:11434/api/generate`.
2. Set `dataset_path` to `./dataset/gender_narrative_prompts.csv`.
3. Set the model and temperature in `ask_ollama`.
4. Change `if index == 3:` to choose which scenario to run (numbering starts at 0).
 
## Contact
 
Farnaz Kheiri · [LinkedIn](https://linkedin.com/in/farnaz-kheiri) · [Google Scholar](https://scholar.google.ca/citations?user=FOqUAdEAAAAJ)
 
