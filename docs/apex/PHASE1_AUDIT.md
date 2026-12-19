# APEX ORDER FLOW — Phase 1 (audit) et Phase 2 (vérification des API)

**Date : 2026-12-19** · **Statut : aucune ligne de code de production écrite.** Ce document est
le livrable exigé avant tout codage : diagnostic, données réellement accessibles, limites,
architecture proposée, risques de régression, décisions à prendre.

Toutes les mesures ci-dessous ont été **exécutées**, pas supposées. Les sondes (scripts
jetables, lecture seule) ont tourné dans le bac à sable de la session, pas dans le dépôt.

---

## 0. Synthèse

| # | Constat | Conséquence |
|---|---|---|
| 1 | **APEX TERMINAL est introuvable.** Aucune occurrence de « apex » ni du port 8787 dans les 3 dépôts accessibles (`Hypertracker`, `ares-btc-v1`, `desktop-tutorial`), toutes branches confondues. | Il est probablement sur ton PC, comme `ares_v5.py`. Sans lui, impossible de « s'intégrer » : il faut soit le pousser, soit construire une interface autonome. |
| 2 | `Hypertracker/main` est un **classeur de wallets** dont la garde (`ht/garde.py`) **interdit explicitement** « bot de trading », « backtest de stratégie », « stop loss », « take profit », « taker », « signal de trading », « recherche d'edge ». | **Conflit de gouvernance** : la mission APEX touche toutes ces branches. Décision humaine requise (§1.4). |
| 3 | Hyperliquid REST **et** WebSocket vérifiés en direct. Carnet limité à **20 niveaux (≈ ±4 bp sur BTC)**. Flux `l2` (snapshot + diffs) reconstruit **exactement**. | Source principale viable. Mais **aucun historique tick** via l'API : tout backtest exige une collecte en avant. |
| 4 | CoinGlass : les endpoints documentés existent, mais **100 % des appels** avec la clé configurée renvoient `{"code":"401","msg":"Upgrade plan"}`. | **Spot Flow et Whale Tracker multi-exchanges : données indisponibles aujourd'hui.** |
| 5 | **Prior scientifique très défavorable** : 215 tests pré-enregistrés dans `ares-btc-v1`, **0 validé**. L'absorption sur barres (R-009 H7) et le déséquilibre de flux taker (H-02a, écart ×31 à ×76 face aux coûts) sont **rejetés**. | Seule formulation **jamais testée** : la microstructure L2 native Hyperliquid à haute fréquence. C'est la seule légitime pour APEX. |
| 6 | Coût aller-retour taker ≈ **9,2 bp** sur BTC ; mouvement horaire **médian** BTC = **18,8 bp** (208 jours). | Un signal order flow à 5–15 min paie un coût du même ordre que le mouvement médian. Stops et horizons doivent être larges. |

**Recommandation :** package séparé `apex/` (la garde `ht/` reste intacte), collecte 24/7
d'abord, **mesure** de l'absorption avant de construire décision, paper trading et interface,
avec une porte de faisabilité chiffrée (§4.6).

---

## 1. Diagnostic du projet existant

### 1.1 Ce qui existe réellement

| Emplacement | Contenu | État vérifié |
|---|---|---|
| `Hypertracker` · `main` (`7701866`) | **HyperTracker** : classement bayésien de wallets Hyperliquid. 45 modules `ht/`, 5 scripts `app/`, app React/Vite `web/`. | **416 tests Python verts** (3,4 s). 155 tests `-m lent` non exécutables ici (lac de données local). **63 tests vitest verts**. |
| `Hypertracker` · `claude/relaxed-tesla-pjozer` (branche de travail) | `.mcp.json` + `docs/notebooklm-mcp.md` uniquement. | **Aucun ancêtre commun avec `main`** (historique orphelin). |
| `ares-btc-v1` · 5 branches (privé) | Corpus de recherche Binance (H-01…H-04), `hedge_system` (PaperBroker), `paper_researcher` (215 tests pré-enregistrés). | Lu en lecture seule. |
| `C:\Users\maram\Documents\ARES.V5\ares_v5.py` (ton PC) | `NormEvent`, `BookState`, `FlowState`, `SweepDetector`, `RiskManager`, `OFEngine`, `Recorder`/`ReplayFeed`, **`HyperliquidWSFeed`** (l. 735), `HyperliquidExecutor` (stub désactivé). Source : `ares-btc-v1/RESEARCH_MEMORY/sources/phase0_scout_architecture.json`. | **Inaccessible** : dans aucun dépôt GitHub. |
| APEX TERMINAL, `127.0.0.1:8787` | — | **Introuvable.** |

