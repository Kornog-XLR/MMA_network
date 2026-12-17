---
title: "Analyse des réseaux de combats de MMA : hiérarchie sportive par PageRank et comparaison au classement officiel de l'UFC"
subtitle: "Mémoire de Master 2 — Mathématiques Appliquées, Statistiques (MAS)"
author:
  - "Adrien ALBALADEJO"
  - "Nicolas STÉPHAN"
date: "20 décembre 2026"
lang: fr
fontsize: 12pt
linestretch: 1.5
geometry: margin=2.5cm
toc: true
toc-title: "Table des matières"
number-sections: true
header-includes:
  - \usepackage{ragged2e}
  - \justifying
---

<!-- =======================================================================
GUIDE RAPIDE MARKDOWN POUR LES AUTEURS :
- Les lignes entre <!-- et --> sont des commentaires invisibles au rendu.
- `#` = Titre niveau 1, `##` = Niveau 2, `###` = Niveau 3.
- `**gras**`, `*italique*`.
- Les tableaux utilisent des barres verticales `|` et des tirets `---`.
- Les mentions `[À COMPLÉTER ...]` ou `[À AJOUTER ...]` indiquent les
  éléments administratifs, bibliographiques ou graphiques à finaliser.
======================================================================== -->

# Page de garde {.unnumbered .unlisted}

- **Établissement :** Université de Rennes — Faculté des Sciences Économiques
- **Filière :** Master 2 Mathématiques Appliquées, Statistiques (MAS) — Science des Données et Prévision (SDSP)
- **Titre du mémoire :** Analyse des réseaux de combats de MMA : hiérarchie sportive par PageRank et comparaison au classement officiel de l'UFC
- **Étudiants :** Adrien ALBALADEJO et Nicolas STÉPHAN
- **Encadrant / Jury :** Mathieu LAMBOTTE
- **Date :** 20 décembre 2026

\newpage

# Résumé {.unnumbered}

**Objectifs :** Ce mémoire examine si le classement officiel de l'Ultimate Fighting Championship (UFC), établi par un panel de journalistes, reflète fidèlement la hiérarchie sportive des combattants ou s'il avantage certains profils jugés plus spectaculaires. Pour disposer d'une référence objective fondée uniquement sur les résultats sportifs, nous modélisons l'historique des combats sous forme de réseaux orientés par catégorie de poids et comparons la centralité des combattants au classement officiel.

**Méthode :** À partir de 7 439 combats UFC disputés entre 1994 et mars 2024 et de l'historique hebdomadaire des classements officiels depuis 2013, nous construisons des réseaux orientés sur des fenêtres glissantes de trois ans, où chaque arête relie le perdant au gagnant. La hiérarchie sportive est estimée par l'algorithme PageRank ($d = 0,85$). Nous évaluons la concordance avec le classement officiel (corrélations de Spearman et de Kendall, indice de Jaccard), expliquons les écarts par une typologie de quatre styles de combat obtenue par partitionnement en $k$-moyennes, testons l'effet de la taille des catégories et comparons le pouvoir prédictif des deux classements sur les combats futurs. L'analyse principale est pré-enregistrée afin de fixer les critères de décision avant l'observation des résultats.

**Résultats :** Sur 116 observations annuelles couvrant onze divisions (2014–2024), la concordance entre classement officiel et PageRank est significative mais modérée (corrélation médiane de Spearman $\rho = 0,506$, $p < 10^{-19}$ ; indice de Jaccard médian $= 0,524$), et significativement plus forte dans le haut du classement. Contrairement à notre hypothèse initiale, les écarts de rang ne s'expliquent pas par le style de combat ou les victoires par KO ($p = 0,168$), mais par l'activité récente ($\rho = -0,433$, $p < 10^{-11}$) et l'ancienneté ($\rho = +0,142$, $p = 0,028$). De plus, la concordance est plus faible dans les grandes divisions masculines que dans les catégories féminines ($\rho = -0,396$ avec la taille du réseau). Sur 820 combats ultérieurs, le pouvoir prédictif des deux classements ne diffère pas significativement (56,7 % contre 52,9 %, test de McNemar $p = 0,084$).

**Conclusion :** Le classement officiel s'écarte sensiblement de la hiérarchie issue du réseau, non pas en raison d'un biais systématique envers les combattants spectaculaires, mais par une inertie favorable aux combattants anciens et moins actifs récemment. Malgré une forte corrélation avec le nombre brut de victoires, le PageRank concorde nettement mieux avec le classement officiel que de simples bilans comptables, confirmant qu'il capture la qualité de l'opposition.

\newpage

# Table des matières {.unnumbered}

<!-- NOTE : En compilant ce fichier avec Pandoc, Quarto ou R Markdown (`toc: true`),
     la table des matières paginée est générée automatiquement.
     Sur GitHub, la liste ci-après facilite la navigation. -->

1. Introduction générale
   - 1.1 Contexte et problématique
   - 1.2 Motivation et intérêt du sujet
   - 1.3 Questions de recherche et hypothèses
   - 1.4 Objectifs et contributions du mémoire
2. Cadre méthodologique
   - 2.1 Travaux similaires académiques et appliqués
   - 2.2 Choix méthodologiques : modélisation, algorithmes, métriques et outils
   - 2.3 Justification des choix techniques et stratégies d'estimation
3. Analyse des données
   - 3.1 Présentation du cadre des données
   - 3.2 Codebook des variables
   - 3.3 Prétraitement et nettoyage des données
   - 3.4 Sélection des données et des variables
   - 3.5 Analyse descriptive des données (univariée et bivariée)
4. Analyse et discussion des résultats
   - 4.1 Présentation et interprétation des résultats obtenus
   - 4.2 Comparaison avec d'autres approches et les attentes initiales
   - 4.3 Limites rencontrées
5. Conclusion générale et perspectives
   - 5.1 Rappel de la problématique et de la méthodologie
   - 5.2 Synthèse des résultats principaux
   - 5.3 Contributions du mémoire, apports scientifiques et applicatifs
   - 5.4 Perspectives d'amélioration et de recherche future
Références bibliographiques
Annexes
   - Annexe A — Chaîne de traitement, reproductibilité et outils utilisés
   - Annexe B — Analyses de robustesse et comparaisons complémentaires

\newpage

# 1. Introduction générale

## 1.1 Contexte et problématique

Les arts martiaux mixtes (MMA) ont connu une professionnalisation rapide au cours des trois dernières décennies, portée principalement par l'Ultimate Fighting Championship (UFC), devenue la ligue de référence à l'échelle mondiale. À la différence des sports collectifs organisés en championnats réguliers où chaque équipe affronte l'ensemble de ses concurrents selon un calendrier symétrique, le MMA repose sur un système d'appariement ponctuel (*matchmaking*) décidé par le promoteur : chaque combattant ne dispute en moyenne que deux à trois combats par an, contre une fraction très réduite de sa catégorie de poids.

Dans ce contexte d'information partielle, l'UFC publie depuis février 2013 un classement officiel hebdomadaire pour chaque division (un champion et quinze prétendants), établi par un panel de journalistes spécialisés. Ce classement joue un rôle économique et sportif déterminant : il conditionne l'accès aux combats pour le titre, la visibilité médiatique et les négociations contractuelles des athlètes. Toutefois, son mode d'élaboration subjectif soulève une interrogation récurrente : **le classement officiel de l'UFC reflète-t-il fidèlement la hiérarchie sportive réelle des combattants, ou favorise-t-il les profils les plus spectaculaires et vendeurs (notamment les spécialistes du KO rapide) au détriment de combattants efficaces mais moins médiatiques ?**

