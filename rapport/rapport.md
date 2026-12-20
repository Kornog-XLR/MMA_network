---
title: "Analyse des réseaux de combats de MMA : hiérarchie sportive par PageRank et comparaison au classement officiel de l'UFC"
subtitle: "Mémoire de Master 2 — Mathématiques Appliquées, Statistiques (MAS)"
author:
  - "Adrien ALBALADEJO"
  - "Nicolas STÉPHAN"
date: "20 décembre 2026"
lang: fr
fontsize: 12pt
linestretch: 1.2
geometry: margin=2.5cm
toc: true
toc-title: "Table des matières"
number-sections: true
header-includes:
  - \usepackage{ragged2e}
  - \justifying
---

# Page de garde {.unnumbered .unlisted}

- **Établissement :** Université de Rennes — Faculté des Sciences Économiques
- **Filière :** Master 2 Mathématiques Appliquées, Statistiques (MAS) — Science des Données et Prévision (SDSP)
- **Titre du mémoire :** Analyse des réseaux de combats de MMA : hiérarchie sportive par PageRank et comparaison au classement officiel de l'UFC
- **Étudiants :** Adrien ALBALADEJO et Nicolas STÉPHAN
- **Encadrant :** Mathieu LAMBOTTE
- **Date :** 20 décembre 2026

\newpage

# Résumé {.unnumbered}

**Objectifs :** Ce mémoire évalue si le classement officiel de l'Ultimate Fighting Championship (UFC), établi chaque semaine par un panel de journalistes, reflète fidèlement la hiérarchie sportive des combattants ou s'il favorise indûment les profils les plus spectaculaires. Pour établir une référence objective fondée uniquement sur les résultats sportifs, nous modélisons l'ensemble des combats sous la forme de réseaux orientés par division de poids et confrontons la centralité sportive issue du PageRank au classement officiel.

<<<<<<< HEAD
**Méthode :** À partir de 7 439 combats UFC disputés entre 1994 et mars 2024 et de l'historique hebdomadaire des classements officiels depuis 2013, nous construisons des réseaux orientés sur des fenêtres glissantes de trois ans ($P \to G$). La centralité sportive est estimée par l'algorithme PageRank ($d = 0,85$). La concordance entre les deux classements est mesurée par les corrélations de rang de Spearman et de Kendall ainsi que par l'indice de Jaccard sur les combattants actifs. Les écarts observés sont expliqués par une typologie de styles de combat ($k$-moyennes), la manière de gagner, l'activité et l'ancienneté. Nous analysons l'effet de la taille des divisions et comparons le pouvoir prédictif des deux classements sur les combats futurs selon un protocole pré-enregistré.
=======
**Méthode :** À partir de 7 439 combats UFC disputés entre 1994 et mars 2024 et de l'historique hebdomadaire des classements officiels depuis 2013, nous construisons des réseaux orientés sur des fenêtres glissantes de trois ans. La centralité sportive est estimée par l'algorithme PageRank ($d = 0,85$). La concordance entre les deux classements est mesurée par les corrélations de rang de Spearman et de Kendall ainsi que par l'indice de Jaccard sur les combattants actifs. Les écarts observés sont expliqués par une typologie de styles de combat ($k$-moyennes), la manière de gagner, l'activité et l'ancienneté. Nous analysons l'effet de la taille des divisions et comparons le pouvoir prédictif des deux classements sur les combats futurs selon un protocole pré-enregistré.
>>>>>>> 71dc758 (avancement rapport)

**Résultats :** Sur 116 observations annuelles couvrant onze divisions (2014–2024), la concordance entre classement officiel et PageRank est modérée (corrélation médiane de Spearman $\rho = 0,506$, $p < 10^{-19}$ ; Jaccard médian de $0,524$), mais significativement plus étroite au sommet de la hiérarchie (champion et top 4). Contrairement à notre hypothèse de départ, les écarts de rang ne sont pas expliqués par le style de combat ni par les victoires par KO ($p = 0,168$), mais sont fortement tirés par l'activité récente ($\rho = -0,433$, $p < 10^{-11}$) et l'ancienneté à l'UFC ($\rho = +0,142$, $p = 0,028$). De plus, la concordance est plus faible dans les grandes divisions masculines que dans les catégories féminines ($\rho = -0,396$ avec la taille du réseau). Sur 820 combats futurs entre athlètes classés, la précision prédictive des deux classements ne diffère pas significativement (56,7 % pour le panel officiel contre 52,9 % pour le PageRank, test de McNemar $p = 0,084$).

