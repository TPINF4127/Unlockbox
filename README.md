# INF4127 TPE-3 – TP sur UNLocBoX et Analyse Convexe

## Description du projet
Ce TP consiste à étudier UNLocBoX dans le cadre de l'analyse convexe

Le travail a été réalisé en groupe, en suivant deux objectifs principaux :

1. Présentation académique : Produire une présentation de 15-20 slides expliquant de manière complète l’utilisation de UNLocBoX pour la résolution de problèmes convexes.
2. Tutoriels pratiques : Produire deux tutoriels illustrant l’usage de UNLocBoX, accompagnés des scripts MATLAB correspondants.

### Les deux tutoriel on ete realiser avec Matlab script Live donc on as des fichiers  .mlx

Les deux tutoriels réalisés sont :

## Tutoriel 1 : Débruitage et reconstruction d’image avec UNLocBoX
- Démonstration de la reconstruction d’une image à partir de pixels manquants et bruités.
- Application de la variation totale (TV) comme régularisation.
- Résolution via Douglas-Rachford et comparaison avec Forward-Backward.

## Tutoriel 2 : Optimisation de fonctions non différentiables
- Utilisation de UNLocBoX pour traiter des fonctions convexes non différentiables en tout point.
- Mise en œuvre des opérateurs proximaux pour la résolution.
- Illustrations et explications sur l’impact des paramètres de régularisation et de contraintes.  

## Objectifs détaillés
Pour chaque tutoriel, le TP a permis de :

1. Comprendre les fonctions convexes et non différentiables
   - Rappels sur la convexité et la différentiabilité.
   - Explication de la notion de proximal operator.

2. Mettre en œuvre les algorithmes d’optimisation
   - Douglas-Rachford pour les fonctions non différentiables.
   - Forward-Backward pour les fonctions différentiables.

3. Analyser les résultats
   - Comparer différentes formulations du problème.
   - Visualiser l’impact de la régularisation et des contraintes.
   - Observer la convergence des algorithmes.

## Jeux de données utilisés
- **Régression** : `regression_dataset.csv` (2 attributs explicatifs, <100 observations)  
- **Classification** : `classification_dataset.csv` (2 attributs explicatifs, <100 observations)

## Technologies et outils
- MATLAB / UNLocBoX : Toolbox pour l’optimisation proximale et la reconstruction d’image..  

# Auteurs

- Nangmo Feulfack Annick Duplesse (21S2530)
- Njiagupmun Njankouo Awa Rahma (22U2114)
- Nguefack Tangomo Chris Arthur (0000000)

Superviseur : Pr. Paulin Melatagia
# Licence
Usage académique et pédagogique uniquement.
