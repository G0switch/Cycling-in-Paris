# Cycling-in-Paris

**Trafic cycliste à Paris en 2025**

Projet final du module *Programming in Data Science*. Où et quand compte-t-on le plus de passages à vélo à Paris ? Le projet suit la démarche KDD, de l’exploration des données à la présentation des indicateurs dans un tableau de bord.

## Données

Le projet s’appuie sur les comptages horaires de la Ville de Paris. L’[archive officielle de 2025](data/2025-comptage-velo-donnees-compteurs.zip) est conservée au format ZIP dans le dépôt. Chaque observation fournit un comptage pour une heure et un compteur associé à un sens de circulation. Le fichier contient aussi l’identifiant du site et ses coordonnées. La source est publiée sous licence Open Database License (ODbL). [Ville de Paris - Comptage vélo, historique](https://opendata.paris.fr/explore/dataset/comptage-velo-historique-donnees-compteurs/)

Avant de comparer les sites, on vérifiera la couverture des compteurs. Une heure manquante peut correspondre à une panne, à des travaux ou à un compteur encore absent. Les résultats porteront sur les passages mesurés aux sites de comptage.

## Analyses

| Analyse | Méthode vue en TP | Résultat attendu |
| --- | --- | --- |
| Agrégation | `pandas.groupby` (TP7), après contrôle de la qualité des données (TP4) | Classement des sites par passages quotidiens moyens, après agrégation des sens sur les jours suffisamment renseignés. |
| Motifs fréquents | Apriori et règles d’association avec `mlxtend` (Lab 9) | Paires de sites qui connaissent souvent des pics pendant la même heure. |
| Prévision | Prophet (TP7) | Prévision des passages quotidiens sur quelques sites, évaluée sur les dernières semaines observées. |
| Clustering spatial | GeoPandas et OPTICS (TP8) | Carte des concentrations géographiques parmi les sites les plus fréquentés. |

## Livrables prévus

- Un notebook Jupyter qui documente la préparation des données, les choix de méthode et l’interprétation des quatre indicateurs.
- Un tableau de bord Dash avec les quatre visualisations, le nom du jeu de données et les noms des membres de l’équipe.
- Des slides PDF pour présenter le projet et ses résultats.

## Arborescence

~~~text
Cycling-in-Paris/
├── README.md
├── trafic_cycliste_paris_2025.ipynb
├── data/
│   └── 2025-comptage-velo-donnees-compteurs.zip
└── resultats/
    └── tableau_de_bord.html
~~~

L’[export HTML des quatre analyses](resultats/tableau_de_bord.html) s’ouvre dans un navigateur et se consulte hors ligne.

## Exécuter le notebook

Ouvrir [trafic_cycliste_paris_2025.ipynb](trafic_cycliste_paris_2025.ipynb), installer les dépendances indiquées puis exécuter toutes les cellules depuis Jupyter. Le notebook télécharge l’archive dans `data/` si elle est absente. La dernière cellule lance Dash et exporte les quatre graphiques dans `resultats/tableau_de_bord.html`.

Renseigner les noms de l’équipe dans `MEMBRES` avant le rendu.
