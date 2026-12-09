# Cycling-in-Paris

**Trafic cycliste à Paris en 2025**

Projet final du module *Programming for Data Science*. Où et quand passe-t-on le plus à vélo dans Paris ? Le projet suit la démarche KDD, de l'exploration des données jusqu'à un tableau de bord qui présente quatre indicateurs.

**Équipe** : Nathan KANG (chef d'équipe), Riyane IDRISSI KAITOUNI, Lucas GOUTODIER.

## Données

[Comptage vélo : historique des données compteurs](https://opendata.paris.fr/explore/dataset/comptage-velo-historique-donnees-compteurs/), Ville de Paris, année 2025, licence ODbL. Chaque ligne donne le nombre de vélos passés devant un compteur pendant une heure, avec le site de comptage et ses coordonnées GPS.

L'archive est fournie dans [`data/2025-comptage-velo-donnees-compteurs.zip`](data/).

## Indicateurs

| Indicateur | Méthode | Résultat |
| --- | --- | --- |
| Sites les plus fréquentés | Regroupement avec `pandas.groupby` | Nombre moyen de vélos par jour sur chaque site |
| Pics simultanés | Motifs fréquents : Apriori et règles d'association (`mlxtend`) | Paires de sites souvent en pic pendant la même heure |
| Prévision (temporel) | Prophet | Prévision des vélos par jour sur le site le plus fréquenté, avec son erreur (MAE) |
| Groupes géographiques (spatial) | Clustering OPTICS (`scikit-learn`) | Carte des zones où se concentrent les sites les plus fréquentés |

## Contenu du dépôt

- [`Kang_notebook.ipynb`](Kang_notebook.ipynb) : le notebook (code, explications et résultats)
- [`resultats/Kang_dashboard.html`](resultats/Kang_dashboard.html) : copie HTML du tableau de bord, preuve de fonctionnement
- [`data/`](data/) : les données

## Exécuter le projet

```
pip install pandas scikit-learn mlxtend prophet plotly nbformat dash
```

Ouvrir `Kang_notebook.ipynb` et exécuter toutes les cellules. La fonction `main`, appelée dans la dernière cellule, affiche l'exploration et les quatre indicateurs, enregistre `resultats/Kang_dashboard.html` et lance le tableau de bord Dash (http://127.0.0.1:8050).
