# Malaria Cell Image Classification

Can dropout help a small convolutional neural network classify red blood cell images from previously unseen patients? This project compares logistic regression with two CNNs. Each model predicts whether a single cell is `Parasitized` or `Uninfected`.

The dataset contains 27,558 cell images from 201 patients. The models trained on 19,349 images. Another 4,308 images were used for validation and 3,901 for testing. Each patient contributed cells to exactly one split.

[Open the GitHub notebook in Google Colab](https://colab.research.google.com/github/ardilsungu/malaria-cell-classification/blob/main/malaria_projesi.ipynb) · [Read the final report](REPORT.md)

## Test results

The test set contained **3,901 cells from 29 patients**. Precision, recall and F1 refer to the `Parasitized` class at a decision threshold of 0.5.

| Model | Accuracy | Precision | Recall | F1 |
| --- | ---: | ---: | ---: | ---: |
| Logistic regression | 0.6462 | 0.8360 | 0.3485 | 0.4919 |
| CNN without dropout | 0.9369 | 0.9336 | 0.9384 | 0.9360 |
| CNN with dropout (0.5) | **0.9444** | **0.9478** | **0.9384** | **0.9431** |

The dropout CNN was selected by validation F1 before test evaluation. On the test set, it flagged 29 fewer uninfected cells than the CNN without dropout. Both CNNs missed 118 parasitized cells.

![Test accuracy, precision, recall and F1 for all three models](figures/test-model-comparison.png)

## Run the notebook

1. [Open the notebook in Colab](https://colab.research.google.com/github/ardilsungu/malaria-cell-classification/blob/main/malaria_projesi.ipynb). Enable a GPU for faster CNN training.
2. Run the cells in order. The notebook downloads the images with KaggleHub, fetches the patient mapping files from the U.S. National Library of Medicine and builds `splits.csv`.
3. Train the three models, compare validation scores, then run the test and error-analysis sections. The two backup cells download ZIP archives from the Colab session.

### Local Jupyter

Run these commands in a virtual environment from the repository directory.

```bash
python -m pip install -r requirements.txt
python -m notebook malaria_projesi.ipynb
```

Run all cells in order. The notebook saves both ZIP archives in the working directory. The final archive includes the trained models, training histories, split assignments, predictions and plots. The published scores and figures describe the recorded Colab run. Software versions and hardware can affect the results of a new run.

## Data and scope

The [notebook](malaria_projesi.ipynb) checks that patient IDs and exact image hashes never cross splits. The scores measure cell-level classification on one dataset.

- [Kaggle dataset](https://www.kaggle.com/datasets/iarunava/cell-images-for-detecting-malaria)
- [NLM image collection and patient mapping files](https://data.lhncbc.nlm.nih.gov/public/Malaria/index.html)
- [Rajaraman et al., 2018](https://doi.org/10.7717/peerj.4568)
