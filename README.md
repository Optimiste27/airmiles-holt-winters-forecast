# Prévision des Airmiles avec Holt-Winters

Prévision mensuelle de points de fidélité (juin 2005 à mai 2006) : traitement d'un choc exceptionnel, backtesting sur cinq fenêtres, limites.

Projet d'apprentissage : il illustre une méthode, ce n'est pas un outil de décision.

## Résultat en bref

- La variante add/mul, entraînée sur la série brute, se trompe en moyenne de 1,49 M de points sur les 12 mois de test (MAE), soit environ 3,1 %.
- Cette erreur est surtout systématique : 11 mois sur 12 sont sous-estimés sur ce test, et le biais est positif dans les 10 ajustements du backtest.
- Entre les deux variantes retenues (add/add et add/mul), aucune ne l'emporte clairement sur cinq fenêtres : je présente les deux prévisions en fourchette.

![Prévision des Airmiles](prevision_airmiles.png)

## 1. Contexte

Les Airmiles sont des points de fidélité attribués après l'achat de billets d'avion. Ce projet prévoit leur volume mensuel de juin 2005 à mai 2006 avec la méthode Holt-Winters, et mesure la fiabilité de la prévision.

Données : 113 observations mensuelles (janvier 1996 à mai 2005), une seule variable, en points. Le fichier ne précise pas s'il s'agit de points attribués ou utilisés.

Projet réalisé dans le cadre du cours « Master Time Series Analysis and Forecasting with Python 2026 ».

## 2. Méthode

- Série mensuelle indexée au premier jour du mois (fréquence « MS »).
- Découpage chronologique : 101 mois d'entraînement, 12 mois de test (juin 2004 à mai 2005).
- Holt-Winters avec saisonnalité de 12 mois ; quatre variantes comparées (tendance et saisonnalité additives ou multiplicatives).
- Mesures : MAE, RMSE, MAPE, et biais (erreur moyenne signée).

## 3. Le choc de septembre 2001

En septembre 2001, la série baisse de 31,6 % par rapport à septembre 2000. Cette chute coïncide avec les attentats du 11 septembre et l'arrêt du trafic aérien qui a suivi : c'est une hypothèse, le fichier ne contient pas la cause. La série brute est conservée. Le choc est neutralisé uniquement dans les données d'entraînement (septembre à décembre 2001 remplacés par la moyenne du même mois un an avant et un an après). Sur le test, l'erreur de la variante add/mul passe de 1,49 M à 0,80 M (−46 %), mais l'effet n'est pas uniforme : une variante sur quatre se dégrade.

## 4. Choix du modèle

J'ai comparé quatre variantes de Holt-Winters (tendance et saisonnalité additives ou multiplicatives) sur deux fenêtres de test, puis retenu les deux meilleures, add/add et add/mul, pour un backtest sur cinq fenêtres (test débutant 12, 15, 18, 21 et 24 mois avant la fin des données). Aucune ne l'emporte nettement : add/mul gagne trois fenêtres sur cinq, mais add/add a la meilleure erreur moyenne (2,02 M contre 2,16 M). Je présente donc les deux prévisions comme une fourchette plutôt que de désigner un gagnant. Limite : l'écart entre les deux modèles (environ 0,6 M en moyenne) est environ trois fois plus petit que leur erreur observée, et tous deux sous-estiment dans le même sens ; la fourchette est donc à lire comme une estimation plutôt basse, et non comme un intervalle de confiance.

## 5. Résultats

Modèles entraînés sur les 113 mois, choc de 2001 neutralisé. Prévision de juin 2005 à mai 2006 (voir la figure en tête de page) : pic en juillet-août 2005 (environ 54,4 à 56,7 M de points), creux en septembre 2005 (environ 44,6 M) et en janvier-février 2006 (43,7 à 45,3 M). Les deux variantes diffèrent en moyenne de 0,6 M.

## 6. Limites

- Biais de sous-estimation dans les 10 ajustements du backtest (2 modèles × 5 fenêtres) : lire la prévision comme une valeur plutôt basse.
- Cinq fenêtres de test qui se chevauchent : ce n'est pas un échantillon indépendant.
- L'écart entre les deux variantes mesure leur désaccord, pas l'incertitude réelle (les erreurs de test vont de 0,8 M à 3,4 M).
- La cause du choc de 2001 est une hypothèse.
- La prévision suppose l'absence de nouveau choc.

## Technologies

Python, pandas, statsmodels, matplotlib, seaborn et scikit-learn. Exécuté dans Google Colab.

## Contenu du dépôt

- `airmiles_holt_winters.ipynb` : analyse complète
- `prevision_airmiles.png` : figure de la prévision
- Les données proviennent du cours et ne sont pas redistribuées ici

Pour reproduire : placer le fichier `airmiles.csv` du cours dans le même dossier que le notebook et adapter le chemin de la commande `%cd` dans la première cellule.

## Auteur

Yassh AGORO : économiste (master en analyse des politiques publiques), en formation en prévision de séries temporelles.
