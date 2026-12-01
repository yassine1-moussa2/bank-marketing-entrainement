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