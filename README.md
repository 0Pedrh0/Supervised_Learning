# Apprentissage supervisé : réseaux de neurones (UE IATI, S9)

Dépôt de travail de l'UE « Apprentissage supervisé » (ENSEEIHT, parcours IATI, 2025).
Le support de cours et les notebooks de base viennent du dépôt de l'enseignant (Mathieu Fauvel, INRAE). Ce dépôt contient mes réponses aux notebooks.

## Notebooks (`Notebooks/`)

| Dossier | Thème |
|---|---|
| `IntroductoryExample/` | Régression 1D, régression et classification multivariées, normalisation des variables |
| `MLP/` | Classification par perceptron multicouche |
| `CNN/` | Classification d'images par réseau convolutif, avec et sans augmentation de données |
| `SequenceNetworks/` | Prévision de séries temporelles par RNN, mécanisme d'attention |
| `UNET/` | Segmentation d'images avec un U-Net |
| `softmax_versus_dimension.ipynb` | Comportement du softmax en grande dimension |

Les données météo utilisées pour la régression sont dans `Data/`, et le support de cours dans `Course/`.

## Technologies

Python · PyTorch · scikit-learn · NumPy · Matplotlib · Jupyter

## Installation

```bash
conda env create -f environment.yml
```