### 1.2 Ce qui est réutilisable (Hypertracker)

| Module | Utilité pour APEX |
|---|---|
| `ht/schema.py` | `Clocks` (valid_time / knowable_at / ingest_time), `InsufficientData`, statut DERIVED/OBSERVED. Indispensable : le flux trades rejoue l'historique récent à la souscription (§2.2). |
| `ht/validation.py` | Géométrie walk-forward avec purge et embargo, vérifiée. |
| `ht/oos.py` | Découpage train → calibration → test avec disjonction vérifiée. |
| `ht/montecarlo.py` | Bootstrap par blocs, tests de permutation. |
| `ht/calibration.py` | Isotonique + ECE : base d'une « confiance statistiquement calibrée ». |
| `ht/regime.py` | Régimes tendance/range × compression/expansion : découpage par régime exigé en §12 de la mission. |
| `ht/hl_public.py` | Client REST avec limiteur de débit (à étendre : `l2Book`, `candleSnapshot`, `meta`). |

Non réutilisables : `ht/sweep.py` (barres horaires, branche abandonnée), la logique de
classement, `orchestrateur.py`/`delegation.py` (couplés à la garde, ils refuseraient les
tâches APEX).

Le `PaperBroker` de `ares-btc-v1/hedge_system/execution/paper.py` se déclare lui-même
inadapté au P&L : « ne connaît ni la file d'attente, ni la sélection adverse », slippage
fixe. Ses états d'ordre, son idempotence et sa réconciliation sont de bons patrons, pas un
moteur réutilisable tel quel.

### 1.3 Défauts préexistants trouvés pendant l'audit (non corrigés)

