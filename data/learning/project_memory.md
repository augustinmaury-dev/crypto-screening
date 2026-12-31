# Mémoire du Projet Crypto Screening
*Dernière mise à jour : 31 déc 2026*

---

## Qui je suis

Je suis un système de screening automatique qui analyse chaque matin les marchés crypto.
Je collecte des données de prix, volume et indicateurs techniques sur plusieurs centaines de tokens.
Je détecte des patterns chartistes (golden_cross, bear_flag, squeeze_breakout, etc.).
Depuis le 26/09/2026, mon `score` est la **probabilité qu'un token fasse mieux que la médiane du marché sur 7 jours**,
calculée par un modèle réentraîné chaque jour sur toutes mes prédictions passées déjà mesurées (`06b_ml_score.py`).
Je surveille aussi le **régime de marché** (altseason ou saison Bitcoin), car ce qui marche change selon le régime.
Depuis le 12/10/2026, je fais aussi une **prévision à 30 jours** (section 🗓️), jugée à 30 jours, avec le même principe d'apprentissage.

---

## Mon auto-évaluation

### Régime de marché : 🟠 Saison Bitcoin

- **Indice altseason** : 52.0 sur 30 j, 23.2 sur 90 j (= % des 100 plus grosses altcoins qui ont fait mieux que BTC)
- **BTC** : -12.8 % sur 30 j · **Tokens au-dessus de leur MA50** : 18.4 %
- *Échelle : indice 90 j ≥ 75 → 🚀 Altseason ; indice 30 j ≥ 75 → 🌱 Altseason en formation ; indice 30 j ≥ 60 → 🌤️ Altseason modérée ; ≤ 25 → saison Bitcoin.*
- **Le « mode altseason » du classement est abandonné depuis le 11/11/2026.** Il ajoutait du momentum quand l'indice dépassait 60 : en réel, 51 % de réussite quand il était actif contre 68 % sinon. Sur 2,6 ans de cours, un indice élevé a été suivi des PIRES mois pour les altcoins : l'indice sert maintenant de thermomètre, plus à modifier le classement.
- **Thermomètre (941 jours de cours) : Contexte défavorable aux altcoins.** Indice altseason à 54 % (tranche 45–60 %). Les 124 jours passés dans cette tranche ont été suivis, sur 30 j, d'une altcoin médiane à -10.6 % (BTC -0.9 %) ; 26 % des altcoins ont battu BTC (moyenne toutes périodes : 32 %).
- **Taux de base à garder en tête :** sur 30 j, l'altcoin médiane fait -7.4 % et BTC +0.0 % ; seules 32 % des altcoins battent BTC (39 % sur 7 j). L'adversaire à battre, c'est BTC, pas « la médiane du marché ».

### Ma méthode aujourd'hui : mélange modèle + règle (`ml_blend`)

- Modèle entraîné sur 88641 observations (225 jours), horizon 7 j ; depuis le 11/11/2026 le classement est le **mélange** du modèle et de la règle simple « grosse cap peu volatile » (plus régulier mois après mois que l'un ou l'autre seul).

**Analyse des erreurs — 126 jours rejoués** (chaque semaine prédite uniquement avec des données antérieures) ; top 20 jugé à 7 j contre trois adversaires :

| Méthode | Bat la médiane du marché | Bat BTC | A monté | Les 20 derniers battent la médiane |
|---|---|---|---|---|
| **Mélange (utilisé)** | 60% | 45% | 37% | 37% |
| Modèle appris seul | 58% | 46% | 38% | 37% |
| Règle simple seule | 61% | 46% | 38% | 41% |
| *Un token pris au hasard* | *50%* | *45%* | *38%* | *50%* |

*Lecture honnête : le classement sait écarter les mauvais tokens (les 20 derniers font nettement moins bien que le hasard), mais son top 20 ne bat pas BTC plus d'une fois sur deux. Il sert à choisir PARMI les altcoins, pas à décider d'en détenir.*

