# Projet de Machine Learning avec AutoGluon

## 1. Présentation du projet

Ce projet consiste à utiliser **AutoGluon Tabular** pour réaliser une tâche de Machine Learning supervisé.

L'objectif est d'entraîner plusieurs algorithmes de classification automatique, de comparer leurs performances et d'identifier le meilleur modèle pour effectuer des prédictions.

AutoGluon permet d'automatiser la sélection, l'entraînement et l'évaluation de plusieurs modèles de Machine Learning.

## 2. Technologies utilisées

- Python 3.12.7
- AutoGluon 1.6.3
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- Random Forest
- Extra Trees
- Visual Studio Code
- Jupyter Notebook

## 3. Environnement de développement

Le projet a été développé sous Windows avec :

- Visual Studio Code
- Anaconda
- Python 3.12.7
- AutoGluon Tabular

## 4. Installation

Cloner le dépôt GitHub :

```bash
git clone https://github.com/VOTRE-PSEUDO/Projet-AutoGluon.git
```

Installer les dépendances :

```bash
python -m pip install -r requirements.txt
```

Importer les bibliothèques :

```python
from autogluon.tabular import TabularDataset, TabularPredictor
```

## 5. Modèles entraînés

Plusieurs algorithmes ont été évalués :

- XGBoost
- Random Forest Gini
- Random Forest Entropy
- Extra Trees Gini
- Extra Trees Entropy
- Weighted Ensemble

## 6. Résultats obtenus

Le meilleur modèle identifié par AutoGluon est :

**WeightedEnsemble_L2**

Performances obtenues :

| Métrique | Résultat |
|---|---:|
| Accuracy | 87,52 % |
| Balanced Accuracy | 79,63 % |
| ROC-AUC | 93,19 % |
| F1-score | 71,08 % |
| Precision | 78,97 % |
| Recall | 64,62 % |
| MCC | 0,6374 |

### Comparaison des modèles

| Modèle | Accuracy |
|---|---:|
| WeightedEnsemble_L2 | 87,52 % |
| XGBoost | 87,52 % |
| RandomForestGini | 85,90 % |
| RandomForestEntr | 85,88 % |
| ExtraTreesEntr | 85,15 % |
| ExtraTreesGini | 85,02 % |

Le modèle WeightedEnsemble_L2 a été retenu comme meilleur modèle par AutoGluon selon la métrique Accuracy.

## 7. Utilisation du meilleur modèle

Pour récupérer le meilleur modèle :

```python
best_model = predictor.model_best

print("Meilleur modèle :", best_model)
```

Pour afficher le classement :

```python
leaderboard = predictor.leaderboard()

print(leaderboard)
```

Pour effectuer des prédictions :

```python
predictions = predictor.predict(
    test_data,
    model=best_model
)

print(predictions.head())
```

## 8. Structure du projet

```text
Dossier-Autogluon/
│
├── AutogluonModels/
│
├── reports/
│   └── rapport.md
│
├── autogluon.ipynb
│
├── README.md
│
├── requirements.txt
│
└── .gitignore
```

## 9. Perspectives d'amélioration

Plusieurs améliorations peuvent être envisagées :

- Optimiser les hyperparamètres des modèles.
- Améliorer le Recall et le F1-score.
- Comparer davantage d'algorithmes.
- Étudier la matrice de confusion.
- Améliorer la qualité des données.
- Tester les modèles sur de nouvelles données.
- Optimiser les performances de prédiction.

## 10. Conclusion

Ce projet a permis de mettre en œuvre une approche de Machine Learning automatisée avec AutoGluon.

Les résultats obtenus montrent une Accuracy de 87,52 % et un ROC-AUC de 93,19 %.

Le modèle WeightedEnsemble_L2 a été sélectionné comme meilleur modèle, avec des performances équivalentes à XGBoost en termes d'Accuracy.

Ce travail constitue une première étape dans la réalisation d'un système de classification automatique basé sur le Machine Learning.

---

**Outils :** Python | AutoGluon | Machine Learning | VS Code | Jupyter Notebook

**Auteur :** Boubacar DIEDHIOU

**Projet :** Classification avec AutoGluon