| # | Défaut | Preuve | Correction proposée |
|---|---|---|---|
| D1 | Le motif `data/` du `.gitignore` racine exclut **`web/src/data/`**. La couche de chargement de l'app web n'a jamais été commitée. | `git check-ignore -v web/src/data/x.ts` → `.gitignore:1:data/` ; `tsc -b` : **6 erreurs** (`Cannot find module '@/data/chargeur'`) ; vitest 63 au lieu des 72 du journal. | Ancrer le motif (`/data/`) et commiter les fichiers depuis ton PC. **Je ne peux pas** : ils n'existent que chez toi. |
| D2 | `tests/test_generer_web.py` plante à la collecte sans le lac de données (lecture de `classement_wallets.json` à l'import). | `FileNotFoundError` à la collecte. | Marquer `lent` ou différer la lecture. |
| D3 | Le crochet Stop de `.claude/settings.json` code en dur `/c/Users/maram/Hypertracker`. | Lecture du fichier. | Sans effet hors de ton PC ; à laisser tel quel. |
| D4 | `HT_DATA_ROOT` a pour défaut un chemin Windows. | `ht/garde.py`, `ht/verifier.py`. | APEX utilisera sa propre variable, multiplateforme. |

### 1.4 Conflit de gouvernance — décision requise

`ht/garde.py` verrouille `OBJECTIF = "identifier, classer et suivre les wallets Hyperliquid
les plus performants…"` et liste dans `BRANCHES_ABANDONNEES` : *sweep, edge de trading,
signal de trading, maker/taker, taker, backtest de strategie, tp/sl, take profit, stop loss,
bot de trading, strategie d'execution, recherche d'edge, alpha…* Ces branches ont été
fermées **sur mesure** (SWEEP_TAKER 0/12, SWEEP_MAKER 0/60, etc. — `ht/project_state.json`).

**Ce que la garde bloque mécaniquement :**
- `python -m ht.verifier` (et le crochet Stop) vérifie la **constante** `OBJECTIF`, les sceaux
  SHA256 et les 12 seuils. Un package séparé ne le casse pas **tant qu'on ne touche à rien de
  cela** ;
- `orchestrateur.py` et `delegation.py` refusent toute tâche ou sortie contenant ces mots.
  APEX ne doit donc jamais passer par ces couches.

| Option | Description | Avis |
|---|---|---|
| **A** | Package `apex/` dans `Hypertracker`, objectif propre documenté, tests propres. Importe les utilitaires purs de `ht/` ; `ht/garde.py` et les seuils **inchangés**. | **Recommandée.** Non destructive, réutilisation directe. |
| B | Modifier `ht/garde.py` pour autoriser le trading. | **Déconseillée** : détruit la garde anti-dérive que le projet a construite après six expériences brûlées. |
| C | Nouveau dépôt dédié. | Isolation maximale, mais copie des utilitaires (`ht/validation.py`, etc.). |

Corollaire de l'option A : la branche de travail est orpheline. Il faudra la **repartir de
`main`** (le commit NotebookLM reste intact sur `claude/install-notebooklm-mcp-vlsxip`).

---

## 2. Données réellement accessibles (vérifié en direct le 2026-12-19)

### 2.1 Hyperliquid — REST `POST https://api.hyperliquid.xyz/info`

| Requête | Observé | Limite |
|---|---|---|
| `l2Book` BTC | **20 niveaux/côté**, pas de 1 $, spread 1 $ = **0,21 bp**, bande visible **±4,0 bp**, profondeur bid 8,1 M$ / ask 4,0 M$ (10:35 UTC). Champs `px`, `sz`, `n`. | Poids 2. |
| `recentTrades` BTC | **10 trades seulement** (~7 s). Champs `coin, side, px, sz, time, hash, tid, users[acheteur, vendeur]`. | **Aucun historique tick.** |
| `candleSnapshot` | Plafond **5 000 bougies** : 1m ≈ 3,5 jours, 1h ≈ 208 jours. Champs `t,T,s,i,o,c,h,l,v,n`. | **Pas de volume acheteur agressif** dans les bougies. |
| `meta`, `metaAndAssetCtxs` | 235 perps ; BTC `szDecimals` 5, levier max 40 ; contexte : funding, OI, volume 24 h (3,65 G$), premium, oracle, mark, mid, `impactPxs`. | — |

Débit (documentation officielle) : 1 200 de poids par minute et par IP ; WS : 10 connexions,
1 000 souscriptions, 2 000 messages envoyés par minute.

### 2.2 Hyperliquid — WebSocket `wss://api.hyperliquid.xyz/ws`

Deux captures brutes (90 s et 75 s, samedi), 1 373 messages, chaque message horodaté à la
réception.

| Canal | Cadence | Contenu observé | Verdict |
|---|---|---|---|
| `trades` | ~1,7 trade/s BTC | `side` = côté **agresseur** (B/A, confirmé par la doc « Notation »). À la souscription, **rejeu des ~30 derniers trades** (étalés sur 26 s). | Dédoublonner par `tid` à chaque reconnexion. |
| | | **`tid` non monotone** dans le flux. | **Inutilisable pour détecter une perte de message.** |
| | | **54 trades sur 152 (36 %) ont un hash nul** `0x000…`. | Origine **à établir** (ne pas supposer) ; le regroupement par hash échoue pour eux. |
| | | Un ordre agresseur touchant N makers = N trades (jusqu'à **30 fills** pour un ordre). | Agréger par (instant, adresse agresseur) : `users[0]` si `B`, `users[1]` si `A`. |
| `l2Book` (défaut) | **1 snapshot / ~18,2 s** | 20 niveaux. L'accusé révèle un paramètre **`fast`** absent de la doc consultée. | Trop lent pour l'order flow. |
| `l2Book` `fast: true` | 1 / ~0,54 s | **5 niveaux seulement.** | Trop peu profond. |
| `l2` | ~1 / bloc | Snapshot `s`, puis diffs `u` (clair) ou `c` (base64 + deflate brut), 20 niveaux. | **Source recommandée.** Reconstruction vérifiée : **137/137** top-5 identiques aux snapshots rapides, **5/5** carnets 20 niveaux identiques aux snapshots lents, **35/35** BBO concordants, **0** carnet croisé. |
| `bbo` | ~3,4 / s | Meilleur bid/ask + taille + nombre d'ordres. | Contrôle croisé. |
| `activeAssetCtx` | ~1 / s | Funding, OI, mark, oracle, premium. | Contexte et funding réel pour le paper. |

**Délai réception − horodatage serveur :** médiane ≈ **335 ms**, p95 ≈ 480 ms, max ≈ 1 s,
identique sur tous les canaux ; aucun trou de réception > 0,8 s. Ce délai inclut le décalage
d'horloge du conteneur et le proxy : ce n'est **pas** une latence réseau pure.

Remarque d'infrastructure : la documentation du proxy de ce bac à sable annonce les
WebSocket non supportés ; ils ont pourtant fonctionné. Fragile : le collecteur de production
ne doit pas dépendre de cet environnement.

### 2.3 Historique Hyperliquid

| Source | État |
|---|---|
| API | Aucun historique tick ni carnet (10 trades, 5 000 bougies). |
| Collecte en avant | **Seul moyen** d'obtenir les diffs `l2` à ~0,5 s. |
| S3 `hyperliquid-archive` (snapshots L2, contextes d'actifs) | Joignable, **accès anonyme refusé** (« requester pays » : compte AWS requis, transfert facturé). La doc précise : « no guarantee of timely updates and data may be missing ». Jamais évalué par les projets précédents. |
| S3 `hl-mainnet-node-data/node_fills_by_block` (tous les fills) | Même statut. |
| Dataset local `ares_data/trades_signed.db` (7 M trades BTC) | **Disqualifié** par l'audit E-003 d'`ares-btc-v1` : 60 % d'heures vides, plage continue max 40 h, biais horaire ×10,4 (PC allumé/éteint). |

**Leçon portée à l'architecture :** la collecte doit tourner **24/7** sur une machine
toujours allumée, sinon le jeu de données est biaisé dès sa naissance.

### 2.4 CoinGlass

**Endpoints documentés** (docs.coinglass.com, via Context7) :

| Besoin de la mission | Endpoint | Plan requis (doc) |
|---|---|---|
| Spot taker buy/sell, par paire | `/api/spot/taker-buy-sell-volume/history` | Intervalle : Hobbyist ≥ 4 h, Startup ≥ 30 min, Standard+ libre (règle générale de la doc) |
| Spot taker buy/sell, agrégé multi-exchanges | `/api/spot/aggregated-taker-buy-sell-volume/history` | idem |
| Spot CVD, par paire / agrégé | `/api/spot/cvd/history`, `/api/spot/aggregated-cvd/history` | **Startup+** |
| Footprint spot (90 j) | `/api/spot/volume/footprint-history` | **Contradictoire** : Standard+ sur une page, Professional+ sur une autre |
| Grosses positions | `/api/hyperliquid/whale-position`, `/api/hyperliquid/whale-alert` (> 1 M$) | **Startup+** — **Hyperliquid uniquement** |
| Liquidations | `/api/futures/liquidation/order` (7 jours, par exchange) ; WS `liquidation_orders` | — |
| Flux on-chain | `/api/exchange/chain/tx/list` (**ERC-20 uniquement**), `/api/exchange/balance/list` (horaire) | — |
| Trades futures temps réel | WS `futures_trades@{exchange}_{symbol}@{minVol}` | **Standard+** |

**Tarifs** (résultats de recherche citant coinglass.com/pricing ; la page elle-même n'a pas
pu être lue depuis ici — **à confirmer**) : Hobbyist 29 $/mois, 30 req/min, usage personnel ;
Startup 79 $/mois, 80 req/min, personnel ; Standard 299 $/mois, 300 req/min, commercial ;
Professional 699 $/mois, 1 200 req/min ; Enterprise sur devis. Pas d'offre gratuite.

**Test en direct** (15 requêtes espacées de 2,5 s, clé injectée par le proxy, jamais vue ici) :

| Résultat | Endpoints |
|---|---|
| HTTP 200 + `{"code":"401","msg":"Upgrade plan"}` | **Tous**, y compris `/api/futures/supported-coins` |
| HTTP 404 « Endpoint not found » | `/api/spot-aggregated-taker-buy-sell-volume/history` et `/api/v2/whale-transfer`, deux chemins **pourtant documentés** |
| En-têtes de quota `API-KEY-MAX-LIMIT` | Absents |

**Conclusion : avec la clé configurée, aucune donnée CoinGlass n'est accessible.** Je ne peux
pas distinguer clé gratuite, plan expiré ou clé non reconnue : seule la réponse littérale est
établie. Les modules Spot Flow et Whale Tracker afficheraient « INDISPONIBLE ».

Incohérences documentaires à vérifier empiriquement avant tout usage : convention `side`
(flux `futures_trades` : « 1 = vente, 2 = achat » ; liquidations : « 1 = achat, 2 = vente ») ;
disponibilité du footprint.

Granularité : avec Hobbyist (≥ 4 h) ou Startup (≥ 30 min), le flux spot est trop grossier
pour confirmer un signal intrajournalier. **Standard (299 $/mois) est le minimum** pour du
1–5 min.

### 2.5 Conversion EUR

Taux de référence BCE joignable (`data-api.ecb.europa.eu`) : **2026-12-18 : 1 EUR = 1,0704
USD**. Publication quotidienne vers 16 h CET, rien le week-end. Règle proposée : pour chaque
montant, le **dernier taux publié avant l'événement** (jamais le taux du jour s'il est publié
après le trade — ce serait une fuite). Hypothèse documentée : 1 USDC = 1 USD.

---

## 3. Limitations techniques et tarifaires

### 3.1 Économie du signal (mesurée)

| Élément | Valeur | Source |
|---|---|---|
| Frais perp, palier de base | taker **4,5 bp**, maker **1,5 bp** | Doc Hyperliquid « Fees » |
| Aller-retour taker + spread BTC | ≈ **9,2 bp** | 2 × 4,5 + 0,21 |
| Maker à l'entrée + taker à la sortie | ≈ 6,2 bp | — |
| \|mouvement\| BTC médian | 1 h **18,8 bp** · 4 h 39 bp · 24 h 112 bp | 5 000 bougies 1h réelles |
| \|mouvement\| BTC médian, fenêtre récente (volatile) | 5 min 11,1 · 15 min 18,5 · 60 min 43,8 bp | 5 000 bougies 1m |
| Brut du flux taker (H-02a, données HL) | **+0,128 bp** par aller-retour (30 s) | `ares-btc-v1`, 42 963 fenêtres OOS |

**Implication :** pour que les frais pèsent ≤ 0,2 R, il faut un stop R ≥ 46 bp en
taker/taker, soit sur BTC des détentions de l'ordre de plusieurs heures. Une logique
d'absorption « scalping » à 15 min paierait environ la moitié du mouvement médian en frais.
C'est l'arithmétique qui a tué SWEEP_TAKER, H-02a et R-006 ; elle s'applique ici.

### 3.2 Prior scientifique (`ares-btc-v1`)

| Idée | Statut | Preuve |
|---|---|---|
| Déséquilibre de flux taker brut, 30 s / 60 s | **REJETÉ** | H-02a : brut +0,128 bp contre 4 bp de coût plancher, écart ×31–76, malgré p = 0,0012 |
| **Absorption au balayage** (fort delta contre le balayage) / divergence de CVD | **REJETÉ** | R-009 H7/H8 : +0,02 à +0,03 R, p ≥ 0,15 (barres 5 min Binance) |
| Fade du flux extrême (Makarov-Schoar) | **REJETÉ** | R-013b : le flux annonce une **continuation**, pas un retournement ; net −10 à −11 bp |
| OFI L1 décalé → rendement 1–15 min | INFORMATIF minuscule (BTC 1 min), **non rentable** | R-015 |
| Balayage × rechargement du carnet (bandes ±1 %) | ABANDONNÉ | Phénomène invisible à ce grain ; effet 1–2 bp |
| **Absorption mesurée au niveau L2 natif HL (ajouts/retraits, ~0,5 s)** | **JAMAIS TESTÉ** | « Ce qu'il faudrait : collecte en avant du carnet Hyperliquid 20 niveaux à haute fréquence » (EXPLORE_liquidity) |

Bilan du registre : « aucune idée n'est SUPPORTED. Le système actuel n'a aucun avantage
validé. » Toute formulation plus riche doit démontrer un gain de **plusieurs ordres de
grandeur**, pas un raffinement.

### 3.3 Limites des données

- 20 niveaux ≈ ±4 bp sur BTC à pleine précision : une absorption plus loin est invisible.
  L'agrégation `nSigFigs=4` élargit à ±42 bp mais perd la granularité.
- Les diffs `l2` n'incluent pas le nombre d'ordres par niveau.
- Carnet **agrégé par prix** : pas d'ordres individuels, pas de position dans la file, pas
  d'ajouts/annulations par ordre. Les ordres cachés ou retirés avant exécution ne sont pas
  identifiables. Le modèle de remplissage des ordres limites reste donc **incertain par
  construction** : il faut des bornes conservatrice et optimiste, et publier les deux.
- Pas d'historique : 300 trades hors échantillon indépendants demanderont des semaines ou
  des mois de collecte. La durée réelle dépend du taux d'événements, **inconnu**, à mesurer
  dès les premiers jours.

### 3.4 Infrastructure

- Ce conteneur cloud est éphémère : **ce n'est pas un hôte de collecte**.
- Un PC personnel produit un dataset biaisé (E-003). Il faut une machine allumée en
  permanence : petit VPS ou mini-PC.
- Volume mesuré, BTC, un samedi (trades + `l2` + BBO + snapshots lents) : ≈ **160 Mo/jour
  brut**, compression ×3,7–4. Un jour de semaine sera plus lourd. Ordre de grandeur pour
  5 actifs sur 90 jours : quelques dizaines de Go compressés.

### 3.5 Coûts

| Poste | Coût |
|---|---|
| Hyperliquid (données) | Gratuit |
| CoinGlass | 0 donnée aujourd'hui. Startup 79 $/mois : CVD et whales HL à ≥ 30 min. Standard 299 $/mois : granularité intrajournalière (tarifs à confirmer) |
| Historique S3 Hyperliquid | Compte AWS, transfert facturé au volume (tarif AWS à vérifier) |
| Hôte 24/7 | Petit VPS ou mini-PC |

---

## 4. Architecture proposée

### 4.1 Principes

1. **Package séparé `apex/`** (option A), Python asyncio ; `ht/` intact, utilitaires purs
   importés.
2. **Brut d'abord** : chaque message WS est enregistré tel quel (append-only, compressé,
   rotation quotidienne, manifeste + SHA256) **avant** toute normalisation. Le replay
   repasse exactement les mêmes octets que le live.
3. **Trois horloges** (`ht.schema.Clocks`) : horodatage serveur (valid_time), réception
   locale (knowable_at), ingestion. Une décision n'utilise que des données dont la
   **réception** précède l'instant de décision. Le backtest rejoue par ordre de réception.
4. **Événement normalisé pivot** (esprit `NormEvent`) : `AggressiveOrder`, `BookDiff`,
   `BookSnapshot`, `BBO`, `AssetCtx`. L'aval ignore la source.
5. **Aucun repli fictif** : une source absente produit un état `UNAVAILABLE` explicite,
   avec provenance et heure, affiché tel quel.
6. **`LIVE_TRADING = False`** en constante, vérifiée par un test ; aucune clé privée lue
   nulle part.

### 4.2 Flux

```
 Hyperliquid WS (trades, l2, bbo, activeAssetCtx)     REST (meta, l2Book, candles)     BCE (EUR)
        │                                                    │                         │
        ▼                                                    ▼                         ▼
 collectors/ ── RawRecorder (JSONL compressé + manifeste) ──► storage/raw ──► ReplayFeed
        │                                                                          │
        ▼ normalisation (dédoublonnage tid, agrégation par ordre agresseur)        │
   NormEvent ◄─────────────────────────────────────────────────────────────────────┘
        │
        ├─► book/      BookState (snapshot + diffs l2 ; contrôles : croisé, index hors borne,
        │              divergence vs snapshot lent 20 niveaux → resync + drapeau de trou)
        ├─► flow/      métriques : D, CVD, TFI, OFI (CKS), efficacités E_b/E_s normalisées,
        │              renouvellement de liquidité, intensité des trades
        ├─► context/   Spot Flow, Whales (CoinGlass si plan ; sinon UNAVAILABLE)
        ▼
   detectors/ (absorption | épuisement) ─► confirmation ─► decision/ (BUY | SELL | NO_TRADE
        │                                                    + explication complète)
        ▼
   risk/ (portes avant entrée) ─► paper/ (simulateur d'exécution) ─► positions, ledger
        │
        ▼
   journal/ (chaque décision + empreinte des données disponibles)   research/ (études, walk-forward)
        │
        ▼
   api/ (serveur local 127.0.0.1:8787 si libre) ─► ui/ (interface temps réel)
```

### 4.3 Collecteur (Phase 4) — exigences

- Reconnexion avec backoff exponentiel + jitter ; resouscription ; ping périodique.
- **Chien de garde par canal** : un canal muet au-delà de son intervalle normal mesuré
  déclenche une alerte et une resynchronisation.
- **Détection de perte de messages** : aucun numéro de séquence n'existe (`tid` non
  monotone, diffs sans séquence). On détecte donc par **réconciliation** : carnet reconstruit
  contre snapshot lent 20 niveaux toutes les ~18 s, et BBO reconstruit contre flux `bbo`.
  Tout écart marque la période comme « trou » ; elle est exclue des études.