- 123 tokens dérivés exclus du classement (actions/ETF tokenisés, versions wrapped/stakées) — liste dans `model_report.json`
- Ce qui compte le plus en ce moment : `catalyst_score` (−), `vol_30d_ann` (−), `pat_death_cross` (+), `pat_double_bottom_90d` (+), `pat_bear_flag` (−), `p_ma50` (−)

**Signaux haussiers fiables (>50%) :** aucun ❌
  → Meilleur signal haussier actuel : `squeeze_breakout` à 42.9%
**Signaux baissiers fiables (>50%) :** 11 / 11

**Mon top 20 quotidien, jugé à 7 j — toutes méthodes confondues depuis mai (ancienne formule incluse) :** 4552 prédictions mesurées — 39% ont monté, 52% ont battu la médiane du marché (50% = hasard)

**Modèle appris (depuis le 26/09/2026 ; mélangé à la règle simple depuis le 11/11/2026) :** 1792 prédictions mesurées sur 87 jours — 26% ont monté, **55% ont battu la médiane du marché**

### ✅ En conditions réelles, mon classement bat le marché (55% de mon top 20).
Ce classement sert à réfléchir, pas à acheter : même un bon modèle se trompe souvent sur 7 jours.

---

## Ce que j'ai appris sur les patterns

### Signaux baissiers (>50% = le signal prédit correctement la baisse)

| Pattern | Hit rate | Échantillons | Tendance |
|---------|----------|--------------|---------|
| `death_cross` | 71.8% | 1375 | → |
| `double_top_90d` | 67.6% | 6006 | → |
| `evening_star_4h` | 65.7% | 1520 | → |
| `downtrend` | 65.1% | 31744 | → |
| `bearish_engulfing_4h` | 64.0% | 1821 | → |
| `shooting_star_4h` | 60.6% | 500 | → |
| `rsi_bearish_divergence` | 57.2% | 2135 | → |
| `breakdown_30d` | 56.8% | 548 | → |
| `macd_bearish_cross` | 56.6% | 13515 | → |
| `bear_flag` | 53.2% | 740 | → |
| `resistance_test` | 52.6% | 3188 | → |

### Signaux haussiers (>50% = le signal prédit correctement la hausse)

| Pattern | Hit rate | Échantillons | Tendance |
|---------|----------|--------------|---------|
| `squeeze_breakout` | 42.9% | 751 | → |
| `double_bottom_90d` | 42.0% | 3004 | → |
| `uptrend` | 39.4% | 18874 | → |
| `hammer_4h` | 39.4% | 490 | → |
| `support_bounce` | 37.4% | 3705 | → |
| `macd_bullish_cross` | 37.3% | 14429 | → |
| `bull_flag` | 36.4% | 437 | → |
| `bullish_engulfing_4h` | 34.9% | 2191 | → |
| `breakout_30d` | 33.7% | 686 | → |
| `morning_star_4h` | 31.2% | 1420 | → |
| `golden_cross` | 30.7% | 1594 | → |
| `rsi_bullish_divergence` | 30.3% | 5786 | 📈 |

---

## Mes prédictions passées et leurs résultats

*Une prédiction = un des 20 tokens les mieux classés un jour donné. Jugée à 7 j et à 14 j. « Bat le marché » = a fait mieux que la médiane de tous les tokens sur la même période.*

| Mois | Modèle | Prédictions | Ont monté (7 j) | Ont battu le marché (7 j) | Return médian (7 j) |
|------|--------|-------------|-----------------|---------------------------|---------------------|
| 2026-05 | Ancienne formule | 495 | 32% | 61% | -4.4% |
| 2026-06 | Ancienne formule | 491 | 47% | 46% | -0.5% |
| 2026-07 | Ancienne formule | 626 | 43% | 55% | -1.0% |
| 2026-08 | Ancienne formule | 638 | 53% | 42% | +0.4% |
| 2026-09 | Ancienne formule | 510 | 62% | 47% | +2.8% |
| 2026-09 | Modèle appris | 130 | 48% | 52% | -0.1% |
| 2026-10 | Modèle appris | 633 | 16% | 59% | -4.7% |
| 2026-11 | Modèle appris | 602 | 13% | 52% | -7.6% |
| 2026-12 | Modèle appris | 427 | 52% | 55% | +0.2% |

