# Dashboard Power BI – Régularité des TGV par liaison (2018–2026)

![Dashboard](dashboard.png)

## Objectif

Analyser la ponctualité et la fiabilité des TGV en France, identifier les liaisons les plus touchées par les retards et comprendre leurs principales causes.

Questions étudiées :
- Les TGV arrivent-ils à l'heure ?
- Les trains prévus circulent-ils ?
- Quelles liaisons sont les plus en retard ?
- Quelles sont les principales causes de retard ?

## Données

- **Source :** SNCF Voyageurs – open data, [Régularité mensuelle TGV par liaisons](https://www.data.gouv.fr/datasets/regularite-mensuelle-tgv-par-liaisons)
- **Volume :** 12 907 lignes, 130 liaisons
- **Période :** janvier 2018 – septembre 2026
- **Granularité :** une ligne par mois et par liaison (gare de départ → gare d'arrivée)

## Étapes réalisées

1. **Préparation des données (Power Query)**
   - Import du fichier CSV (séparateur point-virgule)
   - Suppression des colonnes inutiles (commentaires en texte libre)
   - Correction des types : les décimales du fichier utilisent un point, ce qui nécessitait d'adapter les paramètres régionaux pour que les nombres soient bien lus
2. **Modélisation (DAX)**
   - Mesures : `Trains circulés`, `% Retard arrivée`, `% Annulation`
   - Colonne calculée `Liaison` (gare de départ → gare d'arrivée)
3. **Visualisation**
   - 3 cartes KPI
   - Courbe d'évolution mensuelle du taux de retard
   - Top 10 des liaisons les plus en retard
   - Répartition des causes de retard (graphique en anneau)
4. **Interactivité**
   - Filtres par période et par gare de départ

## Indicateurs clés (KPI)

| Indicateur | Valeur (2018–2026) |
|---|---|
| Trains en retard à l'arrivée | 14,66 % |
| Trains annulés | 3,03 % |
| Trains ayant circulé | 3,42 millions |

## Principales conclusions

- **L'axe Sud-Est est le plus touché :** 6 des 10 liaisons les plus en retard passent par Paris Gare de Lyon ou Lyon Part-Dieu. La liaison la plus en retard est Italie → Paris Gare de Lyon (33 % de trains en retard).
- **Une saisonnalité marquée :** les mois de juillet font partie des plus mauvais (environ 24 à 26 % de retard en 2018, 2022 et 2026).
- **Une tendance qui se dégrade depuis 2021 :** le taux de retard passe de 17,8 % en 2018 à 11,3 % en 2021, puis remonte à 18,7 % en 2026 (année partielle, de janvier à septembre).
- **Bordeaux au-dessus de la moyenne :** au départ de Bordeaux Saint-Jean, 16,1 % des trains arrivent en retard, contre 14,7 % sur l'ensemble des liaisons.
- **Deux causes principales :** les causes externes (22,7 %) et l'infrastructure (21,5 %).
- **Un pic exceptionnel en avril 2020 (43 %) :** pendant le premier confinement, très peu de trains ont circulé, et le pourcentage devient instable sur un si petit volume.

## Limites

- Un même train peut être compté dans plusieurs liaisons. Les indicateurs sont donc calculés **par liaison** et ne correspondent pas à la régularité officielle « France entière » publiée par la SNCF.
- La répartition des causes est une moyenne des pourcentages mensuels de chaque liaison, non pondérée par le nombre de trains en retard.

## Outils

Power BI Desktop (Power Query, DAX)

## Auteure

Amina Dries – Master Calcul Intensif et Sciences des Données, Université de Bordeaux