## 1.2 Motivation et intérêt du sujet

[À COMPLÉTER : préciser la motivation personnelle et académique des auteurs pour le MMA et l'analyse des réseaux, ainsi que les enjeux économiques ou sportifs liés à la transparence des classements dans les sports de combat (ex. retombées financières des combats pour le titre, équité sportive).]

D'un point de vue statistique et méthodologique, l'analyse des réseaux sociaux offre un cadre naturel pour dépasser les limites des classements subjectifs ou des bilans comptables bruts. En effet, dans un sport où tous les adversaires ne se valent pas, le simple nombre de victoires ne permet pas de distinguer un combattant ayant battu des débutants d'un combattant s'étant imposé face à l'élite de sa division. Représenter les combats sous la forme d'un graphe orienté permet de propager la valeur sportive d'un combattant à ceux qui le battent, offrant ainsi un étalon objectif pour auditer le classement officiel.

## 1.3 Questions de recherche et hypothèses

Afin d'apporter une réponse rigoureuse à cette problématique, notre étude s'articule autour de quatre questions de recherche principales, dont les hypothèses ont été formalisées *a priori* selon une démarche pré-enregistrée :

- **Question 1 (Concordance globale) :** *Dans quelle mesure le classement officiel de l'UFC concorde-t-il avec la hiérarchie issue de la centralité PageRank sur le réseau des combats ?*
  - **Hypothèse H1 :** La concordance entre les deux classements n'est que partielle. Nous attendons une corrélation de rang positive et statistiquement significative, mais nettement inférieure à l'unité (médiane attendue inférieure à 0,8), ainsi qu'un accord plus fort dans le haut du classement (champion et quatre premiers prétendants) que dans le reste du classement.
- **Question 2 (Facteurs explicatifs des écarts) :** *Les écarts entre le classement officiel et le PageRank sont-ils systématiquement liés au style de combat, à la manière de gagner, à l'activité ou à l'ancienneté des combattants ?*
  - **Hypothèse H2 :** Les écarts ne sont pas aléatoires. Les combattants au style spectaculaire (« Frappeur KO ») et ceux remportant une forte proportion de leurs victoires par KO sont sur-classés par le panel officiel par rapport à leur position dans le réseau, tandis que les lutteurs et spécialistes du contrôle au sol sont sous-classés.
- **Question 3 (Pouvoir prédictif comparé — axe exploratoire) :** *Lequel des deux classements prédit le mieux l'issue des combats futurs ?*
  - **Hypothèse H3 :** Faute de hiérarchie réelle directement observable, les affrontements ultérieurs constituent un critère de validation externe. Nous postulons que le classement par PageRank prédit l'issue des combats suivants au moins aussi bien que le classement officiel.
- **Question 4 (Hétérogénéité entre divisions) :** *La concordance varie-t-elle selon les catégories de poids, le genre et la densité d'activité ?*
  - **Hypothèse H4 :** La concordance est plus faible dans les catégories peu fournies, en particulier les catégories féminines, et augmente avec la taille du réseau tout en diminuant avec la proportion de combattants peu actifs. Cette vérification permet d'écarter l'hypothèse selon laquelle les écarts observés en H1 ne seraient qu'un artefact de la fragilité du PageRank sur de petits graphes.

En amont de ces quatre questions, une analyse exploratoire examine également si le *matchmaking* de l'UFC structure les affrontements par style de combat ou uniquement par catégorie de poids et génération de combattants.

## 1.4 Objectifs et contributions du mémoire

Ce mémoire poursuit quatre objectifs principaux et apporte les contributions suivantes :

1. **Caractériser la structure topologique des réseaux de combats UFC :** Décrire les propriétés globales des réseaux par catégorie de poids et par genre (densité, effet « petit monde », cohérence hiérarchique mesurée par les triades transitives et cycliques) et confronter leur mécanisme de formation aux modèles théoriques de réseaux complexes (attachement préférentiel et modèle hybride).
2. **Construire une typologie endogène et reproductible des styles de combat :** Élaborer une classification des combattants en quatre profils dominants à partir de leurs statistiques coup par coup standardisées par catégorie de poids, sans recourir à la méthode de victoire afin de préserver une validation indépendante.
3. **Mettre en œuvre un protocole pré-enregistré et robuste :** Fixer l'ensemble des paramètres analytiques et des critères de décision avant l'exécution statistique, puis tester systématiquement la sensibilité des conclusions aux choix de modélisation (longueur de la fenêtre temporelle, paramètre d'amortissement du PageRank, prise en compte des revanches, fréquence hebdomadaire des classements).
4. **Évaluer la valeur ajoutée du PageRank par rapport aux indicateurs comptables simples :** Vérifier empiriquement que la centralité de réseau apporte une information distincte et pertinente par rapport au simple nombre de victoires ou au solde victoires–défaites.

---

# 2. Cadre méthodologique

## 2.1 Travaux similaires académiques et appliqués

L'utilisation des réseaux orientés et de l'algorithme PageRank pour hiérarchiser des compétiteurs s'inscrit dans une littérature académique établie en analyse des réseaux sportifs :

- **Évaluation prédictive des classements par réseau :** Radicchi (2011) a montré sur le tennis professionnel qu'un réseau orienté des victoires pondéré par PageRank permet de classer les joueurs de manière pertinente sans recourir à des règles fédérales arbitraires, et a posé l'évaluation sur les rencontres futures comme critère objectif de comparaison entre classements. Nous reprenons cette démarche dans le cadre de notre hypothèse H3.
- **Comparaison entre classements officiels et centralités de réseau :** Castillo et al. (2025) ont comparé la composition des classements officiels et des classements issus du réseau à l'aide de l'indice de Jaccard sur le top 15, observant des recouvrements compris entre 0,15 et 0,54 (le plus souvent entre 0,30 et 0,45). Ces ordres de grandeur servent de point de repère pour notre analyse H1.
- **Lois de puissance et mécanismes génératifs de réseaux :** Sur le plan structurel, l'ajustement statistique des distributions de degrés suit le protocole de Clauset, Shalizi et Newman (2009) par maximum de vraisemblance et minimisation de la distance de Kolmogorov–Smirnov, complété par le test de Vuong face aux lois exponentielle et lognormale. La dynamique de formation des affrontements est confrontée au modèle d'attachement préférentiel (*scale-free*) de Barabási et Albert (1999) ainsi qu'au modèle hybride de Jackson et Rogers (2007), qui combine choix aléatoires et recherche dans le voisinage du réseau.

[À COMPLÉTER : ajouter, si souhaité, d'autres travaux académiques ou appliqués sur les systèmes de classement sportif tels que Elo ou TrueSkill dans les sports de combat.]

## 2.2 Choix méthodologiques : modélisation, algorithmes, métriques et outils

### Modélisation du réseau et fenêtrage temporel
Chaque combattant constitue un nœud du graphe. Chaque combat disputé génère une arête orientée **du perdant vers le gagnant**. Le réseau complet est un multigraphe orienté, dans lequel les revanches produisent des arêtes multiples. Pour les analyses structurelles nécessitant un graphe simple (distances, diamètre, coefficient de *clustering*, centralités de proximité et d'intermédiarité), les versions simple orientée et simple non orientée sont dérivées.

Afin de suivre l'évolution des classements dans le temps tout en disposant d'un graphe suffisamment connecté, l'analyse principale repose sur des « photos » annuelles prises au **1er janvier de chaque année entre 2014 et 2024**. À chaque date, le réseau d'une catégorie est construit à partir des combats survenus au cours des **trois années précédentes**.

### Algorithmes et métriques retenus
- **Estimation de la hiérarchie sportive :** L'algorithme **PageRank orienté** est appliqué à chaque sous-réseau (catégorie × fenêtre de 3 ans) avec un facteur d'amortissement $d = 0,85$. Un combattant obtient ainsi une centralité d'autant plus élevée qu'il bat des adversaires eux-mêmes bien classés dans le réseau.
- **Description structurelle des réseaux :** Les divisions sont décrites sur la fenêtre 2021–2023 à l'aide de la taille, de l'ordre, de la densité, de la réciprocité, des composantes connexes (faibles et fortes), de la distance moyenne, du diamètre, du *clustering* global et des quatre centralités classiques (degré, proximité, intermédiarité, vecteur propre). La cohérence interne de la hiérarchie est mesurée par le recensement des triades orientées (part de triades cycliques par rapport aux triades transitives).
- **Détection de communautés et assortativité :** La structure communautaire sans *a priori* est extraite par l'algorithme déterministe **Walktrap** (marches aléatoires courtes), évaluée par la modularité et comparée aux styles et aux périodes de combat via l'Information Mutuelle Normalisée (NMI), l'Indice de Rand Ajusté (ARI) et l'assortativité nominale.
- **Typologie des styles de combat :** Cinq taux de performance cumulés par combattant (volume de frappes significatives par minute, *knockdowns*, amenées au sol et tentatives de soumission pour 15 minutes, part du temps en contrôle au sol) sont centrés-réduits par catégorie de poids, puis regroupés par l'algorithme des **$k$-moyennes** ($k = 4$, 25 initialisations aléatoires, graine fixe pour la reproductibilité). Les quatre groupes obtenus sont nommés d'après leurs centres : *Spécialiste soumission*, *Lutteur / contrôle*, *Frappeur KO* et *Complet / polyvalent*.
- **Tests statistiques (seuil de significativité fixé à 5 %) :**
  - *H1 :* Corrélations de rang de **Spearman** ($\rho$) et de **Kendall** ($\tau_b$), **indice de Jaccard** entre les classés officiels et les meilleurs PageRank parmi les combattants actifs (au moins un combat dans les 18 mois précédents), et **tests de Wilcoxon** (unilatéral et apparié pour comparer le haut du classement — champion et 4 premiers prétendants — aux positions 6 à 16).
  - *H2 :* Test non paramétrique de **Kruskal–Wallis** selon le style, comparaisons deux à deux de **Wilcoxon avec correction de Holm**, corrélations de **Spearman** pour les variables continues et **régression linéaire multiple exploratoire** pour isoler l'effet propre de chaque facteur.
  - *H4 :* Test de **Wilcoxon** comparant les catégories masculines et féminines, et corrélations de **Spearman** entre la concordance ($\rho$) et la taille du réseau ou la part de classés peu actifs.
  - *H3 :* Comparaison des taux de réussite des favoris désignés par chaque classement sur les 365 jours suivants, accompagnés d'intervalles de confiance binomiaux à 95 % et d'un **test de McNemar** sur les combats où les deux classements divergent.

### Outils logiciels
L'ensemble de la chaîne de traitement, d'analyse et de visualisation a été développé sous **R** à l'aide de notebooks R Markdown (voir **Annexe A** pour le détail du pipeline et des bibliothèques mobilisées).

## 2.3 Justification des choix techniques et stratégies d'estimation

1. **Choix d'une fenêtre glissante de 3 ans :** Un combattant UFC dispute typiquement deux à trois combats par an. Sur une fenêtre d'un an (par exemple les poids légers en 2023), seuls 20 % des combattants appartiennent à la même composante connexe, contre 97 % sur une fenêtre de trois ans (2021–2023). Cette durée correspond par ailleurs à la durée médiane des carrières actives et assure un maillage suffisant pour calculer un PageRank stable.
2. **Stratification par catégorie de poids et par genre :** Les hommes et les femmes ne s'affrontant jamais, leurs réseaux forment des composantes strictement disjointes. De plus, la morphologie des combats diffère selon le poids (les poids lourds frappent moins fréquemment que les poids mouches). Les réseaux sont donc construits séparément par division, et les indicateurs de style sont standardisés à l'intérieur de chaque catégorie (avec repli sur une standardisation globale lorsque la catégorie compte moins de 20 combattants éligibles).
3. **Prévention de toute fuite d'information temporelle :** Les statistiques de carrière agrégées fournies dans le jeu de données brut étant figées à la date de collecte (mars 2024), elles ne sont pas utilisées afin d'éviter d'introduire de l'information future dans les analyses historiques. Pour tester H2, les styles de combat sont recalculés dynamiquement sur la même fenêtre de trois ans précédant chaque photo annuelle. De même, la méthode de victoire est volontairement exclue de la construction des styles afin de servir de critère de validation externe indépendant.
4. **Calcul des taux par cumul et seuils d'éligibilité :** Les cinq indicateurs de style sont calculés par cumul sur l'ensemble des combats de la fenêtre (total des actions divisé par la durée totale combattue) plutôt qu'en moyenne combat par combat, ce qui évite de donner un poids excessif aux combats très courts. Un seuil minimal de 5 combats et 45 minutes cumulées est imposé pour attribuer un style ; en deçà, les taux sont trop instables et le combattant est classé « Indéterminé ».
5. **Arbitrage sur le nombre de styles ($k = 4$) et l'algorithme de communautés :** Bien que l'indice de silhouette soit légèrement plus élevé pour deux groupes (autour de 0,2–0,3, traduisant un continuum de profils plutôt que des classes hermétiques), une partition binaire (« frappeurs » contre « combattants au sol ») serait trop grossière pour tester H2 ; retenir quatre groupes concilie lisibilité métier et perte minimale de silhouette. Pour la détection de communautés, l'algorithme Walktrap a été préféré car il est déterministe, gère les arêtes multiples (revanches) et ignore le sens des victoires pour regrouper ceux qui s'affrontent. L'indice ARI complète systématiquement la NMI afin de neutraliser l'inflation artificielle de cette dernière en présence de nombreuses petites communautés.
6. **Tests non paramétriques, pré-enregistrement et analyses de robustesse :** La distribution du PageRank étant fortement asymétrique, les tests non paramétriques (Spearman, Kendall, Wilcoxon, Kruskal–Wallis) sont privilégiés. Dans la régression exploratoire de H2, la part de victoires par décision est écartée pour éviter une quasi-colinéarité avec les parts de victoires par KO et par soumission. Enfin, la méthodologie principale a été pré-enregistrée avant exécution et doublée d'une batterie d'analyses de sensibilité présentées en **Annexe B**.

---

# 3. Analyse des données

## 3.1 Présentation du cadre des données

Les données mobilisées proviennent d'un jeu de données public compilé sur Kaggle (*UFC complete dataset, 1994–2024*), structuré autour de trois tables complémentaires :

1. **Table des combats (`large_dataset.csv`) :** Elle rassemble **7 439 combats UFC** disputés entre 1994 et le **23 mars 2024**, décrits par **95 variables**. Chaque ligne correspond à un combat et renseigne l'identité des deux adversaires (coin rouge et coin bleu), le vainqueur (aucun match nul ni combat sans décision ne figure dans cette table), la catégorie, l'enjeu de titre, la méthode et le round de fin, ainsi que les statistiques détaillées du combat et des carrières.
2. **Table des événements (`completed_events_small.csv`) :** Elle répertorie **683 événements UFC** (nom, date et lieu) et permet d'associer une date exacte à chacun des 7 439 combats.
3. **Historique des classements officiels (`rankings_history.csv`) :** Elle contient **100 065 enregistrements** couvrant l'évolution quasi hebdomadaire des classements officiels UFC par division du **4 février 2013 au 2 juin 2026** (date, catégorie, combattant, rang brut).

## 3.2 Codebook des variables

Le **Tableau 1** présente le dictionnaire des variables brutes mobilisées ainsi que des principales variables construites pour l'analyse. Dans la suite du rapport, conformément aux consignes rédactionnelles, nous désignons les variables par leur signification plutôt que par leur identifiant technique.

| Code | Définition | Unité | Source | Traitement |
|---|---|---|---|---|
| `event_name` / `event` | Nom de l'événement UFC | Texte | Combats / Événements | Clé de jointure exacte (683/683 événements appariés) |
| `date` | Date de l'événement | Date | Événements / Classements | Conversion depuis le format anglophone vers le format Date ISO |
| `r_fighter`, `b_fighter` | Noms des combattants (coin rouge et coin bleu) | Texte | Combats | Redéfinition en gagnant et perdant ; harmonisation de la casse et de 13 alias |
| `winner` | Coin victorieux du combat (`Red` / `Blue`) | Catégorielle | Combats | Détermine l'orientation de l'arête (perdant vers gagnant) |
| `weight_class` / `weightclass` | Catégorie de poids du combat ou du classement | Texte | Combats / Classements | Extraction des 15 catégories canoniques ; exclusion du *Pound-for-Pound* et *Women's Featherweight* |
| `gender` | Genre de la division (`Men` / `Women`) | Catégorielle | Combats | Recodage en Hommes / Femmes ; séparation stricte des réseaux |
| `is_title_bout` | Indicateur de combat pour une ceinture | Binaire (0/1) | Combats | Conversion en booléen (`titre`) |
| `method` | Méthode officielle d'arrêt ou de décision | Texte | Combats | Regroupement en 4 modalités : KO, Soumission, Décision, Autre |
| `finish_round`, `time_sec` | Round de fin et secondes écoulées dans le dernier round | Entier / Secondes | Combats | Calcul de la durée du combat : $(\text{round} - 1) \times 300 + \text{temps}$ |
| `r_sig_str`, `b_sig_str` | Nombre de frappes significatives réussies dans le combat | Coups | Combats | Agrégation par combattant et division par les minutes combattues (`frappes_min`) |
| `r_kd`, `b_kd` | Nombre de *knockdowns* infligés | Événements | Combats | Agrégation et normalisation pour 15 minutes (`kd_15`) |
| `r_td`, `b_td` | Nombre d'amenées au sol réussies | Actions | Combats | Agrégation et normalisation pour 15 minutes (`amenees_15`) |
| `r_ctrl_sec`, `b_ctrl_sec` | Temps de contrôle au sol | Secondes | Combats | Ratio sur la durée totale combattue (`part_controle`) |
| `r_sub_att`, `b_sub_att` | Nombre de tentatives de soumission | Tentatives | Combats | Agrégation et normalisation pour 15 minutes (`soumissions_15`) |
| `r_age`, `b_age` | Âge du combattant à la date de collecte (mars 2024) | Années | Combats | Reconstruction de l'âge au premier combat par soustraction de l'ancienneté |
| `rank` | Rang officiel brut dans le classement UFC | Entier (0 à 15) | Classements | Suppression des manquants/vacants ; décalage vers `position` (1 = champion à 16) |
| `pagerank` | Centralité PageRank dans le sous-réseau (3 ans) | Score $\in [0,1]$ | Construit (`igraph`) | Calculé avec $d = 0,85$ ; converti en rang (`rang_pr`) et en PageRank relatif |
| `ecart` | Différence entre rang PageRank et rang officiel | Places | Construit | `rang_pr - rang_officiel` (> 0 : sur-classé par le classement officiel) |
| `style` | Style de combat dominant sur la fenêtre | Catégorielle (5) | Construit (`kmeans`) | Standardisation par catégorie puis classification en 4 styles + Indéterminé |
| `activite`, `anciennete` | Nombre de combats (3 ans) et durée depuis le 1er combat UFC | Combats / Années | Construit | Agrégation sur la fenêtre et calcul par différence de dates |

: Tableau 1 — Codebook des variables brutes et construites.

## 3.3 Prétraitement et nettoyage des données

Plusieurs étapes de nettoyage et de contrôle d'intégrité ont été appliquées avant toute modélisation :

1. **Appariement temporel et vérification d'exhaustivité :** La fusion des tables de combats et d'événements par le nom d'événement a été contrôlée automatiquement afin de garantir qu'aucun combat ne soit dépourvu de date (100 % de correspondance sur les 683 événements).
2. **Normalisation des intitulés de catégories :** Les libellés comportant des mentions de ceinture ou de tournois (par exemple *« UFC Interim Lightweight Title »*) ont été ramenés à leur division canonique par expression régulière. Les tournois historiques des premiers UFC sans limite de poids ont été classés en *Open Weight*.
3. **Recodage des méthodes de victoire et calcul des durées :** Les issues ont été consolidées en quatre modalités (*KO* incluant les arrêts médicaux, *Soumission*, *Décision* unanime/partagée/majoritaire, et *Autre* pour les disqualifications). La durée des combats est reconstituée sur la base de rounds de 5 minutes (approximation connue pour les tout premiers événements UFC).
4. **Assainissement des classements officiels :** Les lignes correspondant à des titres vacants ou à des rangs illisibles ont été écartées, et les rangs officiels (initialement codés à 0 pour le champion) ont été décalés de 1 à 16 afin de permettre le calcul direct des rangs et écarts.
5. **Harmonisation des identités et gestion d'homonymie :** Avant correction, 97,9 % des lignes du classement officiel correspondaient déjà exactement aux noms de la base des combats. L'harmonisation de 13 paires d'alias connus (tels que *Cris Cyborg* / *Cristiane Justino* ou *Jacare Souza* / *Ronaldo Souza*) et une mise en correspondance insensible à la casse ont permis de résorber la quasi-totalité des écarts restants. Par ailleurs, un cas d'homonymie avéré (*Bruno Silva*, désignant à la fois un poids moyen et un poids mouche) a été traité explicitement : bien séparés dans les réseaux par division, ces deux athlètes reçoivent le style « Indéterminé » afin de ne pas mélanger leurs statistiques.

## 3.4 Sélection des données et des variables

- **Sélection des divisions :** Pour la comparaison avec les classements officiels, les classements toutes catégories (*Pound-for-Pound*) ont été exclus car ils ne correspondent pas à un réseau de confrontations directes, ainsi que la catégorie *Women's Featherweight*, souvent réduite à la seule championne. L'analyse porte ainsi sur **11 divisions** (8 masculines et 3 féminines). Dans l'analyse exploratoire des communautés, seules les catégories comptant au moins 150 combats sur la période 2010–2023 ont été retenues.
- **Critères d'inclusion des « photos » et des combattants :** Une catégorie à une date donnée n'est intégrée aux tests H1, H2 et H4 que si au moins **10 combattants classés** disposent d'un PageRank sur la fenêtre de 3 ans. Pour l'hypothèse H3, les photos de janvier 2024 sont exclues car l'horizon de prédiction d'un an dépasse la fin des données de combats (mars 2024). Pour le calcul de l'indice de Jaccard (H1), la sélection du top PageRank est restreinte aux combattants actifs (au moins un combat dans les 18 mois précédents). Enfin, les combattants au style « Indéterminé » sont exclus des comparaisons de styles dans H2.
- **Sélection des variables de style :** Seules les cinq variables de taux décrivant l'orientation tactique (frappe, puissance, lutte, contrôle, soumission) ont été conservées. Les pourcentages de précision et de défense (qui mesurent davantage le niveau que le style), la garde (droitier/gaucher), les statistiques de carrière arrêtées en 2024 et la méthode de victoire ont été écartés.

## 3.5 Analyse descriptive des données (univariée et bivariée)

### Dynamique temporelle, démographie et durée des carrières
L'activité de l'UFC a connu une forte expansion, passant de quelques événements annuels dans les années 1990 à **une quarantaine d'événements par an à partir de 2014** (l'année 2024 étant tronquée au 23 mars). Les catégories féminines n'apparaissent dans les données qu'à partir de **2013**.

[À AJOUTER : Figure 1 — Évolution annuelle du nombre d'événements et du nombre de combats par genre (à exporter en image statique depuis les graphiques interactifs du notebook exploratoire).]

Sur l'ensemble de la période (1994–2024), la base recense **2 472 combattants uniques**, dont **2 237 hommes (90,5 %)** et **235 femmes (9,5 %)**. L'âge médian d'entrée à l'UFC est très similaire selon le genre : **27,4 ans** chez les hommes (intervalle interquartile : 25,1–30,0 ans) et **27,7 ans** chez les femmes (24,9–30,3 ans). Parmi ces 2 472 combattants, **416 n'ont disputé qu'un seul combat UFC (16,8 %)**. La durée médiane de carrière à l'UFC est de **1,8 an** ; seuls 561 combattants dépassent cinq ans de carrière et 118 atteignent dix ans ou plus. Cette brièveté des carrières justifie directement le choix d'une fenêtre glissante de trois ans pour la construction des réseaux.

[À AJOUTER : Figure 2 — Distribution de l'âge d'entrée à l'UFC selon le genre et distribution des durées de carrière (à exporter depuis le notebook exploratoire).]

### Propriétés structurelles des réseaux par catégorie (fenêtre 2021–2023)
Le **Tableau 2** synthétise les indicateurs globaux des onze réseaux de divisions sur la fenêtre complète la plus récente (combats de 2021 à 2023). Les réseaux comptent entre **47 combattants** (poids coqs féminins, 51 combats) et **139 combattants** (poids légers masculins, 201 combats). Ils sont **très peu denses** (densité non orientée comprise entre 0,021 et 0,055) : chaque combattant n'affronte qu'une faible fraction de sa division. Néanmoins, les **distances moyennes restent courtes (de 3,56 à 4,99 combats)** pour des diamètres compris entre 8 et 13, ce qui est caractéristique d'une structure de « petit monde ». La **réciprocité est quasi nulle** (de 0 à 0,039), les revanches au résultat inversé étant exceptionnelles sur trois ans.

| Catégorie | Combattants | Combats | Densité (non orientée) | Réciprocité | Distance moyenne | Diamètre | Clustering | Composantes fortes (max) |
|---|---|---|---|---|---|---|---|---|
| Mouches (H) | 66 | 95 | 0,043 | 0,022 | 4,19 | 10 | 0,037 | 65 (2) |
| Coqs (H) | 127 | 169 | 0,021 | 0,000 | 4,86 | 12 | 0,035 | 125 (3) |
| Plumes (H) | 128 | 170 | 0,021 | 0,000 | 4,78 | 10 | 0,060 | 123 (4) |
| Légers (H) | 139 | 201 | 0,021 | 0,000 | 4,99 | 13 | 0,050 | 135 (3) |
| Welters (H) | 122 | 181 | 0,024 | 0,000 | 4,68 | 11 | 0,046 | 119 (4) |
| Moyens (H) | 109 | 181 | 0,031 | 0,011 | 4,01 | 9 | 0,057 | 96 (11) |
| Mi-lourds (H) | 70 | 103 | 0,042 | 0,000 | 4,04 | 9 | 0,106 | 54 (9) |
| Lourds (H) | 63 | 107 | 0,055 | 0,000 | 3,56 | 9 | 0,148 | 54 (7) |
| Pailles (F) | 64 | 100 | 0,049 | 0,000 | 3,79 | 9 | 0,118 | 53 (6) |
| Mouches (F) | 74 | 107 | 0,040 | 0,000 | 3,78 | 8 | 0,056 | 72 (3) |
| Coqs (F) | 47 | 51 | 0,046 | 0,039 | 3,87 | 9 | 0,093 | 44 (3) |

: Tableau 2 — Indicateurs structurels globaux des réseaux par catégorie (combats 2021–2023).

Sur le graphe complet (1994–2024), l'ajustement d'une loi de puissance sur la distribution des degrés (seuil minimal de 14 combats, exposant $\gamma = 4,20$ sur 269 combattants en queue de distribution) est comparé au modèle hybride de Jackson et Rogers. Ce dernier ajuste très fidèlement l'ensemble de la courbe de survie ($R^2 = 0,945$) avec une part estimée de liens formés au hasard $a = 0,819$ ($r = 4,53$), traduisant un mécanisme d'attachement préférentiel seulement partiel (voir **Figure 3** et **Annexe B** pour la comparaison visuelle avec le modèle de Barabási–Albert).

![Figure 3 — Distribution cumulée des degrés (échelle log-log) et ajustement de la loi de puissance et du modèle hybride de Jackson–Rogers.](../resultats/figures/distribution_degres.png)

### Analyses bivariées : cohérence hiérarchique, communautés et centralités
Sur l'ensemble des onze divisions en 2021–2023, on dénombre **98 triangles de combats**, dont **79 transitifs** et **19 cycliques** (soit **19,4 %**, un taux inférieur au seuil aléatoire de 25 % mais non significativement différent sur cet effectif, test binomial $p = 0,243$). La hiérarchie sportive présente donc globalement peu de contradictions cycliques, bien que certaines divisions comme les mi-lourds (5 triangles cycliques sur 11) ou les poids pailles féminins (4 sur 12) comportent davantage de boucles locales.

L'analyse bivariée des centralités sur les réseaux 2021–2023 montre une **très forte corrélation de rang entre le PageRank et le nombre de victoires ($\rho = 0,935$)**, ainsi qu'entre le nombre d'adversaires différents et l'intermédiarité ($\rho = 0,938$). En outre, comme le résume le **Tableau 3**, les combattants classés officiellement au 1er janvier 2024 affichent des valeurs médianes très significativement supérieures aux non-classés sur toutes les dimensions de centralité, en particulier pour le PageRank (médiane de 0,0207 contre 0,0054, $p = 2,32 \times 10^{-60}$). La **Figure 4** illustre cette structuration sur deux catégories contrastées : les poids légers masculins (réseau vaste et très compétitif) et les poids pailles féminins (réseau plus resserré).

| Indicateur de centralité | Médiane (classés) | Médiane (non-classés) | p-valeur (Wilcoxon) |
|---|---|---|---|
| Nombre de victoires (degré entrant) | 3,000 | 1,000 | $2,77 \times 10^{-48}$ |
| Nombre d'adversaires (degré total) | 4,000 | 2,000 | $4,46 \times 10^{-34}$ |
| Proximité (normalisée) | 0,264 | 0,228 | $1,33 \times 10^{-17}$ |
| Intermédiarité (normalisée) | 0,045 | 0,014 | $4,00 \times 10^{-20}$ |
| Centralité de vecteur propre | 0,465 | 0,117 | $5,48 \times 10^{-40}$ |
| PageRank ($d = 0,85$) | 0,021 | 0,005 | $2,32 \times 10^{-60}$ |

: Tableau 3 — Comparaison des centralités entre combattants classés et non classés au 1er janvier 2024 (toutes catégories confondues).

![Figure 4a — Réseau des poids légers masculins (2021–2023) : taille proportionnelle au PageRank, nœuds orangés numérotés selon le rang officiel.](../resultats/figures/reseau_legers_2021_2023.png)

![Figure 4b — Réseau des poids pailles féminins (2021–2023) : taille proportionnelle au PageRank, nœuds orangés numérotés selon le rang officiel.](../resultats/figures/reseau_pailles_2021_2023.png)

Enfin, la confrontation entre les communautés détectées par Walktrap et les attributs des combattants montre que le réseau des affrontements s'organise par **catégorie de poids** au niveau global et par **génération temporelle** au sein de chaque division, mais **ne reflète pas les styles de combat** (indice ARI compris entre $-0,03$ et $+0,04$ et assortativité quasi nulle dans toutes les catégories). À l'échelle individuelle, les *Frappeurs KO* obtiennent toutefois un PageRank relatif moyen plus élevé que les *Spécialistes soumission* dans plusieurs catégories masculines (poids lourds, moyens, coqs et plumes) ainsi qu'en poids pailles féminins.

---

# 4. Analyse et discussion des résultats

## 4.1 Présentation et interprétation des résultats obtenus

### H1 — Concordance modérée entre classement officiel et PageRank
Sur les **116 observations annuelles** (photos catégorie × date entre 2014 et 2024) remplissant le critère d'inclusion d'au moins 10 combattants classés présents dans le réseau, l'hypothèse **H1 est pleinement soutenue**. La médiane de la corrélation de rang de Spearman s'établit à **$\rho = 0,506$** (test de Wilcoxon unilatéral contre $0$ : $p = 2,56 \times 10^{-20}$), avec une médiane de Kendall $\tau_b = 0,372$ et un indice de Jaccard médian de **0,524** entre les classés officiels et les meilleurs combattants actifs selon le PageRank. Seulement 8,6 % des photos dépassent le seuil de 0,8, confirmant que la concordance reste partielle.

Comme le détaille le **Tableau 4**, cette concordance est statistiquement positive dans chacune des onze divisions ($p \le 0,012$), mais varie fortement d'une catégorie à l'autre : elle atteint $\rho = 0,709$ chez les poids mouches masculins et $\rho = 0,668$ chez les poids pailles féminins, mais tombe à $\rho = 0,326$ chez les welters et $\rho = 0,161$ chez les poids légers masculins.

| Genre | Catégorie | Photos | Spearman ($\rho$ médian) | Q1 – Q3 ($\rho$) | Kendall ($\tau_b$ médian) | Jaccard médian | p-valeur ($\rho > 0$) |
|---|---|---|---|---|---|---|---|
| Femmes | Pailles (F) | 10 | 0,668 | 0,579 – 0,774 | 0,492 | 0,642 | 0,003 |
| Femmes | Coqs (F) | 11 | 0,517 | 0,490 – 0,716 | 0,402 | 0,600 | 0,002 |
| Femmes | Mouches (F) | 7 | 0,454 | 0,415 – 0,563 | 0,366 | 0,524 | 0,011 |
| Hommes | Mouches (H) | 11 | 0,709 | 0,602 – 0,819 | 0,550 | 0,600 | 0,002 |
| Hommes | Lourds (H) | 11 | 0,574 | 0,417 – 0,716 | 0,450 | 0,600 | 0,002 |
| Hommes | Coqs (H) | 11 | 0,565 | 0,465 – 0,679 | 0,427 | 0,455 | 0,002 |
| Hommes | Mi-lourds (H) | 11 | 0,506 | 0,372 – 0,675 | 0,350 | 0,600 | 0,003 |
| Hommes | Moyens (H) | 11 | 0,432 | 0,290 – 0,502 | 0,317 | 0,455 | 0,003 |
| Hommes | Plumes (H) | 11 | 0,429 | 0,255 – 0,701 | 0,333 | 0,455 | 0,004 |
| Hommes | Welters (H) | 11 | 0,326 | 0,006 – 0,578 | 0,183 | 0,391 | 0,012 |
| Hommes | Légers (H) | 11 | 0,161 | 0,074 – 0,322 | 0,101 | 0,455 | 0,003 |

: Tableau 4 — Concordance entre classement officiel et PageRank par catégorie de poids (2014–2024).

Par ailleurs, la comparaison par zone confirme que l'accord est nettement meilleur au sommet de la hiérarchie : l'écart de rang absolu médian pour le champion et les quatre premiers prétendants est de **2,80 places**, contre **3,77 places** pour les positions 6 à 16 (test de Wilcoxon apparié unilatéral : $p = 7,84 \times 10^{-5}$).

[À AJOUTER : Figure 5 — Évolution annuelle de la corrélation de Spearman par catégorie de poids entre 2014 et 2024 (à exporter depuis le notebook de comparaison des classements).]

### H2 — Absence d'effet du style de combat, mais rôle majeur de l'activité et de l'ancienneté
L'analyse porte sur **240 couples combattant × catégorie** disposant d'un style identifié. Comme le montre le **Tableau 5**, l'hypothèse **H2 est rejetée** : les différences d'écart de rang entre les quatre styles de combat ne sont pas statistiquement significatives (test de Kruskal–Wallis : $p = 0,168$ ; toutes les p-valeurs ajustées deux à deux sont supérieures à 0,52). De même, la corrélation entre l'écart de rang et la proportion de victoires par KO est proche de zéro et non significative ($\rho = -0,065$, $p = 0,320$), tout comme celle avec la part de victoires par décision ($\rho = 0,019$, $p = 0,776$).

| Style de combat | Effectif | Écart médian (places) | Écart moyen (places) |
|---|---|---|---|
| Complet / polyvalent | 115 | $-0,60$ | $-1,06$ |
| Frappeur KO | 50 | $-0,55$ | $-1,37$ |
| Lutteur / contrôle | 50 | $-1,62$ | $-2,23$ |
| Spécialiste soumission | 25 | $-1,33$ | $-2,59$ |

: Tableau 5 — Écart moyen entre rang PageRank et rang officiel selon le style de combat (un écart positif indique un sur-classement officiel).

En revanche, l'analyse des variables continues et la régression linéaire multiple exploratoire ($R^2 = 0,239$, $R^2_{\text{ajusté}} = 0,215$) mettent en évidence deux mécanismes explicatifs robustes :
1. **L'activité récente (nombre de combats dans la fenêtre de 3 ans) :** fortement corrélée négativement à l'écart de rang ($\rho = -0,433$, $p = 2,13 \times 10^{-12}$ ; coefficient linéaire $= -1,26$, $p < 0,0001$). Un combattant très actif accumule des victoires qui gonflent son PageRank par rapport à son rang officiel, tandis que les combattants moins actifs (champions combattant rarement, blessés) conservent leur place dans le classement des journalistes.
2. **L'ancienneté à l'UFC :** corrélée positivement à l'écart de rang ($\rho = +0,142$, $p = 0,028$ ; coefficient linéaire $= +0,25$, $p = 0,0054$). À activité et style égaux, les vétérans installés bénéficient d'une inertie ou d'une prime de réputation dans le classement officiel par rapport à leur centralité récente.

[À AJOUTER : Figure 6 — Boîtes à moustaches de la distribution de l'écart de rang moyen selon le style de combat (à exporter depuis le notebook de comparaison des classements).]

### H4 — Une concordance plus élevée dans les plus petites divisions
À l'inverse de l'hypothèse **H4**, la concordance avec le classement officiel est **plus élevée dans les catégories féminines** ($\rho_{\text{médian}} = 0,572$, taille médiane de 45 combattants) que dans les catégories masculines ($\rho_{\text{médian}} = 0,478$, taille médiane de 103 combattants), à la limite de la significativité statistique ($p = 0,0502$). Plus nettement encore, la corrélation entre la concordance et la taille du réseau est **significativement négative** ($\rho = -0,396$, $p = 1,11 \times 10^{-5}$), tandis que la proportion de classés peu actifs n'a pas d'effet significatif ($\rho = 0,074$, $p = 0,432$).

Ce résultat renforce l'interprétation de H1 : la concordance modérée observée globalement ne résulte pas d'une instabilité du PageRank sur de petits graphes. Au contraire, dans les divisions les plus peuplées et les plus concurrentielles (comme les poids légers et les poids welters), la densité de talents et les trajectoires croisées créent davantage de divergences entre la réputation établie et la performance récente en réseau.

[À AJOUTER : Figure 7 — Nuage de points de la concordance (corrélation de Spearman) en fonction de la taille du réseau et du genre (à exporter depuis le notebook de comparaison des classements).]

### H3 — Pouvoir prédictif comparé sur les combats ultérieurs
Sur **820 combats** disputés dans les 365 jours suivant chaque photo annuelle (2014–2023) entre deux combattants classés, le favori désigné par le classement officiel l'emporte dans **56,7 %** des cas (IC 95 % : [53,2 % ; 60,1 %]), contre **52,9 %** pour le favori désigné par le PageRank (IC 95 % : [49,4 % ; 56,4 %]). Sur les **301 combats où les deux classements désignent un favori différent**, l'écart n'est pas statistiquement significatif au seuil de 5 % (test de McNemar : $p = 0,084$). Ce résultat exploratoire ne permet pas de conclure à la supériorité d'un classement sur l'autre, même si le panel officiel conserve un léger avantage descriptif, vraisemblablement parce qu'il intègre l'état de forme immédiat ou le déclin récent d'un athlète.

### Robustesse et valeur ajoutée du PageRank par rapport au bilan simple
Les analyses de sensibilité détaillées en **Annexe B** (**Tableau 6**) montrent que la médiane de $\rho$ reste stable autour de **0,51** lorsqu'on ignore les revanches ($\rho = 0,506$), lorsqu'on modifie le facteur d'amortissement ($d = 0,95$ donne $\rho = 0,507$ ; $d = 0,5$ donne $\rho = 0,403$), lorsqu'on exige au moins deux combats ($\rho = 0,529$) ou lorsqu'on répète l'analyse sur l'ensemble des **4 302 classements hebdomadaires** ($\rho = 0,509$, Jaccard $= 0,524$). Seule une fenêtre réduite à 2 ans dégrade nettement l'accord ($\rho = 0,304$) en raison de la fragmentation excessive du graphe.

Enfin, l'analyse complémentaire non pré-enregistrée démontre que le PageRank ne se réduit pas à un simple comptage des victoires : sur les 116 mêmes photos, le classement officiel concorde **nettement mieux avec le PageRank ($\rho = 0,506$)** qu'avec le nombre brut de victoires ($\rho = 0,309$, Wilcoxon apparié $p = 3,68 \times 10^{-14}$) ou le solde victoires–défaites ($\rho = 0,347$, $p = 1,22 \times 10^{-10}$).

## 4.2 Comparaison avec d'autres approches et les attentes initiales

La confrontation de nos résultats aux travaux existants et aux attentes pré-enregistrées met en lumière trois enseignements principaux :

- **Recouvrement du haut de tableau :** Notre indice de Jaccard médian de **0,524** se situe dans le haut de la fourchette rapportée par Castillo et al. (2025) (0,15 à 0,54, le plus souvent entre 0,30 et 0,45). Les journalistes et le réseau s'accordent donc relativement bien sur l'identité des membres de l'élite d'une division (en particulier le champion et le top 5), même si leur ordre interne diffère sensiblement.
- **Pouvoir prédictif en sports de combat :** Les taux de réussite observés pour H3 (52,9 % à 56,7 %) sont légèrement inférieurs à l'intervalle de 60 à 70 % initialement anticipé à la suite des travaux de Radicchi (2011) sur le tennis. Cette différence s'explique par la nature même du *matchmaking* UFC entre combattants déjà classés : en opposant des adversaires de rangs proches et en raison de l'incertitude inhérente au MMA (issue possible sur un seul coup), l'aléa sportif reste très élevé parmi les prétendants du top 15.
- **Réévaluation de l'hypothèse du « biais spectaculaire » :** Alors que notre intuition initiale supposait un biais du panel officiel en faveur des frappeurs spectaculaires (H2), l'analyse montre que ce mécanisme n'est pas confirmé. Comme l'avait déjà laissé entrevoir l'analyse exploratoire par strate, si les *Frappeurs KO* apparaissent parfois mieux placés dans certaines divisions masculines, c'est déjà le cas dans le réseau sportif lui-même (PageRank), et non le produit d'une surévaluation médiatique. La véritable source d'écart réside dans la **dynamique temporelle** : le PageRank sur trois ans réagit fortement au volume récent de victoires, alors que le classement officiel incorpore une mémoire plus longue et préserve le statut des vétérans moins actifs.

## 4.3 Limites rencontrées

Plusieurs limites méthodologiques et empiriques doivent être soulignées :

1. **Inertie du fenêtrage uniforme et absence de pondération temporelle :** Sur une fenêtre de trois ans, une victoire obtenue 35 mois avant la date d'évaluation pèse autant qu'une victoire obtenue la veille. Le PageRank ne tient pas compte non plus de la manière dont la victoire est acquise (KO net vs décision partagée) ni des combats disputés en dehors de l'UFC avant l'arrivée du combattant dans l'organisation.
2. **Effet de troncature et taille des sous-graphes :** Les combattants entrant récemment à l'UFC ou combattant peu souvent n'ont qu'une ou deux arêtes dans la fenêtre, ce qui limite la précision de leur PageRank. Inversement, certaines catégories féminines récentes (notamment les poids mouches féminins, apparus tardivement) ne fournissent que 7 photos exploitables.
3. **Limites de la typologie des styles :** Les indices de silhouette compris entre 0,2 et 0,3 indiquent que les styles de combat forment un continuum plutôt que des classes nettement séparées ; environ un combattant classé sur deux étant « Complet / polyvalent », l'effet propre d'un style extrême peut être atténué. De plus, deux athlètes homonymes (*Bruno Silva*) ont dû être exclus de l'analyse des styles.
4. **Absence de prise en compte des facteurs extra-sportifs directs :** Les données ne contiennent pas d'indicateurs directs de popularité médiatique (ventes de *pay-per-view*, abonnés sur les réseaux sociaux, temps d'antenne), ce qui oblige à approximer l'attractivité commerciale par le style de combat et la fréquence de KO.

---

# 5. Conclusion générale et perspectives

## 5.1 Rappel de la problématique et de la méthodologie

Ce mémoire visait à évaluer si le classement officiel de l'UFC, établi de manière subjective par des journalistes, reflète fidèlement la hiérarchie sportive issue des combats ou s'il avantage certains profils spectaculaires. Pour y répondre, nous avons modélisé 7 439 combats UFC (1994–2024) sous forme de réseaux orientés du perdant vers le gagnant par catégorie de poids, sur des fenêtres glissantes de trois ans, et estimé la valeur sportive de chaque combattant par l'algorithme PageRank ($d = 0,85$). L'ensemble de l'analyse principale comparant ces centralités à l'historique des classements officiels (2014–2024) a été conduit selon un protocole pré-enregistré complété par des tests de robustesse.

## 5.2 Synthèse des résultats principaux

Les résultats empiriques apportent une réponse nuancée à nos quatre questions de recherche :
- **Une concordance réelle mais partielle (H1 soutenue) :** Le classement officiel et le PageRank présentent une corrélation modérée ($\rho = 0,506$, Jaccard $= 0,524$), nettement plus forte au sommet de la hiérarchie (champion et top 5) que dans le reste du top 15. De plus, le PageRank surpasse significativement le simple nombre de victoires ou le solde pour expliquer le classement officiel.
- **Un décalage temporel plutôt qu'un biais de spectacle (H2 rejetée) :** Contrairement à notre hypothèse de départ, les frappeurs KO ne sont pas significativement sur-classés par le panel officiel. Les écarts s'expliquent principalement par l'activité récente (favorisant le PageRank) et par l'ancienneté à l'UFC (favorisant le classement officiel par un effet de réputation et d'inertie).
- **Une divergence accentuée dans les grandes divisions (H4 infirmée) :** La concordance est plus élevée dans les catégories féminines et diminue avec la taille du réseau ($\rho = -0,396$), montrant que les écarts observés traduisent la complexité compétitive des grandes divisions plutôt qu'une faiblesse du PageRank sur de petits graphes.
- **Un pouvoir prédictif comparable (H3 exploratoire) :** Sur 820 combats futurs entre classés, aucun des deux classements ne surpasse significativement l'autre (56,7 % contre 52,9 %, $p = 0,084$).

## 5.3 Contributions du mémoire, apports scientifiques et applicatifs

Sur le plan scientifique, ce travail illustre la pertinence des mesures de centralité spectrale orientées pour évaluer des compétitions à graphe incomplet et montre l'intérêt d'une démarche pré-enregistrée en science des données appliquée au sport. Il met également en évidence que l'ajustement par un modèle hybride (Jackson–Rogers) décrit fidèlement la structure d'appariement d'une ligue professionnelle, mieux qu'un modèle d'attachement préférentiel pur.

Sur le plan applicatif, l'approche propose un outil objectif, transparent et reproductible de suivi de la hiérarchie sportive. Un tel indicateur basé sur le PageRank pourrait servir de garde-fou ou d'aide à la décision pour les panels de journalistes, les analystes sportifs ou les promoteurs souhaitant objectiver la légitimité d'un prétendant au titre.

## 5.4 Perspectives d'amélioration et de recherche future

Plusieurs prolongements naturels se dégagent de cette étude :
1. **PageRank pondéré par la récence et la manière de gagner :** Introduire une décroissance exponentielle du poids des combats avec le temps (demi-vie temporelle) afin de réduire le décalage d'inertie entre victoires anciennes et forme immédiate, et pondérer les arêtes selon la netteté de la victoire (arrêt avant la limite vs décision partagée).
2. **Comparaison avec des modèles dynamiques bayésiens :** Confronter le PageRank glissant à des modèles séquentiels tels que **Elo** ou **TrueSkill**, qui mettent à jour la cote d'un combattant après chaque combat en intégrant l'incertitude liée aux périodes d'inactivité.
3. **Intégration de variables médiatiques externes :** Enrichir le jeu de données avec des mesures directes de notoriété (audiences, ventes de *pay-per-view*, recherches en ligne ou activité sur les réseaux sociaux) afin de tester directement l'effet de la popularité commerciale sur les écarts de classement, indépendamment du style de combat.

---

# Annexes {.unnumbered}

## Annexe A — Chaîne de traitement, reproductibilité et outils utilisés {.unnumbered}

Conformément aux bonnes pratiques de reproductibilité, l'ensemble du projet est organisé sous forme de trois notebooks R Markdown autonomes et versionnés sur GitHub :

1. **`mma.Rmd` (Exploration et styles de combat) :** Importation des données Kaggle, jointure des dates d'événements, statistiques descriptives des carrières, construction de la typologie de styles par $k$-moyennes (critère de silhouette et validation par méthode de victoire), détection de communautés par Walktrap et analyse stratifiée par catégorie de poids.
2. **`description_reseaux.Rmd` (Description structurelle des réseaux) :** Calcul des indicateurs globaux par division sur 2021–2023, ajustement de la loi de puissance (Clauset et al., 2009), simulations comparatives face aux modèles de Barabási–Albert et de Jackson–Rogers, recensement des triades et comparaison des centralités entre combattants classés et non classés. Exportation des tables et figures dans `resultats/`.
3. **`comparaison_classements.Rmd` (Analyse pré-enregistrée H1–H4 et robustesse) :** Protocole rédigé et figé avant exécution (16/10/2026), incluant le journal transparent des écarts au plan (corrections de bugs techniques et ajout de l'analyse témoin sur le bilan de victoires).

**Environnement logiciel :** R (version 4.4) avec les bibliothèques `readr`, `dplyr`, `igraph`, `cluster`, `ggplot2`, `plotly`, `visNetwork` et `DT`.

## Annexe B — Analyses de robustesse et comparaisons complémentaires {.unnumbered}

Le **Tableau 6** présente l'ensemble des variantes méthodologiques exécutées pour vérifier la stabilité des conclusions de l'hypothèse H1 (section 4.1). Toutes les variantes maintiennent la corrélation médiane de Spearman nettement en dessous du seuil de 0,8, confirmant la robustesse du constat de concordance partielle.

| Variante méthodologique | Photos analysées | Spearman ($\rho$ médian) | Kendall ($\tau_b$ médian) | Jaccard médian |
|---|---|---|---|---|
| Principale (fenêtre 3 ans, $d = 0,85$, multigraphe) | 116 | 0,506 | 0,372 | 0,524 |
| Fenêtre temporelle réduite à 2 ans | 116 | 0,304 | 0,232 | 0,455 |
| Fenêtre temporelle étendue à 5 ans | 116 | 0,585 | 0,430 | 0,524 |
| PageRank avec amortissement $d = 0,50$ | 116 | 0,403 | 0,300 | 0,455 |
| PageRank avec amortissement $d = 0,95$ | 116 | 0,507 | 0,392 | 0,524 |
| Graphe simple (un lien par paire, revanches ignorées) | 116 | 0,506 | 0,372 | 0,524 |
| Classés ayant au moins 2 combats dans la fenêtre | 113 | 0,529 | 0,410 | 0,524 |
| Suivi hebdomadaire complet (2014–2024) | 4 302 | 0,509 | 0,377 | 0,524 |

: Tableau 6 — Analyse de robustesse de la concordance entre classement officiel et PageRank (H1).

La **Figure 8** complète la section 3.5 en illustrant visuellement la topologie des réseaux observés (poids légers masculins et poids pailles féminins) comparée à des réseaux simulés de même taille selon le modèle *scale-free* de Barabási–Albert et le modèle hybride de Jackson et Rogers ($a = 0,82$).

![Figure 8 — Comparaison visuelle des réseaux observés (2021–2023) aux modèles de Barabási–Albert et hybride de Jackson–Rogers.](../resultats/figures/trois_modeles.png)