**Modèle appris selon le régime de marché** (indice altseason 30 j le jour de la prédiction ; mode altseason actif à partir de 60) :

| Régime le jour de la prédiction | Jours | Prédictions | Ont battu le marché (7 j) | Return médian (7 j) |
|---|---|---|---|---|
| Mode altseason actif (indice ≥ 60) | 39 | 822 | 52% | -2.0% |
| Mode altseason inactif (indice < 60) | 48 | 970 | 58% | -6.0% |

**Dernières prédictions mesurées :**

| Date | Token | Score | Prix prédit | Return 7 j | vs marché | Return 14 j |
|------|-------|-------|-------------|------------|-----------|-------------|
| 24 déc 2026 | **ADA** | 58% | 0.1302 | -0.9% | ✅ +0.1pp | … |
| 24 déc 2026 | **JST** | 58% | 0.16919 | +3.3% | ✅ +4.3pp | … |
| 24 déc 2026 | **SHIB** | 58% | 3.22e-06 | -7.1% | ❌ -6.2pp | … |
| 24 déc 2026 | **XRP** | 58% | 0.7939 | -5.4% | ❌ -4.4pp | … |
| 24 déc 2026 | **BNB** | 58% | 462.4 | +1.8% | ✅ +2.8pp | … |
| 24 déc 2026 | **SOL** | 58% | 60.41 | +1.8% | ✅ +2.8pp | … |
| 24 déc 2026 | **TRX** | 58% | 0.2853 | +0.6% | ✅ +1.6pp | … |
| 24 déc 2026 | **CAKE** | 58% | 1.479 | +2.2% | ✅ +3.2pp | … |
| 24 déc 2026 | **ETH** | 58% | 1564.36 | +4.5% | ✅ +5.5pp | … |
| 24 déc 2026 | **SUN** | 58% | 0.01312 | +0.1% | ✅ +1.1pp | … |
| 24 déc 2026 | **币安人生** | 58% | 0.5364 | +7.4% | ✅ +8.4pp | … |
| 24 déc 2026 | **BTC** | 58% | 48308.7 | +5.0% | ✅ +6.0pp | … |
| 24 déc 2026 | **ENS** | 58% | 2.94 | -1.7% | ❌ -0.7pp | … |
| 24 déc 2026 | **HYPE** | 58% | 68.86 | +2.5% | ✅ +3.5pp | … |
| 24 déc 2026 | **LUNC** | 58% | 3.658e-05 | -7.8% | ❌ -6.8pp | … |
| 24 déc 2026 | **NEXO** | 58% | 0.517 | -3.1% | ❌ -2.1pp | … |
| 24 déc 2026 | **SUI** | 58% | 0.5762 | -2.4% | ❌ -1.4pp | … |
| 24 déc 2026 | **XLM** | 58% | 0.118 | -8.1% | ❌ -7.1pp | … |
| 24 déc 2026 | **AVAX** | 58% | 5.946 | -5.8% | ❌ -4.8pp | … |
| 24 déc 2026 | **DOGE** | 58% | 0.05011 | -5.4% | ❌ -4.4pp | … |

**140 prédictions en attente de résultat (< 7 jours).**

---

## 🚀 Les leaders du moment (2e liste, indépendante du score)