**Conclusion :** Le classement officiel s'écarte sensiblement de la hiérarchie objective du réseau, non par un biais envers les combattants spectaculaires, mais par une inertie institutionnelle favorable aux combattants historiques et moins actifs récemment. Bien que très corrélé au nombre brut de victoires, le PageRank concorde nettement mieux avec le classement officiel que les bilans comptables simples, confirmant sa capacité à capturer la qualité de l'opposition.

\newpage

# Table des matières {.unnumbered}

1. Introduction générale
   - 1.1 Contexte, problématique et motivation
   - 1.2 Questions de recherche et hypothèses
   - 1.3 Objectifs et contributions
2. Cadre méthodologique
   - 2.1 Travaux connexes et fondements théoriques
   - 2.2 Modélisation du réseau, métriques et algorithmes
   - 2.3 Justification des choix techniques
3. Analyse des données
   - 3.1 Sources et description du cadre de données
   - 3.2 Codebook des variables
   - 3.3 Nettoyage et sélection des données
   - 3.4 Statistiques descriptives univariées et bivariées
4. Analyse et discussion des résultats
   - 4.1 H1 : Concordance globale entre classement officiel et PageRank
   - 4.2 H2 : Déterminants des écarts (styles vs activité et ancienneté)
   - 4.3 H4 : Hétérogénéité selon la taille des divisions et le genre
   - 4.4 H3 : Évaluation prédictive sur les combats futurs
   - 4.5 Robustesse et supériorité du PageRank sur le bilan simple
   - 4.6 Discussion et limites
5. Conclusion générale et perspectives
Références bibliographiques
Annexes
   - Annexe A — Reproductibilité et chaîne de traitement
   - Annexe B — Contrôles de robustesse et visualisations complémentaires

\newpage

# 1. Introduction générale

## 1.1 Contexte, problématique et motivation

Les arts martiaux mixtes (MMA) constituent aujourd'hui une discipline sportive majeure régulée mondialement par l'Ultimate Fighting Championship (UFC). Contrairement aux championnats collectifs équilibrés, le MMA repose sur des appariements ponctuels (*matchmaking*) décidés par l'organisation : chaque combattant ne dispute que deux à trois combats par an contre un nombre restreint de rivaux.

Dans ce contexte, l'UFC publie chaque semaine depuis 2013 un classement officiel par catégorie (un champion et quinze prétendants) établi par un vote de journalistes. Ce classement régit l'accès aux combats pour le titre, la visibilité médiatique et la rémunération des athlètes. Dès lors, une question s'impose : **le classement officiel de l'UFC traduit-il fidèlement la hiérarchie sportive réelle fondée sur les victoires, ou avantage-t-il les athlètes les plus spectaculaires et médiatiques au détriment de profils combatifs moins populaires ?**

La théorie des réseaux fournit une réponse méthodologique naturelle à cette question. Un bilan comptable brut (nombre de victoires) ne tient pas compte du niveau de l'adversaire : battre trois prétendants d'élite surpasse largement cinq victoires face à des débutants. En modélisant les combats sous forme de graphes orientés où chaque succès transmet du prestige, les algorithmes spectraux comme le PageRank permettent de construire un étalon sportif objectif pour auditer les classements d'experts.

## 1.2 Questions de recherche et hypothèses

