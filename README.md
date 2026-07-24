# 🔬 anomaly_tsad — Recherche compositionnelle en détection d'anomalies sur séries temporelles

> **Thèse** : même le meilleur SOTA ne domine pas partout. On reproduit le benchmark de référence, on y monte les SOTA les plus récents, on **caractérise les domaines** pour router le bon détecteur vers la bonne série — et on mesure ce que la composition rapporte **au-dessus** du SOTA.

Ce dépôt présente la méthodologie et les résultats consolidés du volet **séries temporelles**. Projet frère : [anomaly_tabular](https://github.com/cyril-bgs-dev-tech/anomaly_tabular). Vue d'ensemble : [portfolio](https://cyril-bgs-dev-tech.github.io/Portfolio/anomaly_tsad/).

**📊 Présentation interactive** : [cyril-bgs-dev-tech.github.io/anomaly_tsad](https://cyril-bgs-dev-tech.github.io/anomaly_tsad/) — classements complets, tous les constats, enseignements.

---

## 1. L'ancre : TSB-AD, reproduit à l'exact

**TSB-AD** : 870 séries univariées + 200 multivariées (aérospatial, SCADA, serveurs IT, médical, éolien…).

**Rigueur assumée** : **VUS-PR** primaire, **point-adjust banni** (biais documenté), endpoint natif du benchmark, validation LODO par **source** (jamais par série — pas de fuite).

| Détecteur | Publié | Reproduit | Statut |
|-----------|--------|-----------|--------|
| Sub-PCA (U) | 0.4234 | 0.4234 | ✅ **exact** |
| Sub-KNN (U) | 0.3501 | 0.3501 | ✅ **exact** |
| POLY (U) | 0.3898 | 0.3899 | ✅ |
| CNN (M) | 0.313 | 0.3171 | ✅ écart diagnostiqué |

SOTA montés et validés sur RTX 5090 : MOMENT (foundation zero-shot), TranAD, AnomalyTransformer, FITS, Donut, OFA. Blocages documentés : Chronos/TimesFM (environnements isolés), TimesNet (kernel CUDA ↔ Blackwell sm_120).

## 2. PaAno (ICLR 2026) monté sur TSB-AD : nouveau #1

[PaAno](https://arxiv.org/pdf/2410.12261) (représentation par patchs) n'était pas classé sur TSB-AD. Intégré au protocole officiel puis **certifié en pleine résolution** (reproduction conforme au papier : 0.412 vs 0.426 publié sur Eva-M ; runs pleine longueur sur les séries > 250k points) :

| Volet | PaAno (VUS-PR moyen) | Leader publié précédent | Rang |
|-------|------|------------------------|------|
| Univarié — 350 séries, 33 méthodes | **0.58** | Sub-PCA 0.42 | 🥇 #1 (rang moyen 7.8, suivant à 12.6) |
| Multivarié — 180 séries, 24 méthodes | **0.46** | CNN 0.31 | 🥇 #1 (rang moyen 7.3) |

Classements complets : [`results/paano_ranks_U.csv`](results/paano_ranks_U.csv) · [`results/paano_ranks_M.csv`](results/paano_ranks_M.csv). Un écart pareil au publié impose la paranoïa méthodologique : mêmes splits Eva, protocole officiel, vérification anti-fuite — certification avant tout claim.

## 3. Caractérisation des domaines

Corpus multivarié caractérisé en **9 domaines applicatifs** + méta-features par série (dimension, périodicité, non-stationnarité, corrélation inter-canaux…).

**Le champion varie par domaine** : PaAno domine robotique/finance/wearables ; la covariance robuste (Mahalanobis) gagne en SCADA ; le spectral en serveurs/ITops et médical neuro ; la dynamique de corrélation en eau/environnement.

## 4. L'extension par domaines — scores

Routage tuned-domaine (LODO), gains au-dessus du meilleur global :

| Domaine | Gain LODO (VUS-PR) | Rail gagnant |
|---------|-------------------:|--------------|
| Serveurs / ITops | **+0.33** | spectral |
| Médical cardiaque | **+0.27** | champion covariance |
| Médical neuro | **+0.11** | Mahalanobis |

Signal structurant — **le gain croît avec la dimensionnalité** :

| Strate | Gain routage | Plafond oracle |
|--------|-------------:|---------------:|
| Tout multivarié (d ≥ 2) | −0.01 | +0.16 |
| Multivarié réel (d ≥ 8) | **+0.03** | +0.18 |
| Haute dimension (d ≥ 20) | **+0.07** | +0.24 |

Les séries quasi-univariées diluent : le routage compositionnel est une stratégie **du multivarié réel**.

## 5. Ce que ça vaut au-dessus d'un système SOTA

Même en déployant PaAno partout (#1 absolu), la spécialisation par domaine ajoute jusqu'à **+0.33 VUS-PR** localement, et l'oracle laisse **+0.16 à +0.24** selon la dimension. Le SOTA global est un excellent défaut — pas une stratégie optimale.

## 6. Prochaines actions

1. Benchmark & routeur **« multivarié pur »** (d ≥ 8) — là où le signal est démontré
2. Proxy **label-free** de difficulté par série
3. **Warm-start par source** (jusqu'à +0.44 observé en médical neuro)
4. Corpus qualité : ≥ 800 séries / ≥ 12 domaines, gates par série
5. Préenregistrement + réplication séquestrée des claims de routage

---

**Statut** : recherche active (2026). Harnais et corpus en cours d'extraction pour publication reproductible. PaAno reste la propriété de ses auteurs ([code officiel](https://arxiv.org/pdf/2410.12261)) — ce projet l'évalue et le compose, il ne le redistribue pas.

📫 cyril.bgs.dev.tech@gmail.com · [Portfolio](https://cyril-bgs-dev-tech.github.io/Portfolio/)
