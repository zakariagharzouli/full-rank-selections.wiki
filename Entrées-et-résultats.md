# Format des entrées et résultats de référence

## Décrire une instance

`rank` est le nombre de coordonnées. `domains` est la liste des groupes de choix. Chaque entier non négatif encode un vecteur de cette dimension. Ainsi en dimension trois, l’entier 3 encode la somme des deux premiers vecteurs de base. Les doublons d’un groupe représentent le même choix.

~~~json
{"rank":3,"domains":[[0,1,2,3],[0,2,4,6],[0,1,4,5]]}
~~~

Ce modèle de triangle associe à chaque arête un groupe de quatre vecteurs. Le compte exact porte sur les tuples ordonnés où l’on prend un vecteur dans chaque groupe.

## Comparer les modes

| Instance du jeu de référence | Compte exact | Modulo 4 |
| --- | ---: | ---: |
| Triangle | 14 | 2 |
| Cycle à quatre sommets | 30 | 2 |
| Graphe complet à quatre sommets | 1 960 | 0 |

Le mode parité calcule le bit de poids faible avec une élimination binaire. Les modes exact et modulo quatre énumèrent des sous-espaces et visent des entrées de petit rang. Une parité égale à zéro indique un compte pair. Le graphe complet est aussi un exemple de compte positif divisible par quatre.

Dans le cas des plans d’arêtes d’un graphe simple sans sommet isolé et à au moins deux arêtes, le préprint relie le deuxième bit à la parité des 3-colorations à permutation de couleurs près. Pour un graphe éligible, la division par six s’effectue sur le nombre entier de colorations étiquetées avant réduction modulo deux.

[Calculateur](https://github.com/zakariagharzouli/full-rank-selections/blob/main/code/calculer.py) · [Jeu de calculs CSV](https://github.com/zakariagharzouli/full-rank-selections/blob/main/calculs/graphes.csv) · [Vérifications](https://github.com/zakariagharzouli/full-rank-selections/blob/main/calculs/verification.txt) · [Manuscrit](https://doi.org/10.5281/zenodo.24557901)