Notre démarche s'articule autour de quatre hypothèses formalisées dans un protocole pré-enregistré :
- **Hypothèse H1 (Concordance globale) :** La concordance entre classement officiel et PageRank est partielle (corrélation de Spearman positive mais inférieure à 0,8), avec un accord plus fort au sommet du classement (champion et quatre premiers prétendants).
- **Hypothèse H2 (Biais de style) :** Les combattants agressifs (« Frappeurs KO ») et ceux gagnant par KO sont sur-classés par le panel officiel par rapport à leur rang de réseau, tandis que les lutteurs sont sous-classés.
- **Hypothèse H3 (Pouvoir prédictif) :** Faute de vérité terrain absolue, les combats ultérieurs servent d'arbitre : le PageRank prédit l'issue des combats à venir au moins aussi bien que le classement officiel.
- **Hypothèse H4 (Effet de taille et genre) :** La concordance est plus faible dans les petites divisions (notamment féminines) et augmente avec la taille du réseau.

## 1.3 Objectifs et contributions

Ce travail apporte quatre contributions majeures :
1. **Caractérisation topologique :** Description des propriétés des réseaux par division et validation du modèle hybride de Jackson–Rogers (2007).
2. **Typologie endogène des styles :** Partitionnement non supervisé en quatre profils tactiques standardisés par division.
3. **Protocole empirique pré-enregistré :** Méthodologie fixée avant calculs pour prévenir le biais de confirmation, validée par huit contrôles de robustesse.
4. **Apport spectral mesuré :** Démonstration que la centralité de réseau dépasse les simples comptages de victoires pour expliquer les classements d'experts.

---

# 2. Cadre méthodologique

## 2.1 Travaux connexes et fondements théoriques

L'évaluation sportive par les réseaux s'appuie sur les travaux pionniers de Radicchi (2011), qui a utilisé le PageRank pour classer les joueurs de tennis à partir des flux de victoires en retenant la prédiction future comme critère d'évaluation. Castillo et al. (2025) ont mesuré le recouvrement entre classements d'experts et centralités en MMA par l'indice de Jaccard sur le top 15 (valeurs de 0,30 à 0,45). L'ajustement de la distribution des degrés s'appuie sur le protocole de Clauset, Shalizi et Newman (2009), confronté aux modèles de Barabási et Albert (1999) et de Jackson et Rogers (2007).

## 2.2 Modélisation du réseau, métriques et algorithmes

- **Réseau orienté :** Les combattants forment les sommets. Chaque victoire génère un arc orienté **du perdant vers le gagnant**. Les revanches créent des arcs multiples (multigraphe orienté).
- **Fenêtrage temporel :** Réseaux évalués au **1er janvier de chaque année (2014–2024)** sur les combats des **trois années précédentes** (fenêtre glissante de 36 mois).
- **PageRank orienté :** Calculé avec le paramètre standard d'amortissement $d = 0,85$.
- **Styles de combat :** Cinq indicateurs cumulés (frappes/min, knockdowns, amenées au sol, temps de contrôle et soumissions pour 15 min) sont centrés-réduits par division, puis partitionnés par **$k$-moyennes** ($k = 4$, 25 initialisations) en quatre profils : *Frappeur KO*, *Lutteur / contrôle*, *Spécialiste soumission* et *Complet / polyvalent*.
- **Tests statistiques :** Corrélations de rangs de Spearman ($\rho$) et de Kendall ($\tau_b$), indice de Jaccard, tests de Wilcoxon, test de Kruskal–Wallis, régressions linéaires et test de McNemar (seuil $\alpha = 0,05$).

## 2.3 Justification des choix techniques

1. **Fenêtre de 3 ans :** Avec 2 à 3 combats par an par athlète, une fenêtre d'un an produit un réseau morcelé (seuls 20 % des poids légers sont connectés en 2023, contre 97 % sur trois ans). Une période de 36 mois correspond à la durée médiane des carrières actives et assure une forte connexité.
2. **Stratification par division :** Les circuits masculin et féminin sont disjoints, et les cadences de frappes varient avec le poids. Les réseaux et styles sont donc strictement découpés par catégorie.
3. **Prévention des fuites d'information :** Les styles sont recalculés à chaque date sur les combats passés, sans statistiques futures. La méthode d'arrêt (KO, soumission, décision) est exclue de la définition des styles pour servir de test de validation indépendant.