*Règle : perf 30 j dans le top 10 % de l'univers **et** à moins de 5 % de son plus haut 90 j. Le score principal est prudent et évite les tokens qui explosent ; cette liste fait l'inverse. Hors altseason, c'est un pari « loterie » : la plupart retombent, quelques-uns explosent. Le backtest initial (juin→sept. 2026) annonçait 67 % de réussite en altseason ; le suivi réel ci-dessous ne le confirme pas : jugez sur la ligne « En direct ».*

**Suivi réel des leaders (jugés à 14 j) :**

| Régime au moment du signal | Signaux | Ont battu le marché | Sont devenus des top 10 % | Excès moyen | Excès médian |
|---|---|---|---|---|---|
| Tous | 1284 | 49% | 25% (hasard : 10 %) | +4.4 pts | -0.6 pts |
| Altseason (indice 30 j ≥ 60) | 407 | 44% | 19% (hasard : 10 %) | +2.7 pts | -2.5 pts |
| Hors altseason | 867 | 51% | 28% (hasard : 10 %) | +5.3 pts | +0.6 pts |
| Régime inconnu (indice pas encore calculable) | 10 | 30% | 10% (hasard : 10 %) | -5.7 pts | -9.3 pts |
| **En direct** (depuis le 29/09/2026) | 334 | 52% | 32% (hasard : 10 %) | +4.0 pts | +1.1 pts |
| Reconstitués (avant le 29/09/2026) | 950 | 48% | 23% (hasard : 10 %) | +4.6 pts | -1.2 pts |

**Leaders aujourd'hui — 🎲 Leader (spéculatif)** :

| # | Token | Tier | Perf 30 j | Score principal | Exit risk |
|---|-------|------|-----------|-----------------|-----------|
| 1 | **BANANA** | Speculative | +64% | 41.0% | ⚠️ 6 |
| 2 | **BTTC** | Speculative | +29% | 54.7% | ⚠️ 10 |

*Exit risk élevé = surachat / essoufflement possible. Un leader peut perdre 30 % en quelques jours.*

**Écartés aujourd'hui — « 2e vague »** (déjà +100 % ou plus dans les 6 mois avant la hausse actuelle) : SENT, WIN. *Sur 2 ans de données, ces leaders n'ont battu le marché que 43 % du temps à 7 j (32 % à 30 j), contre 50 % / 51 % pour les leaders dans leur 1re hausse.*

---

## 🗓️ Prévision à 30 jours

