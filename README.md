# Modélisation de la transmission d'Ebola

Projet de modélisation, Master Statistique appliquée aux vivants (CIPMA), 2024-2025.

Modèle compartimental à 7 compartiments (susceptibles, vaccinés, exposés, infectieux, quarantaine, rétablis, décédés) avec vaccination imparfaite et perte d'immunité.

- `script_calcul.m` : nombre de reproduction de base R0 par la matrice de prochaine génération (calcul symbolique), analyse de sensibilité de R0, évolution de R0 selon le taux de vaccination
- `script_graph.m` : simulation du système d'équations différentielles (ode45)

Le taux de transmission β est fixé pour obtenir R0 = 1,83 sans vaccination, valeur estimée pour l'épidémie du Congo en 1995 (Chowell et al., 2004).

Nécessite MATLAB et la Symbolic Math Toolbox.