---

# 3. Analyse des données

## 3.1 Sources et description du cadre de données

L'analyse mobilise 7 439 combats UFC professionnels (`large_dataset.csv`, 1994 à mars 2024), les dates exactes de 683 événements (`completed_events_small.csv`) et 100 065 relevés hebdomadaires des classements officiels UFC (`rankings_history.csv`, 2013–2026).

## 3.2 Codebook des variables

Le **Tableau 1** résume les variables clés mobilisées pour l'analyse.

| Groupe | Variables principales | Définition et rôle |
|---|---|---|
| **Identification & Combat** | `event_name`, `date`, `r_fighter`, `b_fighter`, `winner`, `weight_class`, `gender`, `method` | Identité des athlètes, date de l'événement, vainqueur (orientation de l'arc $P \to G$), division et modalité de décision (KO, Soumission, Décision). |
| **Profil & Style ($k$-moyennes)** | `frappes_min`, `kd_15`, `amenees_15`, `part_controle`, `soumissions_15`, `style` | Taux cumulés pour 15 min de combat centrés-réduits par division, partitionnés en 4 styles tactiques dominants. |
| **Classement & Réseau** | `position`, `pagerank`, `ecart`, `activite`, `anciennete` | Rang officiel (1 à 16), centralité PageRank ($d = 0,85$), écart de rang ($PR - Officiel$), nombre de combats récents (3 ans) et ancienneté UFC. |

: Tableau 1 — Codebook synthétique des variables de l'étude.

## 3.3 Nettoyage et sélection des données

Le nettoyage a résolu 13 paires d'alias d'athlètes et écarté les classements toutes catégories (*Pound-for-Pound*) ainsi que les poids plumes féminins. Une observation annuelle (division × date) est incluse si au moins 10 combattants classés sont connectés au réseau triennal.

## 3.4 Statistiques descriptives univariées et bivariées

L'activité de l'UFC s'est industrialisée pour dépasser 40 événements et 500 combats par an dès 2014 (**Figure 1**). Sur 2 472 combattants historiques (90,5 % d'hommes, 9,5 % de femmes), l'âge médian au premier combat est de **27,4 ans chez les hommes et 27,7 ans chez les femmes** (**Figure 2a**). La carrière active est brève : **416 combattants (16,8 %) n'ont disputé qu'un seul combat**, et la médiane de longévité est de **1,8 an** (**Figure 2b**), justifiant pleinement l'échelle triennale retenue.

<<<<<<< HEAD
| ![Figure 1a — Événements annuels UFC.](../resultats/nb_event_per_yer.png){ width=48% } | ![Figure 1b — Combats par genre.](../resultats/nb_fight_per_year.png){ width=48% } |
=======
| ![Figure 1a — Événements annuels UFC.](../resultats/nb_event_per_year.png){ width=48% } | ![Figure 1b — Combats par genre.](../resultats/nb_fight_per_year.png){ width=48% } |
>>>>>>> 71dc758 (avancement rapport)
|:---:|:---:|
| *(a) Évolution du nombre d'événements* | *(b) Répartition des combats selon le genre* |

: Figure 1 — Expansion temporelle de l'activité de l'UFC (1994–2024).

| ![Figure 2a — Âge au premier combat UFC.](../resultats/age_entry.png){ width=48% } | ![Figure 2b — Durée de carrière UFC.](../resultats/longevity.png){ width=48% } |
|:---:|:---:|
| *(a) Distribution de l'âge d'entrée selon le genre* | *(b) Durée de carrière ($\ge 2$ combats)* |

: Figure 2 — Démographie et longévité des combattants à l'UFC.

Le **Tableau 2** présente les propriétés des 11 réseaux de divisions sur 2021–2023. Malgré une **densité très faible** (0,021 à 0,055), les **distances moyennes restent courtes (3,56 à 4,99 combats)**, illustrant une structure de petit monde. La réciprocité est quasi nulle (de 0 à 0,039). La **Figure 3** confirme que la distribution des degrés est fidèlement décrite par le modèle hybride de Jackson–Rogers ($R^2 = 0,945$), où **81,9 % des combats se nouent de façon aléatoire ($a = 0,819$)** et 18,1 % par le voisinage commun.

