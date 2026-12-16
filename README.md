# Examen_statistique — Âge et expérience au Congrès américain

**Autrice :** `@bengalybakary225` · Travail individuel · Statistiques exploratoires · 16–17 décembre 2026
**Jeu de données :** `congres_usa` ([fiche](catalogue/congres_usa/FICHE.md))

> **Brouillon de travail :** l'autrice indique avoir obtenu l'accord de l'enseignant pour cette aide au code. Les interprétations et conclusions restent à rédiger et vérifier par elle avant la remise.

## Questions

1. Comment l'âge moyen des élus a-t-il évolué entre la première et la dernière législature du fichier ?
2. Dans la 118e législature (2023), l'âge diffère-t-il entre la Chambre des représentants et le Sénat ?
3. Dans cette même législature, la répartition des partis Démocrate et Républicain est-elle associée à la chambre ?

## Jeu de données

Le fichier fourni par FiveThirtyEight rassemble 29 120 lignes couvrant les législatures de 1919 à 2023 ; une ligne représente un élu pendant une législature. La compilation utilise le *Biographical Directory of the United States Congress* et VoteView. La licence est CC BY 4.0. Après examen, trois âges inférieurs au seuil constitutionnel de 25 ans sont traités comme manquants pour les analyses d'âge ; les lignes sont conservées pour les autres variables. **Le catalogue et le notebook portent uniquement sur `congres_usa`.**

## Reproduire l'analyse

```bash
git clone https://github.com/bengalybakary225/stats-exploratoires.git
cd stats-exploratoires
pip install -r requirements.txt
jupyter lab notebooks/analyse.ipynb
```

Le notebook lit les données avec un chemin relatif dans `catalogue/`. Dans Jupyter, choisir **Noyau → Redémarrer et tout exécuter**.

Le notebook unique [`notebooks/analyse.ipynb`](notebooks/analyse.ipynb) suit les sept parties du projet et intègre les notions pertinentes des étapes du cours, adaptées exclusivement à `congres_usa`.

## Résultats clés

Les éléments ci-dessous sont les résultats numériques calculés. **L'autrice doit ajouter ses propres phrases d'interprétation avant la remise.**

1. Âge moyen au début de la première législature (1919) : **51,78 ans** ; dernière législature (2023) : **58,56 ans** ; différence descriptive : **+6,77 ans**.

   ![Âge moyen des élus par législature, 1919–2023](figures/age_by_congress.png)

   *Lecture personnelle de la figure à rédiger avant la remise.*

2. En 2023, âges moyens observés : **57,31 ans** à la Chambre des représentants et **63,93 ans** au Sénat. Test de Welch : **t = −5,387**, **p = 2,431 × 10⁻⁷**, **d de Cohen = −0,551**, IC à 95 % de l'écart (Chambre − Sénat) **[−9,05 ; −4,20] ans**.

3. Pour le test parti × chambre en 2023, après exclusion des trois élus classés « Autre » : effectifs Démocrates/Républicains **213/222** à la Chambre et **48/50** au Sénat ; test du khi-deux **χ² = 0,00000634**, **p = 0,998**, **V de Cramér = 0,000109**.

## Limites

- La même personne peut apparaître pendant plusieurs législatures : les lignes ne sont pas autant d'individus indépendants.
- Les données sont une compilation historique et n'incluent pas toutes les caractéristiques sociales ou politiques qui pourraient contextualiser les âges.
- Les tests décrivent des associations dans ces données ; ils ne démontrent pas de causalité. Le fichier recense les élus des législatures considérées plutôt qu'un échantillon aléatoire.
- Les interprétations de ces limites et des résultats restent à rédiger par l'autrice.

## Répartition du travail

Travail réalisé individuellement par `@bengalybakary225` : préparation des données, analyses, tests, notebook et README. L'autrice doit relire, comprendre et pouvoir expliquer l'ensemble du notebook.

## Sources

- Données : FiveThirtyEight, *Congress Today Is Older Than It's Ever Been*, `congress-demographics/data_aging_congress.csv`, [dépôt GitHub FiveThirtyEight](https://github.com/fivethirtyeight/data), licence [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Citation et fiche : [catalogue/congres_usa/FICHE.md](catalogue/congres_usa/FICHE.md).
- Structure adaptée du [modèle de notebook du cours](https://github.com/thiagolefebure/stats-exploratoires-modele).
- Code repris d'un tutoriel externe : aucun.
