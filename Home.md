# Comptage des sélections de rang plein sur 𝔽₂

[Voir le format des entrées et les résultats de référence](https://github.com/zakariagharzouli/full-rank-selections/wiki/Entr%C3%A9es-et-r%C3%A9sultats)

Kit de reproduction de la prépublication v1.1 de Zakaria Gharzouli, Residual Labs. Le problème consiste à choisir un vecteur par groupe et à compter les sélections qui engendrent tout l’espace binaire. Le premier bit du compte se calcule par élimination de Gauss. La prépublication classe la difficulté du deuxième bit.

## Reproduire le triangle

Cloner le dépôt, ouvrir un terminal à sa racine et utiliser Python 3.10 ou plus récent. La bibliothèque standard suffit pour les calculs.

~~~sh
python -B -S code/calculer.py calculs/instance_triangle.json --mode parity
python -B -S code/calculer.py calculs/instance_triangle.json --mode mod4
python -B -S code/calculer.py calculs/instance_triangle.json --mode exact
~~~

| Mode | Résultat pour le triangle | Interprétation |
| --- | ---: | --- |
| parity | 0 | Le nombre de sélections valides est pair. |
| mod4 | 2 | Le deuxième bit vaut un. |
| exact | 14 | Quatorze sélections engendrent tout l’espace. |

Dans le JSON, `rank` est la dimension cible. Chaque entier de `domains` est un vecteur binaire, avec le premier axe au bit de poids faible. Une parité nulle peut correspondre à un compte positif. Réserver le comptage exact et le mode modulo quatre aux petits rangs.

## Refaire les vérifications

~~~sh
python -B -S code/reproduire.py calculs-reproduits
python -B -S code/verifier_raccordement.py
~~~

- [Mode d’emploi](https://github.com/zakariagharzouli/full-rank-selections/blob/main/LISEZ-MOI.md) · [Instance](https://github.com/zakariagharzouli/full-rank-selections/blob/main/calculs/instance_triangle.json) · [Journal](https://github.com/zakariagharzouli/full-rank-selections/blob/main/calculs/verification.txt)
- [PDF FR](https://github.com/zakariagharzouli/full-rank-selections/blob/main/preprint-fr.pdf) · [PDF EN](https://github.com/zakariagharzouli/full-rank-selections/blob/main/preprint-en.pdf) · [Dix figures](https://github.com/zakariagharzouli/full-rank-selections/blob/main/Apercu-des-10-figures.pdf)
- [Prépublication CC BY 4.0](https://doi.org/10.5281/zenodo.24557901) · [Note d’antériorité](https://github.com/zakariagharzouli/full-rank-selections/blob/main/ANTERIORITE.md)

**English.** The three calculator modes return parity, remainder modulo four and the exact count. The triangle gives 0, 2 and 14. See the English manuscript for hypotheses, proofs and results.