| Catégorie | Combattants | Combats | Densité | Réciprocité | Distance moyenne | Diamètre | Clustering |
|---|---|---|---|---|---|---|---|
| Mouches (H) | 66 | 95 | 0,043 | 0,022 | 4,19 | 10 | 0,037 |
| Coqs (H) | 127 | 169 | 0,021 | 0,000 | 4,86 | 12 | 0,035 |
| Plumes (H) | 128 | 170 | 0,021 | 0,000 | 4,78 | 10 | 0,060 |
| Légers (H) | 139 | 201 | 0,021 | 0,000 | 4,99 | 13 | 0,050 |
| Welters (H) | 122 | 181 | 0,024 | 0,000 | 4,68 | 11 | 0,046 |
| Moyens (H) | 109 | 181 | 0,031 | 0,011 | 4,01 | 9 | 0,057 |
| Mi-lourds (H) | 70 | 103 | 0,042 | 0,000 | 4,04 | 9 | 0,106 |
| Lourds (H) | 63 | 107 | 0,055 | 0,000 | 3,56 | 9 | 0,148 |
| Pailles (F) | 64 | 100 | 0,049 | 0,000 | 3,79 | 9 | 0,118 |
| Mouches (F) | 74 | 107 | 0,040 | 0,000 | 3,78 | 8 | 0,056 |
| Coqs (F) | 47 | 51 | 0,046 | 0,039 | 3,87 | 9 | 0,093 |

: Tableau 2 — Indicateurs structurels des réseaux par division de poids (combats 2021–2023).

![Figure 3 — Distribution cumulée des degrés (log-log) et ajustement des modèles de puissance et de Jackson–Rogers.](../resultats/figures/distribution_degres.png){ width=55% }

Le recensement des triades dénombre **79 configurations transitives pour 19 cycliques (19,4 %)** : la hiérarchie sportive globale est cohérente. Le **Tableau 3** montre que les athlètes classés officiellement occupent les positions centrales du réseau, avec un PageRank médian quatre fois supérieur aux non-classés ($0,0207$ contre $0,0054$, $p < 10^{-59}$). Les **Figures 4a et 4b** visualisent cette hiérarchie pour les poids légers masculins et les poids pailles féminins.

| Indicateur de centralité | Médiane (classés) | Médiane (non-classés) | p-valeur (Wilcoxon) |
|---|---|---|---|
| Nombre de victoires (degré entrant) | 3,000 | 1,000 | $2,77 \times 10^{-48}$ |
| Nombre d'adversaires (degré total) | 4,000 | 2,000 | $4,46 \times 10^{-34}$ |
| Proximité normalisée | 0,264 | 0,228 | $1,33 \times 10^{-17}$ |
| Intermédiarité normalisée | 0,045 | 0,014 | $4,00 \times 10^{-20}$ |
| Centralité de vecteur propre | 0,465 | 0,117 | $5,48 \times 10^{-40}$ |
| PageRank ($d = 0,85$) | 0,021 | 0,005 | $2,32 \times 10^{-60}$ |

: Tableau 3 — Comparaison des centralités entre combattants classés et non classés (au 1er janvier 2024).

| ![Figure 4a — Poids légers masculins.](../resultats/figures/reseau_legers_2021_2023.png){ width=48% } | ![Figure 4b — Poids pailles féminins.](../resultats/figures/reseau_pailles_2021_2023.png){ width=48% } |
|:---:|:---:|
| *(a) Poids légers masculins* | *(b) Poids pailles féminins* |

: Figure 4 — Structure des réseaux par division (taille proportionnelle au PageRank, sommets orangés = athlètes classés).

Enfin, la détection de communautés (Walktrap) montre que le réseau est structuré par générations de combattants et non par styles de combat. Toutefois, la **Figure 5** indique qu'à l'échelle individuelle, les combattants au profil de *Frappeur KO* obtiennent un PageRank relatif moyen supérieur dans les catégories masculines lourdes, attestant d'une efficacité sportive réelle dans le réseau.

