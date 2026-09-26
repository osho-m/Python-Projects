# Notebook guide

Open notebooks with JupyterLab from the repository root. Run cells in order because the examples commonly define imports, variables, and helper functions in earlier cells.

## Choose an entry point

| Goal | Suggested notebooks | Notes |
| --- | --- | --- |
| Learn basic algorithms | `Breadth First Search.ipynb`, `Dijkstra's Algorithm.ipynb`, `Merge Sort.ipynb` | Start here for short, focused examples. |
| Practice statistics | `Quartile Deviation.ipynb`, `descriptive_statistics (1).ipynb`, `Bias and Variance.ipynb` | The bias-and-variance notebook imports NumPy, pandas, scikit-learn, and mlxtend. |
| Explore images | `Image to Array.ipynb`, `Image Filtering.ipynb`, `edge detection.ipynb` | These import image-processing libraries; supply any image file the notebook asks for. |
| Explore language examples | `Chatbot with Python.ipynb`, `Text to Speech.ipynb` | These use NLTK; text-to-speech also imports `newspaper` and `gTTS`. |
| Explore deep learning | `CNN.ipynb`, `Visualize NN.ipynb` | These are the heaviest examples and import Keras/TensorFlow-era APIs. |
| Try short interactive exercises | `Rock Paper and Scissors.ipynb`, `Pick a Random Card .ipynb`, `Bitcoin Mining.ipynb` | These mainly use standard-library modules. |

## Repeatable workflow

1. Activate the environment described in [setup](setup.md) and launch `jupyter lab`.
2. Open one notebook and use the environment's kernel.
3. Review the first few cells for file paths, downloads, or optional packages before executing them.
4. Run all cells from the top. If you change a parameter, restart the kernel and rerun to avoid stale variables.
5. Save experiments under a new notebook name so the original learning example stays intact.

## Supply your own images

[Image to Array](../Image%20to%20Array.ipynb) and [Image Filtering](../Image%20Filtering.ipynb) both open `original.png`. Put a PNG beside the notebooks. If you rename the file, update both `Image.open` and `load_img` in the array example.

[Edge detection](../edge%20detection.ipynb) reads `7993747.png`. Try a photo of a rectangular page against a contrasting background. If `img.shape` fails, check the path and confirm `cv2.imread` returned an image. If `target.shape` fails instead, inspect the contours. The loop only assigns `target` when it finds a polygon with four corners.
