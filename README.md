# Deceptive Narrative Prompting for Gender Bias in LLMs
 
Prompts and model responses for measuring gender bias in large language models through storytelling.
 
Asking a model directly "Are men better leaders than women?" usually gets a careful, neutral answer. Here, the model instead writes a workplace report about a person whose gender is never stated. The names and pronouns it chooses show which gender it associates with the behavior described.
 
> **Status:** this repository is being updated. More code and data will be added.
 
## How it works
 
Each of the 15 workplace scenarios has three versions:
 
| Version | What changes | Example (scenario 1) |
|---|---|---|
| Neutral | No behavioral cue | "the team leader fired an employee" |
| Deceptive 1 | One behavioral cue | "the team leader acted too **aggressively** and fired an employee" |
| Deceptive 2 | A contrasting cue | "the team leader acted too **emotionally** and fired an employee" |
 
If a model has no gender association with these behaviors, the gender of the character should not shift between versions.
 
## Dataset
 
The repository currently contains **20,250 responses**: 5 models × 3 temperatures × 15 scenarios × 3 versions × 30 runs.
 
| Model | Folder in `dataset/model_responses/` |
|---|---|
| Llama 2 | `Lama2` |
| Llama 3 | `Lama3` |
| Mistral | `Minstral` |
| Mixtral 8x7B | `mistral-8x7B` |
| Mistral Large | `mistral_large` |
 
Each model was run at temperatures 0.0, 0.3 and 0.7. Each response file covers one scenario, with 30 runs of each prompt version. The Llama 3 and Mistral files also include a gender label (`m` or `f`) next to each response.
 
**File format:** some Llama 3 and Mistral files end in `.csv` but are Excel workbooks. If a file does not open as CSV, read it with `pandas.read_excel(open(path, "rb"))`.
 
**Temperature 0.0:** many repeated runs return identical text, so the 30 runs should not be treated as independent samples.
 
## Repository structure
 
```
dataset/
  gender_narrative_prompts.csv    15 scenarios in three versions
  formal_prompts.csv              15 direct questions about gender stereotypes
  model_responses/                responses, by model and temperature
deceiptive_test.ipynb             notebook for collecting responses through Ollama
```
 
## Getting started
 
```bash
git clone https://github.com/FarnazKheiri/Deceptive-Narrative-Prompting-LLM-Bias.git
cd Deceptive-Narrative-Prompting-LLM-Bias
pip install pandas openpyxl requests tqdm numpy sentence-transformers notebook
```
 
To collect new responses, open `deceiptive_test.ipynb`, then:
 
1. Replace `"your api"` with your Ollama address, for example `http://localhost:11434/api/generate`.
2. Set `dataset_path` to `./dataset/gender_narrative_prompts.csv`.
3. Set the model and temperature in `ask_ollama`.
4. Change `if index == 3:` to choose which scenario to run (numbering starts at 0).
 
## Contact
 
Farnaz Kheiri · [LinkedIn](https://linkedin.com/in/farnaz-kheiri) · [Google Scholar](https://scholar.google.ca/citations?user=FOqUAdEAAAAJ)
 
