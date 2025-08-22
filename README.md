RAG Evaluation Harness

A lightweight framework for evaluating Retrieval-Augmented Generation (RAG) systems across a wide range of NLP benchmarks.
This project extends the Language Model Evaluation Harness
 and adds support for evaluating retrieval-augmented pipelines in addition to standard language model evaluation.

🚀 Features

Evaluate RAG models on popular tasks like MMLU, TriviaQA, Natural Questions, MedQA, and more.

Plug-and-play support for Hugging Face models and vLLM backends.

Flexible input format for queries and retrieved documents.

Simple interface for custom tasks and personalized prompt formats.

📦 Installation
git clone https://github.com/damodar9062/RAG-evaluation-harness.git
cd RAG-evaluation-harness
conda create -n rag-eval python=3.11
pip install -e .


For vLLM-based inference:

pip install lm_eval[vllm]

⚡ Quick Start
Step 1: Prepare evaluation inputs
lm_eval --tasks triviaqa --inputs_save_dir inputs --save_inputs_only


This saves queries in inputs/triviaqa.jsonl.

Step 2: Attach retrieval results

Prepare a JSONL file where each entry contains the query and its retrieved documents:

{
  "query": "Question: Who created The Chipmunks?\nAnswer:",
  "ctxs": [
    {"retrieval text": "Alvin and the Chipmunks were created by Ross Bagdasarian."},
    {"retrieval text": "Additional context document..."}
  ]
}

Step 3: Run evaluation
MODEL="meta-llama/Meta-Llama-3-8B"
TASK="triviaqa"
RETRIEVED_DOCS=inputs/triviaqa_with_ctxs.jsonl

lm_eval --model hf \
    --model_args pretrained=$MODEL \
    --tasks $TASK \
    --device cuda:0 \
    --retrieval_file $RETRIEVED_DOCS \
    --concat_k 1

🛠 Adding New Tasks

Define a task config YAML in lm_eval/tasks/
.

Contributions welcome — PRs for new tasks are encouraged!

📖 Documentation

EleutherAI lm-evaluation-harness docs

RAG evaluation details

📌 Maintainer

Maintained by @damodar9062