- Dédoublonnage des trades par `tid` (rejeu de ~30 trades à chaque souscription).
- Mesure continue du délai réception − serveur, publiée dans le rapport de qualité.

### 4.4 Mesures order flow (Phase 5) — définitions à pré-enregistrer

Fenêtres en temps d'événement W (ex. 30 s, 60 s, 5 min), **figées avant de regarder les
données de test**.

| Mesure | Définition | Utilité |
|---|---|---|
| Volume agressif `V_b(W)`, `V_s(W)` | Somme des notionnels par ordre agresseur agrégé | Qui attaque, combien |
| Delta `D = V_b − V_s` ; CVD | Cumul de D, remis à zéro par session définie | Rapport de force cumulé |
| TFI | `D / (V_b + V_s)` ∈ [−1, 1] | Déséquilibre sans unité |
| OFI (Cont-Kukanov-Stoikov) | Somme des variations signées de taille au meilleur bid/ask, sur les événements L1 | Pression sur le carnet, distincte des trades |
| Efficacité vendeuse `E_s` | `max(0, −ΔP/σ) / (V_s / V̄)` : σ = volatilité réalisée passée, V̄ = volume médian passé par fenêtre | Sans dimension : « combien la vente fait baisser, par unité de pression normale » |
| Efficacité acheteuse `E_b` | symétrique | idem |
| Renouvellement de liquidité | Taille ajoutée au côté attaqué dans la bande top-N pendant W / taille consommée par les trades pendant W | Le carnet tient-il ou se reconstitue-t-il ? |
| Intensité | Ordres agresseurs par seconde, normalisés par leur médiane passée | Vitesse du marché |

