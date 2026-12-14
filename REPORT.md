# Final Report — Malaria Cell Image Classification

Ardıl Süngü · Introduction to Deep Learning · December 2026

## 1. Research question

I tested whether adding dropout to a small convolutional neural network improves classification of individual red blood cell images. Each image is a crop from a thin blood smear and has one label, `Parasitized` (1) or `Uninfected` (0). I trained logistic regression on RGB pixel values as a baseline, then compared two versions of the same CNN architecture using a dropout rate of 0.0 or 0.5.

## 2. Dataset preparation

I used the Kaggle copy of the NLM malaria image collection. The archive contained two copies of the class directory tree, so the notebook selected a single image root. It opened 27,558 readable RGB images, with 13,779 per class. Every image matched an NLM patient identifier using the filename and its class-specific mapping file. A SHA-256 check over the original dimensions and decoded RGB pixels found zero exact duplicates and zero conflicting groups. All 27,558 images were retained.

Cells from the same patient can share visual characteristics. To measure performance on cells from unseen patients, I grouped the samples by patient and used `StratifiedGroupKFold` with seven folds and seed 42. The code evaluated distinct validation and test fold assignments against class-level targets of 70% training, 15% validation and 15% testing. Five folds formed the training set. Checks confirmed that each patient and image hash appeared in one split only.

| Split | Parasitized | Uninfected | Total cells | Share | Patients |
| --- | ---: | ---: | ---: | ---: | ---: |
| Training | 9,483 | 9,866 | 19,349 | 70.21% | 144 |
| Validation | 2,379 | 1,929 | 4,308 | 15.63% | 28 |
| Test | 1,917 | 1,984 | 3,901 | 14.16% | 29 |
| **Total** | **13,779** | **13,779** | **27,558** | **100%** | **201** |

## 3. Models and training

I resized the RGB images to 64 × 64 pixels using bilinear interpolation. For logistic regression I flattened the images into 12,288 values and divided each value by 255. For the CNNs I kept the spatial dimensions and applied the same scaling inside the model.

| Setting | Logistic regression | Both CNNs |
| --- | --- | --- |
| Implementation | scikit-learn `SGDClassifier` with `partial_fit` | TensorFlow/Keras |
| Optimizer and learning rate | Stochastic gradient descent, 0.0001 | Adam, 0.001 |
| Objective | Binary log loss | Binary cross-entropy |
| Batch size | 256 | 32 |
| Epoch rule | Evaluate the weights after epoch 10 | Up to 15 epochs, early stopping with patience 3 and best weights restored by validation loss |
| Seed | 42 | 42 |

Each CNN contains two 3 × 3 convolutional layers with 16 and 32 filters, ReLU activations and 2 × 2 max pooling. Global average pooling produces 32 features, followed by a layer of 64 ReLU units and a sigmoid output. Both models have 7,265 trainable parameters. The dropout variant adds `Dropout(0.5)` between the 64-unit layer and the sigmoid output. I used the same training and validation splits, preprocessing, optimizer and stopping rule for both CNNs, with no data augmentation.

Both classes are predicted using a fixed threshold of 0.5. I used the positive-class F1 score to choose between the two CNNs because it summarizes precision and recall at that threshold. The test set was reserved for final evaluation.

## 4. Validation and model selection

| Model | Accuracy | Precision | Recall | F1 |
| --- | ---: | ---: | ---: | ---: |
| Logistic regression | 0.4923 | 0.8179 | 0.1038 | 0.1843 |
| CNN without dropout | 0.9566 | 0.9672 | 0.9538 | 0.9604 |
| CNN with dropout | **0.9591** | **0.9693** | **0.9563** | **0.9628** |

Logistic regression detected about one in ten parasitized validation cells in its final epoch. Both CNNs detected over 95%. The CNN without dropout reached its lowest validation loss at epoch 8 (0.1428) and stopped after epoch 11. Its training loss continued falling after epoch 8 while its validation loss stayed above the epoch 8 minimum, suggesting some late overfitting. The dropout CNN reached its lowest validation loss at epoch 15 (0.1339). I selected it for detailed test error analysis because it had the higher validation F1 (0.9628 versus 0.9604).

![Validation loss and accuracy for both CNNs by epoch](figures/cnn-validation-comparison.png)

The dropout CNN reached the end of its training budget while validation loss was still decreasing. Its training and validation curves are shown below. Dropout was active during training and disabled during validation, which helps explain why validation accuracy could exceed training accuracy.

![Training and validation loss and accuracy for the CNN with dropout](figures/cnn-learning-curves.png)

## 5. Final test results and errors

| Model | Accuracy | Precision | Recall | F1 |
| --- | ---: | ---: | ---: | ---: |
| Logistic regression | 0.6462 | 0.8360 | 0.3485 | 0.4919 |
| CNN without dropout | 0.9369 | 0.9336 | 0.9384 | 0.9360 |
| CNN with dropout | **0.9444** | **0.9478** | **0.9384** | **0.9431** |

The dropout CNN correctly classified 3,684 of 3,901 test cells. Its F1 exceeded that of the CNN without dropout by 0.0071. Both CNNs detected 1,799 of 1,917 parasitized cells. The dropout CNN made 99 false positive predictions, compared with 128 for the other CNN. Both missed 118 parasitized cells. This accounts for the increase in precision and unchanged recall.

| Actual class | Predicted Uninfected | Predicted Parasitized |
| --- | ---: | ---: |
| Uninfected | 1,885 (true negatives) | 99 (false positives) |
| Parasitized | 118 (false negatives) | 1,799 (true positives) |

![Test confusion matrix for the dropout CNN](figures/test-confusion-matrix.png)

I inspected five randomly selected errors of each type. Two false positives had predicted parasitized probabilities of 52.71% and 53.50%. A third reached 94.58%. Four of the five false negatives had probabilities below 10%. Some false positives showed dark purple regions. Several false negatives showed low contrast or irregular cell boundaries. Differences in staining and the loss of fine detail during resizing are possible explanations. The sample inspection can motivate additional experiments on image resolution and staining.

## 6. Conclusion and limitations

The CNNs outperformed logistic regression on the held-out patients in this dataset. Dropout produced a modest F1 improvement by reducing false positives in this experiment. The comparison used one dataset, one split and one seed, and was evaluated on individual cropped cells. The next experiments would repeat training with multiple random seeds, compare higher image resolutions and evaluate on an independent dataset.

## Sources and AI use

- [Kaggle Malaria Cell Images Dataset](https://www.kaggle.com/datasets/iarunava/cell-images-for-detecting-malaria)
- [U.S. National Library of Medicine malaria image collection and patient mappings](https://data.lhncbc.nlm.nih.gov/public/Malaria/index.html)
- [Rajaraman et al. (2018), *Pre-trained convolutional neural networks as feature extractors toward improved malaria parasite detection in thin blood smear images*](https://doi.org/10.7717/peerj.4568)

I used ChatGPT for experiment planning, notebook development and explanation, discussion of the learning curves, and drafting and editing the report. The metrics and figures come from the Colab experiment outputs.
