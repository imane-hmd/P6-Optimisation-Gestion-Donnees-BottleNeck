# P6 – Optimisation de la gestion des données d'une boutique | BottleNeck

<img src="./Visuels/Logo_BottleNeck.webp" width="220" alt="Logo BottleNeck">

**Projet professionnalisant – Parcours Data Analyst | OpenClassrooms | Septembre 2026**

## Sommaire

1. [Contexte et besoins métiers](#1-contexte-et-besoins-métiers)
2. [Données et périmètre](#2-données-et-périmètre)
3. [Démarche et méthodologie](#3-démarche-et-méthodologie)
4. [Outils et technologies](#4-outils-et-technologies)
5. [Résultats de l'analyse](#5-résultats-de-lanalyse)
6. [Impact métier et recommandations](#6-impact-métier-et-recommandations)
7. [Limites et prochaines pistes](#7-limites-et-prochaines-pistes)
8. [Compétences mobilisées](#8-compétences-mobilisées)
9. [Livrables et preuves associées](#9-livrables-et-preuves-associées)

---

## 1. Contexte et besoins métiers

BottleNeck, marchand de vins fictif, dispose de données réparties entre son ERP et son site e-commerce. L'absence de référentiel commun complique l'exploitation des données et le pilotage des ventes et des stocks.

La mission consiste à fiabiliser et consolider ces données pour fournir au comité de direction une analyse de la performance commerciale et des stocks, ainsi que des recommandations en vue de la mise en place d'un ERP plus adapté.

## 2. Données et périmètre

| Source | Contenu | Volumétrie initiale |
|---|---|---|
| ERP | Références, prix d'achat et de vente, quantités et statuts de stock | 825 lignes, 6 colonnes |
| Web (WordPress) | Catalogue en ligne, SKU, quantités vendues et informations produits | 1 513 lignes, 29 colonnes |
| Table de liaison | Correspondances entre identifiants ERP et Web | 825 lignes, 2 colonnes |

Les ventes couvrent la période du 1er au 31 octobre ; les stocks correspondent à la situation au 31 octobre. La base consolidée finale comprend **714 références commercialisées en ligne** (32 colonnes).

Les principales difficultés de qualité sont les doublons, les identifiants manquants ou de formats différents, les valeurs négatives et les incohérences entre statut et quantité de stock.

## 3. Démarche et méthodologie

1. **Analyse exploratoire (EDA)** : examen des dimensions, types, valeurs manquantes, doublons et incohérences des trois fichiers.
2. **Nettoyage et fiabilisation** : traitement des anomalies, sélection des variables utiles et contrôle de l'unicité des identifiants.
3. **Consolidation** : jointures externes avec indicateur de correspondance pour contrôler les écarts entre les sources, puis jointure interne pour constituer la base d'analyse des produits vendus en ligne.
4. **Enrichissement des données (feature engineering)** : calcul du chiffre d'affaires par article, de la valorisation des stocks, d'indicateurs de rotation et de rentabilité.
5. **Analyse statistique et commerciale** : statistiques descriptives, analyses univariées des prix, détection des valeurs atypiques par Z-score et écart interquartile (IQR), classements des ventes et du CA, analyse de Pareto et corrélations.
6. **Restitution** : présentation synthétique des résultats et recommandations au comité de direction.

## 4. Outils et technologies

| Outil / méthode | Utilisation |
|---|---|
| Python, Jupyter Notebook | Préparation, analyse et documentation des traitements |
| Pandas, NumPy | Nettoyage, jointures, transformations et calculs |
| Matplotlib, Seaborn, Plotly Express | Graphiques, boxplots et matrice de corrélation |
| Z-score, IQR, Pareto | Détection des valeurs atypiques et analyse de la concentration des ventes |
| Excel | Fichiers de données sources |

## 5. Résultats de l'analyse

| Indicateur | Résultat |
|---|---:|
| Références rapprochées | 714 sur 825 références ERP |
| Chiffre d'affaires du site Web sur la période | 143 680,10 € |
| Références représentant 80 % du chiffre d'affaires | 435 (60,92 % du catalogue rapproché) |
| Valeurs atypiques de prix identifiées par IQR | 31 (4,34 %) |
| Valorisation du stock des références rapprochées (au prix d'achat) | 277 350,37 € |
| Quantité totale en stock des références rapprochées | 16 741 unités |

Les analyses montrent une concentration du chiffre d'affaires moins prononcée que ne le suggère la règle théorique des 20/80. Les valeurs atypiques de prix correspondent notamment à des produits haut de gamme et ne constituent pas nécessairement des erreurs de saisie.

La matrice de corrélation met en évidence une relation positive entre stock et ventes (+0,44) et une relation négative entre prix et volumes vendus (-0,52), sans établir de causalité.

![Analyse des corrélations entre le stock, les ventes et les prix – extrait de la présentation du projet](Visuels/vignette.png)

## 6. Impact métier et recommandations

La consolidation fournit une base d'analyse commune et permet d'identifier les références à surveiller sous l'angle des ventes, des stocks et de la rentabilité. Les recommandations formulées visent à :

- Harmoniser les clés de rapprochement ERP et Web et documenter les règles de gestion dans un dictionnaire de données.
- Mettre en place des contrôles réguliers de qualité et automatiser les alertes sur les incohérences.
- Suivre les références à faible rotation, les stocks immobilisés et les besoins de réapprovisionnement.
- Adapter le suivi commercial aux différentes gammes de prix et construire des indicateurs de pilotage accessibles à la direction.

Ces recommandations correspondent à des pistes d'action proposées dans le cadre du cas fictif ; aucun gain opérationnel réel n'a été mesuré.

## 7. Limites et prochaines pistes

- Les données couvrent un seul mois de ventes : elles ne permettent pas d'apprécier la saisonnalité ni d'extrapoler une tendance annuelle de manière fiable.
- Les 111 références ERP non rapprochées ne sont pas incluses dans les résultats de la base Web consolidée.
- La correction de valeurs négatives par valeur absolue repose sur une hypothèse à valider avec les équipes métiers ; une valeur statistiquement atypique n'est pas nécessairement une donnée erronée.
- L'indicateur initial de couverture du stock nécessite un ajustement à la période réelle des ventes. L'indicateur de rentabilité rapporté au prix de vente HT correspond à un taux de marque.

Ce projet constitue la version initiale de BottleNeck. Les améliorations ultérieures des contrôles qualité, du calcul de couverture de stock et de la restitution interactive sont présentées dans le [projet 13 – Mission 1](https://github.com/imane-hmd/P13-Pilotage-Data-IA-et-Portfolio/tree/main/Mission-1).

## 8. Compétences mobilisées

- Réaliser une analyse exploratoire, nettoyer et fiabiliser des données multisources.
- Effectuer des jointures et vérifier les correspondances entre fichiers.
- Créer des variables calculées adaptées aux besoins métiers.
- Réaliser des analyses univariées, détecter et interpréter les valeurs atypiques.
- Analyser les corrélations, les ventes, la rentabilité et les stocks.
- Présenter les résultats et formuler des recommandations métier.

## 9. Livrables et preuves associées

| Livrable | Description | Accès |
|---|---|---|
| Notebook Python | Démarche complète : exploration, nettoyage, jointures, calculs, analyses et visualisations | [Consulter le notebook](Livrables/Hamidouche_Imane_1_notebook_082026.ipynb) |
| Présentation | Synthèse des analyses, résultats, limites et recommandations pour le comité de direction | [Consulter la présentation PDF](Livrables/Imane_Hamidouche_2_presentation_092026.pdf) |

Les livrables sont ceux de la version initiale du projet. Les données sources ne sont pas déposées dans ce dépôt ; l'exécution locale du notebook nécessite les trois fichiers Excel de la mission.

---

[Retour au portfolio professionnel](https://github.com/imane-hmd)