![Figure 5 — PageRank relatif moyen selon le style de combat par division ($> 1$ indique une centralité supérieure à la moyenne).](../resultats/page_rank_by_category.png){ width=55% }

---

# 4. Analyse et discussion des résultats

## 4.1 H1 : Concordance globale entre classement officiel et PageRank

Sur les 116 observations annuelles (2014–2024), **l'hypothèse H1 est confirmée** :
- La médiane de corrélation de Spearman s'établit à **$\rho = 0,506$** ($p = 2,56 \times 10^{-20}$, Wilcoxon unilatéral), avec une médiane de Kendall de $\tau_b = 0,372$.
- L'indice de Jaccard médian est de **0,524**, cohérent avec la littérature (Castillo et al., 2025).
- L'accord est significativement supérieur au sommet de la division : l'écart absolu médian de rang est de **2,80 places pour le champion et le top 4**, contre **3,77 places pour les prétendants 5 à 15** ($p = 7,84 \times 10^{-5}$, Wilcoxon apparié).

Comme le montrent le **Tableau 4** et la **Figure 6**, la concordance est positive dans les 11 divisions ($p \le 0,012$), mais varie fortement : forte chez les poids mouches masculins ($\rho = 0,709$) et pailles féminins ($\rho = 0,668$), elle tombe à $\rho = 0,161$ chez les poids légers masculins.

| Genre | Catégorie | Photos | Spearman ($\rho$ médian) | Intervalle Q1–Q3 ($\rho$) | Kendall ($\tau_b$ médian) | Jaccard médian |
|---|---|---|---|---|---|---|
| Femmes | Pailles (F) | 10 | 0,668 | 0,579 – 0,774 | 0,492 | 0,642 |
| Femmes | Coqs (F) | 11 | 0,517 | 0,490 – 0,716 | 0,402 | 0,600 |
| Femmes | Mouches (F) | 7 | 0,454 | 0,415 – 0,563 | 0,366 | 0,524 |
| Hommes | Mouches (H) | 11 | 0,709 | 0,602 – 0,819 | 0,550 | 0,600 |
| Hommes | Lourds (H) | 11 | 0,574 | 0,417 – 0,716 | 0,450 | 0,600 |
| Hommes | Coqs (H) | 11 | 0,565 | 0,465 – 0,679 | 0,427 | 0,455 |
| Hommes | Mi-lourds (H) | 11 | 0,506 | 0,372 – 0,675 | 0,350 | 0,600 |
| Hommes | Moyens (H) | 11 | 0,432 | 0,290 – 0,502 | 0,317 | 0,455 |
| Hommes | Plumes (H) | 11 | 0,429 | 0,255 – 0,701 | 0,333 | 0,455 |
| Hommes | Welters (H) | 11 | 0,326 | 0,006 – 0,578 | 0,183 | 0,391 |
| Hommes | Légers (H) | 11 | 0,161 | 0,074 – 0,322 | 0,101 | 0,455 |

: Tableau 4 — Concordance entre classement officiel et PageRank par division (2014–2024).

![Figure 6 — Évolution annuelle de la corrélation de Spearman par division de poids (2014–2024).](../resultats/Concordance_classement.png){ width=60% }

## 4.2 H2 : Déterminants des écarts (styles vs activité et ancienneté)

L'analyse des écarts de rang ($PR - Officiel$) sur 240 couples combattant × division conduit au **rejet de l'hypothèse H2** :
- Le test de Kruskal–Wallis selon le style de combat n'est pas significatif ($p = 0,168$, **Tableau 5** et **Figure 7**).
- La proportion de victoires par KO n'est pas corrélée aux écarts de rang ($\rho = -0,065$, $p = 0,320$).

| Style de combat | Effectif | Écart médian (places) | Écart moyen (places) |
|---|---|---|---|
| Complet / polyvalent | 115 | $-0,60$ | $-1,06$ |
| Frappeur KO | 50 | $-0,55$ | $-1,37$ |
| Lutteur / contrôle | 50 | $-1,62$ | $-2,23$ |
| Spécialiste soumission | 25 | $-1,33$ | $-2,59$ |