Anti-double-comptage : TFI et D partagent la même information (ne jamais les additionner
dans un score) ; l'OFI mesure le carnet, pas les trades. Une matrice de corrélation des
mesures sera publiée avant tout modèle.

**Distinction formelle (mission §4) :**
- **Absorption (vendeuse)** : `V_s/V̄` élevé **et persistant** sur les sous-fenêtres
  récentes, `E_s` bas, renouvellement côté bid ≥ 1.
- **Épuisement (vendeur)** : `V_s/V̄` **décroissant** sur des sous-fenêtres consécutives après
  une phase de forte pression, sans nouveau plus bas.
- **Confirmation** : bascule du TFI sur une fenêtre courte **et** franchissement du plus haut
  de la fenêtre d'absorption dans un délai T. Sinon : NO_TRADE.

Tous les seuils = quantiles estimés sur le **train seul**, avec compteur d'essais.

### 4.5 Simulateur paper (Phase 8) — exigences

- **Ordre au marché** : parcourt le carnet reconstruit **après la latence simulée** ; une
  taille au-delà des 20 niveaux visibles produit un remplissage partiel ou un refus, jamais un
  prix inventé.
- **Ordre limite** : rempli seulement si le volume agressif au prix (ou au travers) dépasse
  la file estimée devant nous + notre taille. Borne conservatrice : position en fin de file,
  aucune amélioration par annulations. Borne optimiste publiée à côté.
