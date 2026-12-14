# Comparaison des modèles et des normalisations

## PR AUC en validation croisée (3 plis, sur le train)

| Modèle | standard | robust | minmax |
|---|---|---|---|
| logreg | 0.390 | 0.390 | 0.390 |
| hgb | 0.430 | 0.430 | 0.430 |
| rf | 0.417 | 0.417 | 0.417 |
| knn | 0.337 | 0.317 | 0.351 |

## Meilleur réglage de chaque modèle

- logreg : C = 1.0 (pour les 3 normalisations)
- hgb : learning_rate = 0.05, max_depth = None (pour les 3)
- rf : max_depth = None, min_samples_leaf = 5 (pour les 3)
- knn : k = 100 (standard), k = 50 (robust), k = 100 (minmax)

Meilleur modèle à ce stade : hgb, PR AUC = 0.430.

## Questions

**1. Quel modèle la normalisation ne change-t-elle pas ? Lequel change-t-elle le plus ?**
hgb et rf ne changent pas du tout (0.430 et 0.417 partout). Ce sont des arbres : ils coupent
sur des seuils (« age < 45 ? »), et changer l'échelle d'une colonne déplace le seuil sans changer
le résultat. logreg ne change presque pas (0.390 partout) : les poids s'adaptent à l'échelle, seule
la régularisation C fait une petite différence pour C = 0.01. knn change le plus (0.317 à 0.351) :
il compare des distances, donc une colonne avec de grandes valeurs écrase les autres.

**2. Pourquoi knn est-il le moins bon avec RobustScaler ?**
`pdays` vaut -1 pour environ 82 % des clients (jamais contactés), donc la médiane, le 1er et le
3e quartile valent tous -1 : l'écart interquartile est nul. RobustScaler ne peut pas diviser par 0,
il laisse donc la colonne presque à son échelle d'origine (jusqu'à environ 870). Même chose pour
`previous` (presque toujours 0). Ces colonnes dominent alors toutes les distances, et knn compare
les clients presque uniquement sur `pdays` et `previous`.

**3. En standard, le meilleur k de knn est 100, le bord de la grille. Que faire ?**
Le meilleur réglage est peut-être au-delà de 100. Il faut agrandir la grille de ce côté
(par exemple k = 100, 150, 200, 300) et relancer, jusqu'à ce que le meilleur k soit à
l'intérieur de la grille et non sur le bord.

**4. Pourquoi chercher sur le train seulement ?**
La validation sert à choisir le seuil et le modèle, et le test sert à annoncer le résultat final.
Si on règle les hyperparamètres en regardant la validation ou le test, ces données ne sont plus
« nouvelles » pour le modèle : le score annoncé serait trop optimiste. La validation croisée sur
le train seul donne un choix honnête.


## Choix du modèle (MLflow, normalisation standard)

| Modèle | seuil | cout_val | cout_test | cv_pr_auc |
|---|---|---|---|---|
| hgb | 0.10 | 28 800 € | 28 955 € | 0.430 |
| rf | 0.15 | 29 655 € | 29 890 € | 0.417 |
| logreg | 0.10 | 32 165 € | 31 605 € | 0.390 |
| knn | 0.10 | 32 290 € | 33 275 € | 0.337 |

**1. Quel modèle choisissez-vous, et pourquoi ?**
On choisit hgb : c'est le modèle dont la campagne coûte le moins cher en validation
(28 800 €), soit 855 € de moins que rf et environ 3 400 € de moins que logreg et knn.
C'est aussi lui qui a la meilleure PR AUC en validation croisée (0.430). Son seuil est 0,1 :
on appelle tous les clients qui ont au moins 10 % de chances de souscrire. Ce seuil bas
s'explique par les coûts : rater un client qui aurait souscrit coûte 50 €, soit 10 fois
plus cher qu'un appel (5 €), donc il vaut mieux appeler large.
Coût annoncé sur le test : 28 955 €, très proche du coût en validation (28 800 €) :
le modèle se comporte pareil sur des clients jamais vus.

**2. Pourquoi choisir sur cout_val et pas sur cout_test ?**
Le test sert seulement à annoncer le résultat final, sur des clients que le modèle et nos
choix n'ont jamais vus. Si on choisissait le modèle (ou le seuil) en regardant cout_test,
on utiliserait le test pour prendre une décision : il ne serait plus « neuf », et le coût
annoncé serait trop optimiste. On choisit donc sur la validation, et on regarde le test une
seule fois, à la fin.
## TP 4 · Partie 1 : le registre de modèles

**1. Pourquoi l'API de la séance 5 chargera-t-elle @champion, et non version 2 ?**
Un alias est une étiquette qu'on déplace d'une version à l'autre. Si un meilleur modèle arrive, ou s'il faut revenir en arrière, il suffit de déplacer @champion : le code de l'API ne change pas et n'a pas besoin d'être redéployé. Avec « version 2 » écrit en dur, il faudrait modifier le code à chaque changement de modèle.

**2. Pourquoi le challenger doit-il être un autre type de modèle ?**
Le challenger est la solution de secours. Un deuxième hgb aurait les mêmes faiblesses que le champion : il se tromperait sur les mêmes clients et réagirait de la même façon à une dérive. Un autre algorithme (ici rf) est une vraie alternative si le champion pose problème.