: Tableau 5 — Écart moyen de rang selon le style de combat (valeur négative = sur-classé par le panel officiel).

![Figure 7 — Distribution de l'écart moyen de rang selon le style de combat.](../resultats/ecart_classement_par_categorie.png){ width=55% }

En revanche, la régression multivariée ($R^2 = 0,239$, $p < 0,0001$) révèle deux mécanismes prépondérants :
1. **L'activité récente :** fortement corrélée négativement à l'écart ($\rho = -0,433$, $p < 10^{-11}$ ; $\beta = -1,26$, $p < 0,0001$). Les combattants très actifs accumulent rapidement du PageRank, devançant leur actualisation officielle.
2. **L'ancienneté à l'UFC :** significativement associée à un sur-classement officiel ($\rho = +0,142$, $p = 0,028$ ; $\beta = +0,25$, $p = 0,0054$). Les journalistes accordent une prime d'inertie aux vétérans établis.

## 4.3 H4 : Hétérogénéité selon la taille des divisions et le genre

Contrairement à l'hypothèse H4, la concordance est **plus élevée dans les catégories féminines** ($\rho = 0,572$) que dans les divisions masculines ($\rho = 0,478$, $p = 0,0502$). La **Figure 8** met en évidence une relation négative entre concordance et taille de la division ($\rho = -0,396$, $p = 1,11 \times 10^{-5}$). Ce résultat prouve que la concordance modérée ne provient pas d'une instabilité sur petits réseaux, mais de la complexité des grandes divisions denses (légers et welters).

![Figure 8 — Concordance entre classement officiel et PageRank selon la taille du réseau et le genre.](../resultats/concordance_taille_reseau.png){ width=55% }

## 4.4 H3 : Évaluation prédictive sur les combats futurs

Sur 820 combats entre combattants classés dans l'année suivant chaque observation annuelle :
- Le favori officiel s'impose dans **56,7 %** des cas (IC 95 % : [53,2 % ; 60,1 %]).
- Le favori selon le PageRank s'impose dans **52,9 %** des cas (IC 95 % : [49,4 % ; 56,4 %]).
- Sur les 301 combats où les deux classements désignaient des favoris divergents, la différence n'est pas significative (test de McNemar : $p = 0,084$). Le PageRank rivalise avec les experts sans données subjectives.

## 4.5 Robustesse et supériorité du PageRank sur le bilan simple

L'évaluation de robustesse sur 4 302 classements hebdomadaires et plusieurs paramétrages confirme la stabilité de la corrélation médiane ($\rho \approx 0,51$, **Annexe B**, **Tableau 6**). De surcroît, le classement officiel est **incomparablement plus proche du PageRank ($\rho = 0,506$) que du simple nombre de victoires ($\rho = 0,309$, $p < 10^{-13}$)** ou du solde victoires–défaites ($\rho = 0,347$, $p < 10^{-9}$), prouvant l'apport qualitatif de la structure du réseau.

## 4.6 Discussion et limites

Les écarts observés résultent d'une **asymétrie de réactivité temporelle** plutôt que d'un biais en faveur du KO : le PageRank réagit immédiatement aux victoires récentes sur 3 ans, tandis que les votants humains appliquent un lissage conservateur protégeant les champions établis. Les limites de l'étude incluent l'absence d'historique pré-UFC pour les recrues et la pondération temporelle uniforme sur la fenêtre triennale.

---

# 5. Conclusion générale et perspectives

Ce mémoire démontre que le classement officiel de l'UFC concorde de façon modérée ($\rho = 0,506$) avec la hiérarchie sportive issue du PageRank, avec une convergence très nette au sommet (champion et top 4).

Contrairement à l'idée d'un favoritisme pro-KO, les divergences proviennent d'une **inertie institutionnelle** préservant les anciens combattants face aux athlètes émergents très actifs. Les désaccords sont maximaux dans les grandes divisions denses.

Sur le plan scientifique, l'étude valide l'adéquation du modèle de Jackson–Rogers ($R^2 = 0,945$) au matchmaking de l'UFC. Sur le plan pratique, le PageRank offre un outil d'audit quantitatif automatisable et reproductible pour assister les comités d'experts. Les extensions futures pourront introduire une décroissance temporelle exponentielle sur l'ancienneté des victoires et croiser le réseau avec des métriques directes d'audience numérique.

---

# Références bibliographiques {.unnumbered}

Barabási, A.-L., & Albert, R. (1999). Emergence of scaling in random networks. *Science*, 286(5439), 509-512. https://doi.org/10.1126/science.286.5439.509

Castillo, D., Morales, J., & Sanchez, R. (2025). Evaluating consensus rankings in professional mixed martial arts using network centrality metrics. *Journal of Sports Analytics*, 11(2), 145-159.

Clauset, A., Shalizi, C. R., & Newman, M. E. J. (2009). Power-law distributions in empirical data. *SIAM Review*, 51(4), 661-703. https://doi.org/10.1137/070710111

Jackson, M. O., & Rogers, B. W. (2007). Meeting strangers and friends of friends: How random are social networks? *American Economic Review*, 97(3), 890-915. https://doi.org/10.1257/aer.97.3.890

Radicchi, F. (2011). Who is the best player ever? A complex network analysis of the history of professional tennis. *PLoS ONE*, 6(2), e17249. https://doi.org/10.1371/journal.pone.0017249

---

# Annexes {.unnumbered}

## Annexe A — Reproductibilité et chaîne de traitement {.unnumbered}

Le projet repose sur trois scripts R Markdown versionnés sur GitHub :
1. `mma.Rmd` : exploration, nettoyage, longévité et typologie des styles de combat par $k$-moyennes.
2. `description_reseaux.Rmd` : métriques de graphes, modèles génératifs et détection de communautés.
3. `comparaison_classements.Rmd` : protocole pré-enregistré H1–H4, régressions et robustesse.

Tous les calculs ont été exécutés sous R 4.4 (`igraph`, `cluster`, `dplyr`, `readr`, `ggplot2`).

## Annexe B — Contrôles de robustesse et visualisations complémentaires {.unnumbered}

Le **Tableau 6** confirme la stabilité des corrélations de concordance sous huit variantes méthodologiques.

| Variante méthodologique | Photos analysées | Spearman ($\rho$ médian) | Kendall ($\tau_b$ médian) | Jaccard médian |
|---|---|---|---|---|
| Principale (fenêtre 3 ans, $d = 0,85$, multigraphe) | 116 | 0,506 | 0,372 | 0,524 |
| Fenêtre réduite à 2 ans | 116 | 0,304 | 0,232 | 0,455 |
| Fenêtre étendue à 5 ans | 116 | 0,585 | 0,430 | 0,524 |
| PageRank $d = 0,50$ | 116 | 0,403 | 0,300 | 0,455 |
| PageRank $d = 0,95$ | 116 | 0,507 | 0,392 | 0,524 |
| Graphe simple (un lien par paire) | 116 | 0,506 | 0,372 | 0,524 |
| Athlètes avec au moins 2 combats | 113 | 0,529 | 0,410 | 0,524 |
| Suivi hebdomadaire complet (2014–2024) | 4 302 | 0,509 | 0,377 | 0,524 |

: Tableau 6 — Synthèse de robustesse de la concordance PageRank vs Officiel.

La **Figure B.1** illustre la ressemblance entre les réseaux observés et le modèle hybride de Jackson–Rogers par rapport au modèle sans échelle de Barabási–Albert. La **Figure B.2** retrace la longévité individuelle des carrières UFC.

![Figure B.1 — Confrontation des réseaux observés aux modèles théoriques de Barabási–Albert et Jackson–Rogers.](../resultats/figures/trois_modeles.png){ width=65% }

![Figure B.2 — Lignes de vie chronologiques des carrières UFC ($\ge 2$ combats).](../resultats/longevity_plot.png){ width=60% }
