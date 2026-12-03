# ple-actions-probe

PLE dataset download via GitHub Actions. Requires HF_TOKEN secret (gated HF dataset google/physical-engineerings-last-exam).

Workflow: .github/workflows/download-dataset.yml (download via huggingface-cli, verify 29 task dirs, upload artifact ple-dataset).
