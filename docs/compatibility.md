# Compatibility notes

This repository preserves learning examples written against a range of Python-package versions. Prefer a separate virtual environment for each experiment and adjust only a copy of an example when an API has changed.

## Imports likely to need attention

| Example | Detail to check |
| --- | --- |
| `CNN.ipynb` | Imports legacy Keras paths such as `keras.utils.np_utils` and `keras.preprocessing`. Current TensorFlow/Keras releases may organize those APIs differently. |
| `Visualize NN.ipynb` | Imports Keras/TensorFlow and `visualkeras`; confirm the installed package versions work together before changing the model cells. |
| `entropy.py` | Uses `skimage.feature.greycomatrix` and `greycoprops`; newer scikit-image releases may expose the same functions with `gray` spelling. |
| `Text to Speech.ipynb` | Imports the module name `newspaper`, provided by the `newspaper3k` distribution, and relies on external article URLs. |
| `Chatbot with Python.ipynb` | Uses NLTK chat utilities and may require NLTK resource downloads. |
| `wiki_data.py` | Uses the public Wikipedia service, so network availability and current page titles affect its output. |

## Repeating the bias and variance experiment

[Bias and Variance](../Bias%20and%20Variance.ipynb) predicts `G3` from five other columns. If pandas rejects the second positional argument in `data.drop([predict], 1)`, replace the feature selection in a copy of the notebook with

```python
x = data.drop(columns=[predict]).to_numpy()
y = data[predict].to_numpy()
assert x.shape == (len(y), 5)
```

The notebook splits the rows twice. The second split replaces the arrays passed to `bias_variance_decomp`. Set `random_state=123` in both `train_test_split` calls to keep the same students in the test set. The existing `random_seed=123` only controls the later decomposition.

## Practical approach

1. Start with a current virtual environment and install only the packages the chosen file imports.
2. If an import fails, read the package's migration notes and make the smallest change in a copied notebook or script.
3. Record the Python version and package versions that worked for a run.
4. Do not assume an external API, URL, or public page will return the same content on a later date.

Keeping these notes separate from the source examples makes it clear which behavior comes from the original exercise and which behavior comes from a modern local environment.
