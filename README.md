# Modélisation de l’évolution du cancer à l’aide d’un processus de Moran

Ce projet implémente une simulation individuelle de l’évolution du cancer à partir du processus de Moran.  
L’objectif est d’étudier comment l’instabilité génétique influence la croissance tumorale, la diversité clonale et l’émergence de résistances au traitement.

---

## Présentation du modèle

La population est composée de `N = 1000` cellules, qui évoluent au cours du temps selon les principes du processus de Moran.  
Deux types cellulaires coexistent :
- des cellules normales,  
- des cellules cancéreuses, elles-mêmes subdivisées en clones ayant des valeurs de fitness et des taux de mutation distincts.

À chaque itération :
1. Une cellule est sélectionnée pour se reproduire avec une probabilité proportionnelle à sa fitness.  
2. Avec une probabilité `μ`, la cellule fille subit une mutation, donnant naissance à un nouveau clone.  
3. Une autre cellule est aléatoirement éliminée pour maintenir la taille totale constante.  
4. Le processus continue jusqu’à ce que le cancer dépasse un seuil de détection ou que la population soit éliminée.

---

## Fonctionnalités principales

- Simulation complète du processus de Moran appliqué à la cancérogenèse  
- Calcul de l’indice de diversité de Shannon pour quantifier la diversité clonale  
- Modélisation d’un traitement anticancéreux réduisant la fitness de clones cancéreux ciblés  
- Visualisation dynamique de l’évolution des populations cellulaires  

---

## Paramètres clés

| Paramètre | Description | Exemple |
|------------|-------------|----------|
| `N` | Taille totale de la population | 1000 |
| `μ` | Taux de mutation | 0.001 |
| `f` | Fitness des cellules cancéreuses | 1.1 |
| `α` | Efficacité du traitement (facteur sur la fitness) | 0.5 |
| `t` | Durée du traitement (en itérations) | 100 |
| `ω` | Seuil de détection du cancer | 0.1 |

---

## Méthodologie

1. Initialisation de la population avec majoritairement des cellules normales et quelques cellules cancéreuses.  
2. Application du processus de Moran sur plusieurs générations.  
3. Suivi de :
   - la proportion de chaque clone dans le tissu,  
   - l’évolution de la diversité clonale (indice de Shannon),  
   - le moment de détection du cancer,  
   - l’impact du traitement sur la croissance tumorale.

---

## Résultats observés

Les simulations montrent que :
- Une augmentation du taux de mutation accélère la diversification clonale et l’apparition de résistances.  
- La durée et l’intensité du traitement influencent fortement la probabilité de guérison.  
- L’indice de Shannon est un bon indicateur de l’hétérogénéité tumorale et de son évolution.

---

## Implémentation

Le projet a été réalisé en Python (Jupyter Notebook)

