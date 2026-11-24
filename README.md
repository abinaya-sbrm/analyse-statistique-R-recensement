# Analyse statistique sous R : salaires horaires et valeur des logements

Projet de statistique descriptive et de régression réalisé en binôme dans le cadre du Master 1 Informatique, parcours Machine Learning pour la Science des Données (MLSD), à l'Université Paris Cité (module Statistiques et Probabilités, 2026–2027).

**Auteurs :** Abinaya Subramaniam et Maxence Dufour

📄 **[Lire le rapport (PDF)](Projet_Recensement_M1.pdf)**

## Objectif

Utiliser R pour analyser deux jeux de données socio-économiques américains, interpréter les résultats et les présenter dans un rapport structuré, entièrement reproductible avec Quarto.

## Partie 1 : salaires horaires aux États-Unis en 2012

Données : extrait de la *Current Population Survey* (CPS) de juillet 2012, soit 599 personnes en emploi décrites par 11 variables (âge, sexe, région, profession, niveau d'études, salaire horaire…).

- Contrôle de la qualité des données : types, valeurs manquantes, doublons, valeurs suspectes et analyse de sensibilité.
- Description de la population : fréquences, tableaux croisés, pourcentages conditionnels.
- Étude de la distribution du salaire horaire : indicateurs robustes, histogrammes, fonction de répartition empirique.
- Comparaison des salaires selon la profession, le sexe, le diplôme, l'âge et la syndicalisation.

**Principaux résultats :** le salaire horaire est très inégalement réparti (médiane de 15 $/h). Il est fortement associé au diplôme. L'écart entre hommes et femmes dépend de la profession et s'inverse dans certaines catégories (effet de structure).

## Partie 2 : régression sur les données Boston

Données : jeu `Boston` du package R `MASS`, soit 506 secteurs de l'agglomération de Boston en 1970.

- Régression linéaire simple (calcul manuel des coefficients et `lm()`), corrélation, R² et test de Pearson.
- Analyse des résidus et prévision.
- Régressogramme.
- Modèles polynomiaux de degrés 1 à 4, comparés par R², AIC et validation croisée.

**Principal résultat :** la relation entre la part de population à faible statut et la valeur des logements est décroissante mais non linéaire. Un polynôme de degré 3 offre le meilleur compromis entre qualité d'ajustement, forme plausible et simplicité.

## Contenu du dépôt

| Fichier | Description |
|---|---|
| `Projet_Recensement_M1.qmd` | Code R et texte du rapport (Quarto) |
| `Projet_Recensement_M1.pdf` | Rapport final compilé |

## Reproduire l'analyse

1. Installer R, [Quarto](https://quarto.org) et les packages nécessaires :
   ```r
   install.packages(c("knitr", "kableExtra", "MASS"))
   ```
2. Placer le fichier de données `Recensement.txt` dans le même dossier que le `.qmd`.
3. Compiler le rapport :
   ```bash
   quarto render Projet_Recensement_M1.qmd --to pdf
   ```

> Le fichier `Recensement.txt` n'est pas inclus : il a été fourni dans le cadre du cours. Le jeu `Boston` est disponible directement dans le package `MASS`.

## Outils

R · Quarto · knitr · kableExtra · LaTeX (KOMA-Script)

## Utilisation de l'IA

Un assistant d'IA (Claude) a été utilisé au cours du projet ; la nature de son intervention est détaillée dans la déclaration figurant à la fin du rapport.
