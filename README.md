# Kaggle Notes

My Kaggle learning notes: trying out datasets, machine learning experiments, notebooks, and competition submissions.

## Repo layout

- `kernel/` — notebook to push to Kaggle (`notebook.ipynb` + `kernel-metadata.json`)
- `data/` — downloaded datasets for experiments
- `submissions/` — competition submission files
- `jobs/current.txt` — the last kaggle command that was run

## Running the kaggle CLI

The `kaggle` CLI runs on GitHub Actions (workflow **Kaggle CLI**), so there is nothing to install locally:

1. Put the command in `jobs/current.txt` and push, or open the **Actions** tab → **Kaggle CLI** → **Run workflow**.
2. Output shows up in the run log, and downloaded files are saved in the `kaggle-output` artifact.
3. The Kaggle token is stored in the repo secret `KAGGLE_API_TOKEN` (from https://www.kaggle.com/settings/api).

Commands I use:

```text
datasets list -s titanic
datasets download -d <owner>/<dataset> -p data
datasets create -p data --dir-mode zip
kernels push -p kernel
kernels status <username>/<slug>
kernels output <username>/<slug> -p output
competitions list -s titanic
competitions download -c titanic -p data
competitions submit -c titanic -f submissions/submission.csv -m "try 1"
```

## Notes

- Commands run from the repo root, so paths like `-p data` or `-f submissions/submission.csv` are relative to it.
- Join the competition and accept its rules on Kaggle before running `competitions submit`.
- `kernel/` currently holds a test notebook for trying out kernel push; change `id` in `kernel-metadata.json` (format `<username>/<slug>`) for each new kernel.
