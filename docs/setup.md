# Environment setup

Most of the small `.py` examples use only the Python standard library. Create a virtual environment before running notebooks or scripts that import optional packages:

```bash
python -m venv .venv
```

Activate it with `source .venv/bin/activate` on macOS/Linux or `.venv\\Scripts\\Activate.ps1` in PowerShell.

## Notebook baseline

The statistics, plotting, and introductory modeling notebooks use a mixture of these packages:

```bash
python -m pip install jupyterlab numpy pandas scipy scikit-learn matplotlib
```

## Optional groups

Install only the group needed by the example you want to explore:

| Area | Packages imported by examples in this repository |
| --- | --- |
| Image processing | `pillow`, `opencv-python`, `scikit-image` |
| Games | `pygame` |
| Natural language | `nltk`, `newspaper3k`, `gTTS`, `wikipedia` |
| Neural networks | `tensorflow`, `keras`, `mlxtend`, `visualkeras` |

For the corresponding group, install packages with `python -m pip install <package names>`. Some notebooks were authored against older Keras and scikit-image APIs, so review the installed package documentation if an import fails.

## Launch notebooks

```bash
jupyter lab
```

Open one notebook, select the virtual-environment kernel, and execute cells in order. Keep each experiment in a separate environment if you need to compare current package versions with the APIs used in the saved notebook.