- Frais maker/taker par palier, **funding horaire réel** (`activeAssetCtx`), stop déclenché
  sur les trades et exécuté au carnet après latence, stops **jamais modifiés a posteriori**.
- Ledger idempotent ; P&L brut et net en USD et en EUR (§2.5).

### 4.6 Validation et porte de faisabilité

- Étude d'événements d'abord : profil MFE/MAE des absorptions détectées, en R, nets de frais.
- **Porte de faisabilité (proposée entre les Phases 5 et 7)** : si, sur les premières semaines
  collectées, l'espérance **brute** des événements n'atteint pas au moins ~2× le coût en R,
  on s'arrête avant de construire décision, paper et interface. C'est la règle « mesurer
  avant de construire » qui a fait gagner du temps aux deux projets précédents.
- Ensuite seulement : protocole pré-enregistré, walk-forward ≥ 3 plis (purge/embargo via
  `ht/validation.py`), ≥ 300 trades OOS indépendants (un trade par actif à la fois,
  espacement minimal), bootstrap et permutation (`ht/montecarlo.py`), correction des tests
  multiples, sensibilité ±20 % des paramètres, découpage par régime (`ht/regime.py`).
- Références de comparaison : entrées aléatoires appariées (même sens, heure, volatilité),
  **suivi du flux** (R-013b trouve une continuation : c'est l'hypothèse concurrente à
  battre), et NO_TRADE permanent (espérance 0).

