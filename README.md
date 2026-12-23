# Custom CNN vs Transfer Learning

Compares a custom CNN with MobileNetV2 transfer learning on four image datasets.

## Dataset
Kaggle: Rice Image Dataset, Fruits-360, Augmented Grape Disease, New Plant Diseases. Designed for Google Colab with a `kaggle.json` key.

## Results
| Dataset | Custom CNN | MobileNetV2 |
|---|---|---|
| Grape disease | 99.5% | 94.1% |
| Rice | 99.7% | 98.5% |
| Fruits (20 classes) | 99.95% | 99.3% |
| Plant disease (20 classes) | 96.9% | 91.0% |

Validation accuracy. Some datasets are pre-augmented, so scores may be optimistic.

## How to Run
```bash
pip install -r requirements.txt
jupyter notebook cnn_vs_mobilenet.ipynb
```
