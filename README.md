# Le SOTA d'un benchmark généralise-t-il hors de son cadre ?

> On reproduit le benchmark de référence le plus récent du domaine, on y confirme deux modèles
> publiés au sommet du classement, puis on teste s'ils **tiennent leur rang** sur un corpus étendu
> — curé par **mécanisme d'anomalie** plutôt que par simple étiquette.

| | | |
|---|---|---|
| **1 088** séries admises | **455** scorées sur les 3 systèmes | **VUS-PR** — métrique du benchmark de référence |
| 50 sources · 18 catégories | comparaison à protocole identique | *point-adjust banni* |

### ▶ [Ouvrir la présentation interactive](https://cyril-bgs-dev-tech.github.io/anomaly_tsad/)

[![Présentation interactive, accueil : la question de la généralisation hors du benchmark](assets/apercu-accueil.png)](https://cyril-bgs-dev-tech.github.io/anomaly_tsad/)

| [Notre extension : 18 catégories, AxonAD, PaAno et rail spectral](https://cyril-bgs-dev-tech.github.io/anomaly_tsad/#ext) | [Tous les constats, négatifs compris](https://cyril-bgs-dev-tech.github.io/anomaly_tsad/#tests) |
|---|---|
| [![Notre extension : 18 catégories, AxonAD, PaAno et rail spectral](assets/apercu-extension.png)](https://cyril-bgs-dev-tech.github.io/anomaly_tsad/#ext) | [![Tous les constats](assets/apercu-constats.png)](https://cyril-bgs-dev-tech.github.io/anomaly_tsad/#tests) |

Chaque vue s'ouvre directement : [benchmark de référence](https://cyril-bgs-dev-tech.github.io/anomaly_tsad/#bench) · [extension](https://cyril-bgs-dev-tech.github.io/anomaly_tsad/#ext) · [constats](https://cyril-bgs-dev-tech.github.io/anomaly_tsad/#tests) · [enseignements](https://cyril-bgs-dev-tech.github.io/anomaly_tsad/#lessons).

🔗 Projet frère, volet tabulaire : [anomaly_tabular](https://github.com/cyril-bgs-dev-tech/anomaly_tabular)

---

## ① Le benchmark de référence — identifié, puis reproduit à l'exact

**TSB-UAD** (Paparrizos et al., VLDB 2022) a été remplacé par **TSB-AD** (Liu & Paparrizos, NeurIPS 2024) : curé, univarié **et** multivarié, et c'est lui qui établit **VUS-PR** comme métrique de référence.

**Avant toute prétention, le harnais est validé** — on reproduit les détecteurs publiés, au chiffre près :

| détecteur | publié | reproduit | statut |
|---|---|---|---|
| Sub-PCA (U) | 0.4234 | 0.4234 | ✅ **exact** |
| Sub-KNN (U) | 0.3501 | 0.3501 | ✅ **exact** |

**Rigueur assumée** : VUS-PR primaire · **point-adjust banni** (biais documenté) · endpoint natif du benchmark · validation LODO **par source**, jamais par série.

## ② Les champions — deux modèles récents montés sur le protocole officiel

**PaAno** (ICLR 2026) n'était pas classé sur TSB-AD. Intégré au protocole officiel puis certifié en pleine résolution :

| volet | PaAno | leader publié précédent | rang |
|---|---|---|---|
| Univarié — 350 séries, 33 méthodes | **0.58** | Sub-PCA 0.42 | 🥇 **#1** — rang moyen 7.8, suivant à 12.6 |
| Multivarié — 180 séries, 24 méthodes | **0.46** | CNN 0.31 | 🥇 **#1** — rang moyen 7.3 |

**AxonAD** est monté de la même façon, papier et code officiels vérifiés — et il dépasse lui aussi les meilleurs modèles publiés de TSB-AD.

Classements complets : [`results/paano_ranks_U.csv`](results/paano_ranks_U.csv) · [`results/paano_ranks_M.csv`](results/paano_ranks_M.csv).

## ③ Le corpus étendu — et le filtre qui décide de ce qu'on y admet

C'est l'étape qui rend la question testable, et c'est elle qui coûte le plus de travail.

**Le critère d'admission n'est pas l'étiquette, c'est la provenance de l'anomalie** :

| régime | volume | ce que c'est |
|---|---|---|
| **Natif** | **262 séries · 25 sources** | anomalie **réellement survenue**, annotée comme telle |
| **Construit / simulé** | **54 séries · 4 sources** | anomalie **injectée** ou issue d'un simulateur |

Seul le sous-corpus **natif** porte la revendication de généralisation. Mêmes modèles, mêmes routages — seul le sous-ensemble de séries lu change.

**Et la distinction n'est pas cosmétique** : sur le régime construit, **PaAno s'effondre à 0.138**, alors qu'il domine le natif. Un corpus qui mélange les deux produit une moyenne qui ne décrit aucun des deux.

Une **charte** exige au moins 3 sources indépendantes par catégorie. Plusieurs catégories métier ne la satisfont pas encore, et c'est dit page par page.

## ④ Ce qui change quand on sort du cadre du papier

**Le classement ne tient pas.** Sur les catégories natives ajoutées, le champion du benchmark perd la main — l'écart de généralisation est mesuré, pas supposé. Le tableau par catégorie compare AxonAD, PaAno, un rail spectral et notre système, avec l'oracle en plafond.

🔴 **Le résultat négatif, et il est central** :

> **À froid, le routage a priori par catégorie ne bat pas de façon fiable le défaut PaAno.** Le membre optimal est spécifique à la **série**, pas prévisible depuis la seule catégorie.

🔴 **Et le gain n'existe pas partout — il dépend de la dimension** :

| strate | gain du routage | plafond oracle |
|---|---:|---:|
| tout le multivarié (d ≥ 2) | **−0,01** | +0,16 |
| multivarié réel (d ≥ 8) | **+0,03** | +0,18 |
| haute dimension (d ≥ 20) | **+0,07** | +0,24 |

Sur **l'ensemble** du multivarié, le routage **ne bat pas** le meilleur modèle seul. Les séries quasi-univariées diluent : le routage compositionnel est une stratégie **du multivarié réel**, et l'écrire autrement serait effacer la strate négative.

✅ **Ce qui marche, en revanche** : dès que quelques séries de la source cible sont étiquetées — le scénario réel d'une flotte instrumentée — le **warm-start** devient le levier déployable.

## ⑤ Ce que ces études nous apprennent

- **Le SOTA d'un benchmark n'est pas le SOTA du monde réel.** L'écart observé sur les catégories natives ajoutées est concret.
- **La complémentarité entre systèmes est réelle et mesurée** : chacun domine des catégories différentes, pas juste en théorie.
- **Le conditionnement par domaine est le levier qui marche** — pas une architecture plus grosse, ni une fusion moyenne.
- **La rigueur du protocole change les conclusions** : deux biais silencieux — fuite de découpage temporel, normalisation transductive — ont chacun déplacé des résultats déjà tenus pour acquis.
- **La donnée native, diverse par mécanisme, reste le vrai goulot** — plus que le modèle.

## Reproduire

| fichier | ce qu'il porte |
|---|---|
| [`paano_ranks_U.csv`](results/paano_ranks_U.csv) · [`_M.csv`](results/paano_ranks_M.csv) | les classements qui établissent le #1 sur TSB-AD |
| [`router_scorecard_fullres.csv`](results/router_scorecard_fullres.csv) | **le gain par catégorie**, refait en pleine résolution |
| [`axonad_vs_paano_fullres_certified.csv`](results/axonad_vs_paano_fullres_certified.csv) | AxonAD contre PaAno, 200 séries certifiées |
| [`tuned_categorie_v1.csv`](results/tuned_categorie_v1.csv) | la table par catégorie, 401 séries |

⚠️ **Le scorecard a été refait.** Une première version reposait sur un PaAno décimé par un
plafonnement à 20 000 points ; les classements absolus qui en sortaient étaient des artefacts.
La version publiée ici est celle en pleine résolution. Les conclusions **relatives** — quel
membre gagne sur quelle catégorie — ont survécu à la correction ; les chiffres absolus ont
bougé.

## Prochaines actions

1. Benchmark et routeur **« multivarié pur »** (d ≥ 8), là où le signal est démontré
2. Proxy **label-free** de difficulté par série
3. **Warm-start par source**, le levier identifié ci-dessus
4. Corpus qualité : ≥ 800 séries, ≥ 12 catégories sous charte
5. Préenregistrement et réplication séquestrée des revendications de routage
