# Modélisation de la transmission d'Ebola

Projet de modélisation, Master Statistique appliquée aux vivants (CIPMA), 2024-2025.

Pour modéliser la transmission de la maladie à virus Ebola, nous avons utilisé un modèle compartimental à 7 compartiments (susceptibles, vaccinés, exposés, infectieux, quarantaine, rétablis, décédés) avec vaccination imparfaite et perte d'immunité.

Sur des données simulées, nous avons :
- Calculer le nombre de reproduction de base $R_0$ par la matrice de prochaine génération (calcul symbolique);
- effectuer une analyse de sensibilité de R0 pour étudier l'évolution de $R_0$ selon le taux de vaccination

Le taux de transmission β est fixé pour obtenir $R_0$ = 1,83 sans vaccination, valeur estimée pour l'épidémie du Congo en 1995 (Chowell et al., 2004).

Nécessite MATLAB et la Symbolic Math Toolbox.
