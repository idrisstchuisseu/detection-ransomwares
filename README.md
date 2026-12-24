# Détection de ransomwares par apprentissage automatique

[![Ouvrir dans Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/idrisstchuisseu/D-TECTION-DE-RANSOMWARES/blob/main/D%C3%89TECTION_DE_RANSOMWARES.ipynb)

Ce projet compare trois modèles, Random Forest, XGBoost et un réseau de neurones convolutif (CNN 1D), pour distinguer les fichiers Windows malveillants des fichiers bénins. L'analyse est statique : elle repose sur les en-têtes des fichiers exécutables (`.exe`, `.dll`), sans jamais les lancer.

**Résultat principal :** XGBoost obtient la meilleure exactitude (99,66 %) et détecte 99,70 % des fichiers malveillants du jeu de test.

## Données

- **Source :** [Ransomware Detection Data Set](https://www.kaggle.com/datasets/amdj3dax/ransomware-detection-data-set) (Kaggle), fichier `data_file.csv`
- **Taille :** 62 485 fichiers, 18 colonnes, aucune valeur manquante
- **Cible :** colonne `Benign` (0 = malveillant, 1 = bénin)

| Classe | Fichiers | Proportion |
|---|---:|---:|
| Ransomware / malware (0) | 35 367 | 56,6 % |
| Bénin (1) | 27 118 | 43,4 % |

Les modèles utilisent 15 variables : `Machine`, `DebugSize`, `DebugRVA`, `MajorImageVersion`, `MajorOSVersion`, `ExportRVA`, `ExportSize`, `IatVRA`, `MajorLinkerVersion`, `MinorLinkerVersion`, `NumberOfSections`, `SizeOfStackReserve`, `DllCharacteristics`, `ResourceSize` et `BitcoinAddresses`.

Le jeu de données n'est pas inclus dans ce dépôt.

## Méthode

1. **Exploration :** répartition des classes, statistiques descriptives, matrice de corrélation.
2. **Prétraitement :** suppression des identifiants (`FileName`, `md5Hash`), division stratifiée 80 % / 20 % (49 988 / 12 497 fichiers), normalisation ajustée uniquement sur les données d'entraînement.
3. **Entraînement :**
   - **Random Forest :** 200 arbres, classes pondérées
   - **XGBoost :** 300 arbres, profondeur maximale de 6, taux d'apprentissage de 0,1, régularisation L1 et L2
   - **CNN 1D :** 3 couches de convolution (64, 128 et 256 filtres), 166 529 paramètres, arrêt anticipé après 54 époques
4. **Évaluation :** exactitude, précision, rappel, F1-score, AUC-ROC et matrices de confusion.

## Résultats

Performances sur le jeu de test (12 497 fichiers). La précision, le rappel et le F1-score sont donnés pour la classe **malveillante** et calculés à partir des matrices de confusion.

| Modèle | Exactitude | Précision | Rappel | F1-score | AUC-ROC | Entraînement |
|---|---:|---:|---:|---:|---:|---:|
| Random Forest | 99,58 % | 99,55 % | 99,70 % | 99,63 % | 99,98 % | 5,31 s |
| **XGBoost** | **99,66 %** | **99,69 %** | **99,70 %** | **99,70 %** | **99,98 %** | **2,08 s** |
| CNN 1D | 99,03 % | 99,14 % | 99,15 % | 99,14 % | 99,83 % | 894,17 s |

| Modèle | Malwares manqués (sur 7 073) | Fausses alertes (sur 5 424) |
|---|---:|---:|
| Random Forest | 21 | 32 |
| **XGBoost** | **21** | **22** |
| CNN 1D | 60 | 61 |

> Le notebook affiche des valeurs de précision, de rappel et de F1-score légèrement différentes, car il les calcule pour la classe bénigne (1).

### Observations

- XGBoost et Random Forest manquent autant de malwares l'un que l'autre, mais XGBoost produit moins de fausses alertes et s'entraîne plus vite.
- Le CNN 1D est moins performant et beaucoup plus lent. Les variables sont tabulaires et sans ordre naturel, ce qui convient mal aux convolutions.
- `DllCharacteristics` est la variable la plus importante pour Random Forest et XGBoost. `BitcoinAddresses` est la moins utile.

## Utilisation

1. Télécharger `data_file.csv` depuis Kaggle.
2. Le placer dans Google Drive, dans le dossier `MyDrive/ML_Cyber/`.
3. Ouvrir le notebook avec le bouton Colab ci-dessus.
4. Cliquer sur **Run all** et autoriser l'accès à Google Drive.

Pour utiliser un autre emplacement, modifier le chemin dans la cellule 3. Pour une exécution locale, retirer aussi le montage de Google Drive et installer les bibliothèques :

```bash
pip install numpy pandas matplotlib seaborn scikit-learn xgboost tensorflow notebook
```

Versions utilisées : TensorFlow 2.19.0, NumPy 2.0.2, pandas 2.2.2.

## Limites

- Les résultats proviennent d'une seule division aléatoire, sans validation croisée.
- Ils ne garantissent pas la détection de nouvelles familles de ransomwares ni les performances en conditions réelles.
- Le jeu de données n'indique pas la famille des fichiers malveillants : la classe 0 peut contenir d'autres malwares que des ransomwares.
- L'analyse statique ne voit pas le comportement du programme et peut être contournée par la modification des en-têtes.

## Améliorations possibles

- Ajouter une validation croisée et un test sur des fichiers plus récents.
- Expliquer les prédictions avec SHAP.
- Ajouter des données comportementales, comme les séquences d'appels d'API.

## Auteur

**Idriss Tchuisseu** ([@idrisstchuisseu](https://github.com/idrisstchuisseu))

Projet réalisé à des fins éducatives et de recherche.
