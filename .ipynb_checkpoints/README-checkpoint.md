# hwr-centralized — version centralisée

```
hwr-centralized/
├── english-handwritten-recognition.ipynb   tout le projet : données, prétraitement, CNN, évaluation, serveur web
├── index.html                        la page web
├── environment.yml                   environnement Anaconda
├── data/        -> english.csv + Img/
├── models/      modèle entraîné + métriques (créés par le notebook)
└── samples/     vos photos de caractères à tester
```

## Utilisation

1. `conda activate hwr` puis `jupyter lab` (depuis ce dossier).
2. Ouvrir `english-handwritten-recognition.ipynb`, puis **Run > Run All Cells**.
3. La section 12 démarre l'application : ouvrir **http://127.0.0.1:5000**.

Une fois le modèle entraîné, pour relancer seulement l'application : exécuter les sections 1, 3 et 12.
