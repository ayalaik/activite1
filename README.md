# Activité pratique PyTorch

Le notebook « Activité pratique Bases de Pytorch » contient quatre exercices exécutables.

| Exercice | Travail réalisé |
| --- | --- |
| 1. Régression | Estimation du salaire mensuel selon l’ancienneté et l’expertise sur des données fictives. |
| 2. Classification Iris | Prédiction de l’espèce à partir des mesures de la fleur et comparaison avec un modèle linéaire. |
| 3. MLP MNIST | Entraînement pendant cinq époques, évaluation et rechargement du modèle sauvegardé. |
| 4. CNN MNIST | Entraînement pendant trois époques, évaluation, visualisation des erreurs et sauvegarde des paramètres. |

## Exécuter le notebook

Depuis PowerShell, à la racine du projet, avec Python 3.14 et uv installés.

```powershell
uv --system-certs sync --locked
$notebook = Get-ChildItem -File -Filter 'Activ*.ipynb' | Select-Object -First 1
uv run --no-sync python -m nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=900 --ExecutePreprocessor.kernel_name=python3 $notebook.Name
```

Le premier lancement télécharge MNIST dans `data/`. L’exécution écrit les sorties dans le notebook et les paramètres MNIST dans `mnist_mlp.pth` et `mnist_cnn.pth`. L’exécutable Graphviz (`dot`) est facultatif et sert à afficher le graphe de calcul dans la partie théorique.
