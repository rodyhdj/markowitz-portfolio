# Allocation de portefeuille : modèle de Markowitz

Projet personnel en Python (NumPy, Pandas, SciPy) : trouver le portefeuille qui offre le meilleur rendement pour un risque donné, puis vérifier s'il reste bon sur une période qu'il n'a jamais vue.

👉 Notebook : [markowitz_allocation.ipynb](markowitz_allocation.ipynb)

## Méthode
- 6 actifs : Apple, Microsoft, Google, Amazon, Tesla et l'or (ETF GLD), données Yahoo Finance
- Rendements et matrice de covariance annualisés sur 2020-2024, taux sans risque de 2 %
- Simulation de 10 000 portefeuilles, sans vente à découvert
- Vérification par optimisation (SciPy) et tracé de la frontière efficiente exacte
- Test hors échantillon sur 2025-2026, comparé à un portefeuille équipondéré

![Frontière efficiente](images/frontiere_efficiente.png)

## Résultats

| Portefeuille | Sharpe 2020-2024 | Sharpe 2025-2026 | Drawdown max 2025-2026 |
|---|---|---|---|
| Sharpe maximal | 1,27 | 0,75 | -19,3 % |
| Risque minimal | 0,87 | 0,78 | -27,6 % |
| Équipondéré | 1,11 | 0,69 | -23,9 % |

- Le portefeuille de Sharpe maximal contient 54 % d'or, 22 % de Tesla, 18 % d'Apple et 6 % de Google
- Celui de risque minimal contient 81 % d'or : sa volatilité passe de 14,4 % à 21,5 % hors échantillon

![Test hors échantillon](images/test_2025_2026.png)

## Ce que j'en retiens
Le portefeuille « optimal » n'est optimal que sur le passé. Une fois sorti de la période d'apprentissage, il fait à peine mieux qu'un portefeuille où l'on met la même part partout. Et le portefeuille censé être le moins risqué a subi la plus forte perte, parce que la volatilité de l'or a beaucoup augmenté.

## Limites
- Les rendements passés servent de prévision, alors qu'ils sont très instables
- Les actifs ont été choisis en sachant déjà qu'ils avaient bien marché
- Les poids sont supposés rééquilibrés chaque jour, sans frais de transaction

## Pistes d'amélioration
- Recalculer les poids régulièrement (fenêtre glissante) et compter les frais
- Limiter le poids maximal de chaque actif
- Utiliser une matrice de covariance plus stable (Ledoit-Wolf)
