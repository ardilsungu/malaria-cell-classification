# Malaria Cell Image Classification

Can dropout improve a small convolutional neural network's ability to classify red blood cell images from patients it did not see during training? This Introduction to Deep Learning course project compares logistic regression with two CNNs trained on 27,558 cropped blood cell images. Each image is classified as `Parasitized` or `Uninfected`.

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

1. Open [`malaria_projesi.ipynb`](malaria_projesi.ipynb) in Google Colab. Enable a GPU for faster CNN training.
2. Run the cells in order. The notebook downloads the images with KaggleHub, fetches the patient mapping files from the U.S. National Library of Medicine and builds `splits.csv`.
3. Train the three models, compare validation scores, then run the test and error-analysis sections. The two backup cells download ZIP archives from the Colab session.

For a local Jupyter session, install `requirements.txt` with `python -m pip install -r requirements.txt`, then run `python -m notebook` from the repository directory. Skip the two optional ZIP backup cells locally because they use Colab's download API. The published scores and figures come from the recorded Colab run. Reruns can differ with the software versions and hardware available.

## Data and scope

The patient identifier is used to group cells during splitting. Each patient belongs to one of the training, validation or test sets. The notebook also checks exact image hashes across splits. The task is cell-level classification in a single dataset.

- [Kaggle dataset](https://www.kaggle.com/datasets/iarunava/cell-images-for-detecting-malaria)
- [NLM image collection and patient mapping files](https://data.lhncbc.nlm.nih.gov/public/Malaria/index.html)
- [Rajaraman et al., 2018](https://doi.org/10.7717/peerj.4568)