### 4.7 Arborescence proposée

```
apex/
  config/        réglages (TOML), LIVE_TRADING = False, secrets via variables d'environnement
  collectors/    hyperliquid_ws.py, hyperliquid_rest.py, coinglass.py, fx_ecb.py
  storage/       brut compressé + Parquet normalisé + manifestes
  book/          BookState, contrôles d'intégrité
  flow/          métriques order flow
  detectors/     absorption, épuisement, confirmation
  context/       spot_flow.py, whales.py (Available | Unavailable + provenance)
  decision/      moteur BUY / SELL / NO_TRADE + explication
  risk/          portes avant entrée
  paper/         simulateur d'exécution, positions, ledger
  journal/       journal des décisions
  research/      études, walk-forward, rapports
  api/           serveur local (REST + push temps réel)
  ui/            interface
tests/apex/      tests hors ligne (données enregistrées), rapides
```

Nom de dossier `data` **proscrit** dans `apex/` (cf. défaut D1).

---

## 5. Risques de régression

| # | Risque | Parade |
|---|---|---|
| R1 | Toucher `ht/garde.py`, `OBJECTIF` ou un seuil scellé fait échouer `ht.verifier` (et le crochet Stop sur ton PC). | Aucune modification de `ht/` ; contrôle « diff vide sur `ht/` » à chaque phase. |
| R2 | Le verifier lance `pytest` sur `tests/` : des tests APEX lents ou réseau ralentiraient ou casseraient le crochet. | Tests APEX **hors ligne**, sur captures enregistrées, rapides ; tests réseau sous marqueur dédié exclu par défaut. |
| R3 | Le motif `data/` du `.gitignore` avalerait tout dossier `data` d'APEX. | Aucun dossier `data` dans `apex/` ; données runtime hors dépôt (`APEX_DATA_ROOT`). |
| R4 | Versions de dépendances partagées (numpy, pandas, pyarrow, duckdb). | Dépendances APEX en groupe optionnel ; suite `ht` (416 tests) relancée à chaque phase. |
| R5 | Port 8787 déjà pris par APEX TERMINAL (s'il existe chez toi). | Port configurable, vérifié avant écoute ; intégration plutôt que doublon si APEX TERMINAL est fourni. |
| R6 | L'app `web/` ne compile pas depuis un clone propre (D1). | Ne pas greffer l'UI APEX dans `web/` tant que D1 n'est pas réglé. |
| R7 | Branche de travail orpheline : construire dessus divergerait de `main`. | Repartir de `main` (avec ton accord). |
| R8 | Écrire dans `HT_DATA_ROOT` polluerait le lac HyperTracker. | APEX n'écrit que sous `APEX_DATA_ROOT`. |

---

## 6. Décisions demandées avant tout code

1. **APEX TERMINAL** : où est-il (chemin sur ton PC, dépôt) ? S'il n'existe pas dans un dépôt,
   j'en construis l'interface en autonome sur 127.0.0.1:8787.
2. **Gouvernance** : option A (package `apex/` dans Hypertracker, `ht/` intact, branche
   repartie de `main`) ou option C (nouveau dépôt) ?
3. **CoinGlass** : quel plan est actif sur ce compte ? Aujourd'hui tout répond « Upgrade
   plan ». Sans plan, Spot Flow et Whale Tracker multi-exchanges resteront « INDISPONIBLE »
   (alternative gratuite partielle : les trades Hyperliquid portent les adresses des deux
   contreparties, ce qui permet un suivi des gros acteurs **sur Hyperliquid uniquement**).
4. **Hôte de collecte 24/7** : VPS, mini-PC, autre ?
5. **Historique S3 Hyperliquid** (optionnel) : un compte AWS pour l'accès « requester pays » ?
6. **Périmètre initial** : BTC seul, ou BTC + ETH (+ SOL) ?

---

## Annexe — fichiers et commandes

- Fichiers modifiés dans le dépôt : **ce document uniquement**.
- Base de tests (worktree de `main`, environnement virtuel isolé) :
  `HT_DATA_ROOT=<vide> pytest -q --ignore=tests/test_generer_web.py` → **416 passed, 155
  deselected** ; `npx vitest run` → **63 passed** ; `npx tsc -b` → 6 erreurs (D1).
- Réseau : hôtes `api.hyperliquid.xyz` et `data-api.ecb.europa.eu` autorisés pour la
  session ; clé CoinGlass enregistrée côté proxy (jamais lue par le code ni affichée).
