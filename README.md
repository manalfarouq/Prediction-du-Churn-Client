# Prédiction du churn client

Repérer les clients d'un opérateur télécom qui risquent de résilier, en comparant une régression logistique et un Random Forest sur 7 043 clients.

## Résultats

| Mesure sur le jeu de test | Régression logistique | Random Forest |
|---|---|---|
| Rappel | **0,836** | 0,483 |
| F1 | **0,634** | 0,531 |
| AUC | **0,854** | 0,810 |
| Exactitude | 0,744 | **0,774** |

![Courbes ROC des deux modèles](images/courbesROCComparatives.png)

La régression logistique est retenue : elle retrouve environ 84 % des clients qui partent, contre 48 % pour le Random Forest, et ses coefficients se lisent facilement. En échange, elle signale à tort plus de clients fidèles, d'où une exactitude plus basse.

## Démarrage

```bash
git clone https://github.com/manalfarouq/Prediction-du-Churn-Client.git
cd Prediction-du-Churn-Client
pip install -r requirements.txt jupyter
jupyter notebook notebook.ipynb
```

| Fichier | Contenu |
|---|---|
| `notebook.ipynb` | exploration, entraînement et comparaison |
| `pipeline.py` | fonctions de préparation, d'évaluation et de tracé |
| `data.csv` | données des clients |
| `test_pipeline.py` | test des fonctions (`pytest`) |

## Limites

- Les scores viennent d'un seul découpage entraînement et test.
- Le seuil de décision reste celui par défaut ; il faudrait le choisir selon le coût d'une relance et celui d'un départ.
- Un seul test automatisé, sans intégration continue.
