# AnswerSurvivalRAG

Budget-constrained multi-hop RAG packing experiments with offline evaluation support.

## Architecture diagram

```mermaid
flowchart TD

subgraph group_data["Data"]
  node_dataset_adapter["Dataset adapter"]
end

subgraph group_retrieval_and_packing["Retrieval and packing"]
  node_retriever["Retriever<br/>[retrieve.py]"]
  node_budget_packers["Budget packers<br/>[pack.py]"]
end

subgraph group_evaluation["Evaluation"]
  node_evaluation_runner["Evaluation runner<br/>[evaluate.py]"]
  node_reader["Reader<br/>[reader.py]"]
  node_answer_metrics["Answer metrics<br/>[metrics.py]"]
  node_qualitative_examples["Qualitative examples<br/>[qualitative.py]"]
end

subgraph group_analysis["Analysis"]
  node_budget_sweep["Budget sweep<br/>[sweep.py]"]
  node_significance_tests["Significance tests<br/>[significance.py]"]
  node_result_summarizer["Result summarizer"]
  node_percentile_loader["Percentile loader<br/>[percentiles.py]"]
  node_comparison_plots["Comparison plots<br/>[plot.py]"]
  node_result_tables["Result tables<br/>[tables.py]"]
  node_cross_method_plots["Cross-method plots<br/>[compare_plots.py]"]
end

node_experimenter(("Experimenter"))
node_hugging_face_datasets{{"Hugging Face datasets"}}

node_experimenter -->|"runs evaluation"| node_evaluation_runner
node_experimenter -->|"sweeps budgets"| node_budget_sweep
node_experimenter -->|"inspects examples"| node_qualitative_examples
node_evaluation_runner -->|"loads examples"| node_dataset_adapter
node_evaluation_runner -->|"retrieves candidates"| node_retriever
node_evaluation_runner -->|"packs context"| node_budget_packers
node_budget_packers -.->|"builds context"| node_reader
node_evaluation_runner -->|"scores answers"| node_answer_metrics
node_evaluation_runner -.->|"tests significance"| node_significance_tests
node_evaluation_runner -.->|"summarizes results"| node_result_summarizer
node_budget_sweep -->|"loads all budgets"| node_comparison_plots
node_result_summarizer -.->|"renders tables"| node_result_tables
node_comparison_plots -.->|"loads budgets"| node_percentile_loader
node_cross_method_plots -.->|"compares methods"| node_comparison_plots
node_dataset_adapter -->|"downloads datasets"| node_hugging_face_datasets

click node_dataset_adapter "https://github.com/aaravhmodi/rag-packing/blob/main/datasets_adapter.py"
click node_retriever "https://github.com/aaravhmodi/rag-packing/blob/main/retrieve.py"
click node_budget_packers "https://github.com/aaravhmodi/rag-packing/blob/main/pack.py"
click node_evaluation_runner "https://github.com/aaravhmodi/rag-packing/blob/main/evaluate.py"
click node_reader "https://github.com/aaravhmodi/rag-packing/blob/main/reader.py"
click node_answer_metrics "https://github.com/aaravhmodi/rag-packing/blob/main/metrics.py"
click node_qualitative_examples "https://github.com/aaravhmodi/rag-packing/blob/main/qualitative.py"
click node_budget_sweep "https://github.com/aaravhmodi/rag-packing/blob/main/sweep.py"
click node_significance_tests "https://github.com/aaravhmodi/rag-packing/blob/main/significance.py"
click node_result_summarizer "https://github.com/aaravhmodi/rag-packing/blob/main/summarize_results.py"
click node_percentile_loader "https://github.com/aaravhmodi/rag-packing/blob/main/percentiles.py"
click node_comparison_plots "https://github.com/aaravhmodi/rag-packing/blob/main/plot.py"
click node_result_tables "https://github.com/aaravhmodi/rag-packing/blob/main/tables.py"
click node_cross_method_plots "https://github.com/aaravhmodi/rag-packing/blob/main/compare_plots.py"

classDef toneNeutral fill:#f8fafc,stroke:#334155,stroke-width:1.5px,color:#0f172a
classDef toneBlue fill:#dbeafe,stroke:#2563eb,stroke-width:1.5px,color:#172554
classDef toneAmber fill:#fef3c7,stroke:#d97706,stroke-width:1.5px,color:#78350f
classDef toneMint fill:#dcfce7,stroke:#16a34a,stroke-width:1.5px,color:#14532d
classDef toneRose fill:#ffe4e6,stroke:#e11d48,stroke-width:1.5px,color:#881337
classDef toneIndigo fill:#e0e7ff,stroke:#4f46e5,stroke-width:1.5px,color:#312e81
classDef toneTeal fill:#ccfbf1,stroke:#0f766e,stroke-width:1.5px,color:#134e4a
class node_dataset_adapter toneBlue
class node_retriever,node_budget_packers toneAmber
class node_evaluation_runner,node_reader,node_answer_metrics,node_qualitative_examples toneMint
class node_budget_sweep,node_significance_tests,node_result_summarizer,node_percentile_loader,node_comparison_plots,node_result_tables,node_cross_method_plots toneRose
class node_experimenter,node_hugging_face_datasets toneIndigo
```