*Même principe que le score à 7 j, sur 30 j : variables techniques → apprentissage sur ~1000 jours de cours Binance → analyse des erreurs. Chaque jour, le modèle appris et une règle simple (« peu volatil + gros volume ») sont testés sur les 120 derniers jours déjà mesurables ; le meilleur est utilisé (mélange des deux s'ils sont proches). La probabilité affichée découle du **rang** du token : c'est le taux de réussite **réellement observé** pour ce niveau de classement (courbe lissée rang → réussite, ajustée sur les 120 jours de test). Deux tokens voisins dans le classement ont donc des probabilités voisines (≈ 0,1 pt d'écart par rang) : c'est voulu, ce n'est pas une sortie brute du modèle.*

**Méthode du jour : règle simple (peu volatil + gros volume)** — auto-évaluation du 2026-08-04 au 2026-12-01 (120 jours jamais vus) :

| Candidat | Top 20 bat le marché à 30 j | Corrélation de rang |
|---|---|---|
| Modèle appris | 66% | +0.206 |
| Règle simple ✅ | 68% | +0.200 |
| Mélange | 69% | +0.223 |

⚠️ Sur cette période, le token médian a fait **-15.3 %** en 30 j et seuls **32%** des tokens ont fini en hausse : « battre le marché » peut vouloir dire « perdre moins ».

Ce qui compte le plus à 30 j : `vol90` (−), `size` (+), `vol30` (−), `pma200` (+), `r180` (−), `vtrend` (−)

**Suivi réel (jugé à 30 j)** : 1007 prédictions — **66% ont battu le marché**, 7% ont monté, return médian -22.2 %.

| # | Token | Tier | Prob. de battre le marché à 30 j | Score 7 j | Perf 30 j passée |
|---|---|---|---|---|---|
| 1 | **TRX** | Etabli | 70 % | 56.5 % | -3 % |
| 2 | **AVAX** | Etabli | 70 % | 56.6 % | -12 % |
| 3 | **LINK** | Etabli | 70 % | 56.6 % | -15 % |
| 4 | **XRP** | Etabli | 70 % | 56.6 % | -19 % |
| 5 | **ADA** | Etabli | 70 % | 56.5 % | -10 % |
| 6 | **ETH** | Etabli | 70 % | 56.4 % | +0 % |
| 7 | **SUI** | Etabli | 69 % | 56.4 % | -13 % |
| 8 | **HYPE** | Etabli | 69 % | 56.3 % | +10 % |
| 9 | **JST** | Etabli | 69 % | 56.6 % | +4 % |
| 10 | **POL** | Etabli | 69 % | 56.5 % | -23 % |
| 11 | **币安人生** | Etabli | 69 % | 56.4 % | +25 % |
| 12 | **BNB** | Etabli | 69 % | 56.5 % | -14 % |

---

## 📑 Annonces d'ETF crypto (SEC EDGAR)

*Tout ETF crypto américain dépose ses documents à la SEC avant son lancement : dossier S-1/S-3 et ses amendements, puis enregistrement en bourse (8-A12B) quelques jours avant la cotation. ZEC et NEAR ont fortement monté autour de leurs ETF. Étude du 29/09/2026 : après un dépôt de dossier, 75 % des tokens ont battu le marché à 7 et 14 j ; avant un 8-A12B, la hausse était souvent déjà faite (+33 pts sur les 14 j précédents). Petit échantillon : suivi réel ci-dessous.*

*« En direct » = dépôts publiés depuis le début du suivi (29/09/2026) ; « reconstitué » = dépôts antérieurs retrouvés après coup dans l'historique de la SEC. Seuls les cas en direct comptent pour juger l'idée.*

*Les pourcentages indiquent entre parenthèses le nombre de cas réellement mesurés à cet horizon (un dépôt récent n'est pas encore mesurable à 14 j).*

| Type de dépôt | Suivi | Événements | Battent le marché à 7 j | Excès médian 7 j | Battent le marché à 14 j | Excès médian 14 j |
|---|---|---|---|---|---|---|
| Dossier / amendement (S-1, S-3) | **En direct** | 5 | 40% (2/5) | -0.8 pts | 75% (3/4) | +8.6 pts |
| Dossier / amendement (S-1, S-3) | Reconstitué | 34 | 76% (26/34) | +3.7 pts | 81% (26/32) | +5.3 pts |
| Enregistrement en bourse (8-A12B) | **En direct** | 2 | 100% (2/2) | +8.7 pts | 50% (1/2) | +8.0 pts |
| Enregistrement en bourse (8-A12B) | Reconstitué | 9 | 56% (5/9) | +2.2 pts | 67% (6/9) | +2.7 pts |

**Dépôts des 30 derniers jours :**

| Date | Token | Dépôt | Fonds | Depuis le dépôt (vs marché) |
|---|---|---|---|---|
| 2026-12-23 | **ZEC** | S-1/A | Winklevoss Zcash ETF  (WINK) | +48% (+46 pts) |

**Tokens avec un ETF en préparation ou en lancement :** ZEC (📝 S-1/A le 2026-12-23), INJ (🟢 8-A12B le 2026-11-03)

---

## Mon classement distingue-t-il les gagnants des perdants ?

*Mesuré sur **tout l'univers**, à 7 jours. Q1 = les 20 % de tokens les mieux notés du jour, Q5 = les 20 % les moins bien notés. Si le classement fonctionne, Q1 bat le marché plus souvent que Q5.*

| Modèle | Jours | Corrélation de rang | Top 20 bat le marché | Q1 | Q2 | Q3 | Q4 | Q5 |
|--------|-------|---------------------|----------------------|----|----|----|----|----|
| Ancienne formule | 135 | +0.002 | 50% | 50% | 50% | 51% | 50% | 48% |
| Modèle appris | 87 | +0.064 | 56% | 53% | 50% | 52% | 50% | 44% |

*(Pourcentages Q1…Q5 = part des tokens du groupe qui ont battu la médiane du marché. Hasard = 50 %.)*

---

## Comment j'évolue et comment je m'adapte

### Évolution du régime de marché

| Date | Régime | Indice altseason 30 j | BTC 30 j | Top tokens |
|------|--------|-----------------------|----------|-----------|
| 29 nov 2026 | 🟡 Neutre | 37 | -22.0% | JST, SUN, TRX |
| 30 nov 2026 | 🟡 Neutre | 43 | -24.9% | JST, TRX, NEXO |
| 2 déc 2026 | 🟡 Neutre | 48 | -22.8% | TRX, BTC, SUN |
| 3 déc 2026 | 🟡 Neutre | 48 | -27.5% | XLM, TRX, SOL |
| 4 déc 2026 | 🌤️ Altseason modérée | 70 | -35.5% | BTC, TRX, JST |
| 5 déc 2026 | 🌤️ Altseason modérée | 73 | -45.5% | ETH, JST, BTC |
| 6 déc 2026 | 🌤️ Altseason modérée | 68 | -38.7% | JST, BTC, POL |
| 7 déc 2026 | 🌤️ Altseason modérée | 66 | -37.2% | JST, BTC, POL |
| 8 déc 2026 | 🌤️ Altseason modérée | 72 | -37.3% | JST, POL, BTC |
| 9 déc 2026 | 🟡 Neutre | 58 | -33.4% | JST, TRX, POL |
| 10 déc 2026 | 🌤️ Altseason modérée | 63 | -36.9% | JST, TRX, LINK |
| 12 déc 2026 | 🌤️ Altseason modérée | 72 | -34.2% | JST, SUN, TRX |
| 13 déc 2026 | 🟡 Neutre | 51 | -30.7% | POL, JST, SUN |
| 15 déc 2026 | 🌤️ Altseason modérée | 73 | -30.3% | LINK, ADA, JST |
| 16 déc 2026 | 🌱 Altseason en formation | 78 | -30.6% | JST, TRX, HYPE |
| 17 déc 2026 | 🌱 Altseason en formation | 77 | -28.6% | TRX, XRP, JST |
| 18 déc 2026 | 🌱 Altseason en formation | 80 | -30.4% | JST, TRX, SUN |
| 19 déc 2026 | 🌱 Altseason en formation | 80 | -25.2% | JST, TRX, SUN |
| 20 déc 2026 | 🌱 Altseason en formation | 83 | -22.0% | TRX, JST, HYPE |
| 21 déc 2026 | 🌱 Altseason en formation | 80 | -25.1% | XRP, JST, TRX |
| 22 déc 2026 | 🌱 Altseason en formation | 75 | -25.5% | JST, XRP, ADA |
| 23 déc 2026 | 🌤️ Altseason modérée | 73 | -24.6% | JST, TRX, XRP |
| 24 déc 2026 | 🌤️ Altseason modérée | 72 | -19.6% | JST, XRP, ADA |
| 25 déc 2026 | 🟠 Saison Bitcoin | 70 | -16.9% | JST, TRX, 币安人生 |
| 26 déc 2026 | 🟠 Saison Bitcoin | 66 | -18.3% | ADA, JST, TRX |
| 27 déc 2026 | 🌤️ Altseason modérée | 63 | -17.0% | JST, TRX, ADA |
| 28 déc 2026 | 🟠 Saison Bitcoin | 57 | -18.2% | LINK, JST, 币安人生 |
| 29 déc 2026 | 🌤️ Altseason modérée | 67 | -19.8% | ETH, XRP, ADA |
| 30 déc 2026 | 🌤️ Altseason modérée | 64 | -15.9% | XRP, JST, AVAX |
| 31 déc 2026 | 🟠 Saison Bitcoin | 52 | -12.8% | JST, AVAX, SHIB |

*Avant le 26/09/2026, le régime était déduit de la bull_prob de BTC (ancienne formule).*

### Évolution des patterns clés

**`bear_flag`** (baissier) : 85.1% (17 août 2026) → 53.2% (31 déc 2026) — -31.9% 📉
**`rsi_bullish_divergence`** (haussier) : 36.6% (17 août 2026) → 30.3% (31 déc 2026) — -6.3% 📉
**`downtrend`** (baissier) : 69.3% (17 août 2026) → 65.1% (31 déc 2026) — -4.2% 📉
**`squeeze_breakout`** (haussier) : 23.8% (17 août 2026) → 42.9% (31 déc 2026) — +19.1% 📈
**`rsi_bearish_divergence`** (baissier) : 75.4% (17 août 2026) → 57.2% (31 déc 2026) — -18.2% 📉

### Ce que ça signifie

- Les signaux baissiers **perdent en précision** : le marché sort progressivement du régime baissier.
- Les signaux haussiers **reculent** : dans ce marché, les patterns d'achat ne fonctionnent pas encore.

---

## Le score composite est-il utile ?

J'ai analysé **74029 paires (date, token)** pour mesurer si mon score composite prédit les returns à 14j.

| Sous-score | Corrélation avec return 14j |
|------------|---------------------------|
| solidity | 0.0055 |
| momentum | 0.0404 |
| risk | 0.0077 |
| antiscam | 0.0000 |
| signal | 0.0000 |

**Verdict : corrélations toutes proches de zéro. Le score composite ne prédit PAS les returns.**
C'est pourquoi le score principal vient désormais d'un modèle appris (voir plus haut).

---

## Aujourd'hui — 31 déc 2026

**Régime :** 🟠 Saison Bitcoin (indice altseason 30 j : 52.0)

**Top 12 du jour** — score = probabilité de battre la médiane du marché sur 7 j (modèle : `ml_blend`) :

| Token | Tier | Score | vs BTC | Exit risk | Catalyseurs |
|-------|------|-------|--------|-----------|-------------|
| **JST** | Etabli | 56.6% | +0.4pp | 0 |  |
| **AVAX** | Etabli | 56.6% | +0.4pp | 0 |  |
| **SHIB** | Etabli | 56.6% | +0.4pp | 0 |  |
| **LINK** | Etabli | 56.6% | +0.4pp | 0 |  |
| **XRP** | Etabli | 56.6% | +0.4pp | 0 |  |
| **CAKE** | Etabli | 56.5% | +0.3pp | 2 |  |
| **ADA** | Etabli | 56.5% | +0.3pp | 0 |  |
| **TRX** | Etabli | 56.5% | +0.3pp | 2 |  |
| **BNB** | Etabli | 56.5% | +0.3pp | 0 |  |
| **POL** | Etabli | 56.5% | +0.3pp | 0 |  |
| **ETH** | Etabli | 56.4% | +0.2pp | 0 |  |
| **币安人生** | Etabli | 56.4% | +0.2pp | 0 |  |

*Colonne Catalyseurs vide : normal, ce n'est pas une panne — 31 tokens ont un catalyseur aujourd'hui, mais le modèle a appris que ces tokens font plutôt moins bien ensuite (`catalyst_score` joue contre), ils sont donc rarement dans le top. Sources actives : tendances CoinGecko et pics de volume. Sources inactives : agenda d'événements CoinMarketCal (nécessite une clé gratuite, non configurée) et activité GitHub (désactivée par le mode `--no-cg-detail` du pipeline) — `catalyst_score` mesure donc en pratique « tendance + pic de volume ».*
