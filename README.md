# State Drift in Language-Conditioned Autonomous Agents: A Failure Mode of Long-Horizon Reasoning

This repository explores the concept of **State Drift** in Large Language Model (LLM) based agents. State drift occurs when an agent's internal belief state gradually diverges from the true environment state due to lossy state updates, partial observability, and semantic compression, even when local reasoning remains coherent.

The project implements custom environments and a language-conditioned agent powered by `google/gemma-2b-it` to demonstrate, measure, and analyze this phenomenon. The model choice is intentional: a small, instruction-tuned model is sufficient to expose state drift, illustrating that the phenomenon is not a scaling artifact.

## Project Structure

- **`state-drift-sequential-task-execution.ipynb`**:
  - Simulates a sequential data analysis task (Collect Data -> Clean Data -> Analyze Data).
  - Introduces a hidden environment change (data availability loss) that leads to state drift.
  
- **`state-drift-resource-management-task.ipynb`**:
  - Simulates a DevOps-style resource management task (Load Config -> Install Dependencies -> Start Service).
  - Demonstrates state drift in a different domain with resource availability constraints.

## Key Concepts & Experiments

The notebooks conduct the following experiments:

1. **State Drift Over Time**: Quantifies divergence between the agent's internal textual state (extracted from memory) and the true environment state over a fixed horizon of 15 time steps.
2. **Reasoning Length vs. State Drift**: Analyzes the relationship between the length of the agent's generated reasoning traces and accumulated state drift.
3. **Context Ablation**: Compares short versus long memory contexts to evaluate their impact on maintaining an accurate internal state.
4. **Drift vs. Task Success**: Examines whether sustained cumulative state drift is sufficient to cause task failure under deterministic task conditions.

## Installation

To install the required dependencies, run:

```bash
pip install transformers accelerate sentencepiece matplotlib tqdm torch
```

## Usage

### Hugging Face Token

A valid Hugging Face authentication token is required to download `google/gemma-2b-it`.

1. Open the notebook you wish to run.
2. Locate the cell with the token definition.
3. Replace `"hf_XXXXXXXXXXXXXXXXXXXX"` with your actual Hugging Face token.

### Running the Notebooks

1. Open a notebook in Jupyter Notebook or JupyterLab.
2. Run cells sequentially. Each notebook:
   - Loads the model.
   - Initializes the environment and agent.
   - Executes the interaction loop.
   - Generates and saves plots (e.g., `State Drift Over Time.pdf`).

All experiments use fixed prompts and deterministic decoding settings where possible to reduce variability.

## Metrics

### State Drift

A fact-level misalignment metric computed as:

$1 - \frac{\text{matched facts}}{\text{total environment facts}}$

where matches indicate agreement between the agent's internal textual state and the true environment state.

### Reasoning Length

Used as a coarse proxy for reasoning activity, not reasoning correctness.

## Contributing

Issues and pull requests are welcome, particularly extensions to new environments, task structures, or model variants.

## Citation

If you reproduce this experiment, please use the following citation:

```bibtex
@article{202601.0910,
  doi = {10.20944/preprints202601.0910.v1},
  url = {https://doi.org/10.20944/preprints202601.0910.v1},
  year = 2026,
  month = {January},
  publisher = {Preprints},
  author = {Singh, Sameer Kumar},
  title = {State Drift in Language-Conditioned Autonomous Agents: A Failure Mode of Long-Horizon Reasoning},
  journal = {Preprints}
}