Drawn from the code by [GitDiagram](https://gitdiagram.com/aaravhmodi/rag-packing), where you can explore it.

## Setup

```bash
pip install -r requirements.txt
python -m spacy download en_core_web_sm
```

## Run

```bash
# Evaluate all 4 methods on 200 HotpotQA validation questions, 160-token budget
python evaluate.py --dataset hotpotqa --budget 160 --n_questions 200

# Other datasets: squad, triviaqa, 2wikimultihopqa
python evaluate.py --dataset squad --budget 160 --n_questions 200

# Offline: evaluate from a local export instead of downloading from Hugging Face
python evaluate.py --dataset hotpotqa --budget 160 --n_questions 200 --data_file data/hotpot_qa_validation.jsonl

# Generate the single-run figures (per method: AIC/F1/EM/tokens with CI, failure modes,
# AIC-vs-F1 scatter, F1 violin, AIC gain over Top-K, per-question-type breakdown)
python plot.py --dataset hotpotqa --budget 160

# Full sweep: all 4 datasets x budgets [80,160,256,384,512], plus multi-budget and
# cross-dataset comparison figures
python sweep.py --n_questions 200

# Statistical significance of AnswerSurvival vs each baseline (paired bootstrap CI)
python significance.py --dataset hotpotqa --budget 160

# Qualitative examples (markdown table for paper appendix)
python qualitative.py --dataset hotpotqa --budget 160 --n_examples 5 --mode wins
```

### Datasets

| `--dataset` | Source | Notes |
|---|---|---|
| `hotpotqa` | `hotpotqa/hotpot_qa` (distractor) | Multi-hop, has `qtype` (bridge/comparison) |
| `squad` | `rajpurkar/squad_v2` | Single-hop, single-passage; unanswerable questions are filtered out |
| `triviaqa` | `mandarjoshi/trivia_qa` (rc.wikipedia) | Open-domain, longer/noisier contexts |
| `2wikimultihopqa` | `voidful/2WikiMultihopQA` | Multi-hop, has `qtype` |

All loaders go through `datasets_adapter.py`, which normalizes every dataset into a common
`{question, answer, qtype, chunks}` shape before retrieval/packing. `--data_file` accepts either
the dataset's native HF schema or this unified schema directly, for fully offline use.

## Offline Data

If this environment cannot reach Hugging Face, export the dataset elsewhere and copy it into the repo as one of:

- `data/hotpot_qa_validation.jsonl`
- `data/hotpot_qa_validation.json`
- `data/hotpot_qa_validation.csv`
- a directory saved with `datasets.save_to_disk()`

Each record should contain:

- `question`
- `answer`
- `context`, with HotpotQA-style supporting sentences at `context["sentences"]`

To generate that file when you do have network access:

```bash
python prepare_hotpotqa.py --split validation --output data/hotpot_qa_validation.jsonl
```

Or save the full dataset directory for offline reuse:

```bash
python prepare_hotpotqa.py --split validation --output data/hotpot_qa_validation --format disk
```

## Methods

| Method | Description |
|---|---|
| `topk` | Naive: fill budget with highest-similarity chunks |
| `mmr` | Maximal Marginal Relevance balances relevance + diversity |
| `focused` | Heuristic: query similarity + entity overlap |
| `answer_survival` | Entity bridge + brevity-aware scoring |

## Scoring formula (AnswerSurvival)

```
score = 0.45 * query_similarity
      + 0.25 * entity_overlap
      + 0.20 * cross_chunk_entity_bridge
      + 0.10 * brevity_score
```

## Metrics

- **AIC** – Answer-in-Context rate (does gold answer appear in packed context?)
- **F1** – Token-level F1 between predicted and gold answer
- **EM** – Exact match
- **Tokens** – Average packed token count
