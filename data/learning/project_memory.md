# Mémoire du Projet Crypto Screening
*Dernière mise à jour : 21 déc 2026*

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

### Régime de marché : 🌱 Altseason en formation

- **Indice altseason** : 80.0 sur 30 j, 50.5 sur 90 j (= % des 100 plus grosses altcoins qui ont fait mieux que BTC)
- **BTC** : -25.1 % sur 30 j · **Tokens au-dessus de leur MA50** : 7.4 %
- *Échelle : indice 90 j ≥ 75 → 🚀 Altseason ; indice 30 j ≥ 75 → 🌱 Altseason en formation ; indice 30 j ≥ 60 → 🌤️ Altseason modérée ; ≤ 25 → saison Bitcoin.*
- **Le « mode altseason » du classement est abandonné depuis le 11/11/2026.** Il ajoutait du momentum quand l'indice dépassait 60 : en réel, 51 % de réussite quand il était actif contre 68 % sinon. Sur 2,6 ans de cours, un indice élevé a été suivi des PIRES mois pour les altcoins : l'indice sert maintenant de thermomètre, plus à modifier le classement.
- **Thermomètre (941 jours de cours) : Contexte défavorable aux altcoins.** Indice altseason à 74 % (tranche 60–75 %). Les 90 jours passés dans cette tranche ont été suivis, sur 30 j, d'une altcoin médiane à -14.6 % (BTC -3.9 %) ; 25 % des altcoins ont battu BTC (moyenne toutes périodes : 31 %).
- **Taux de base à garder en tête :** sur 30 j, l'altcoin médiane fait -7.6 % et BTC +0.1 % ; seules 31 % des altcoins battent BTC (39 % sur 7 j). L'adversaire à battre, c'est BTC, pas « la médiane du marché ».

### Ma méthode aujourd'hui : mélange modèle + règle (`ml_blend`)

- Modèle entraîné sur 84781 observations (215 jours), horizon 7 j ; depuis le 11/11/2026 le classement est le **mélange** du modèle et de la règle simple « grosse cap peu volatile » (plus régulier mois après mois que l'un ou l'autre seul).

**Analyse des erreurs — 126 jours rejoués** (chaque semaine prédite uniquement avec des données antérieures) ; top 20 jugé à 7 j contre trois adversaires :

| Méthode | Bat la médiane du marché | Bat BTC | A monté | Les 20 derniers battent la médiane |
|---|---|---|---|---|
| **Mélange (utilisé)** | 61% | 47% | 37% | 35% |
| Modèle appris seul | 58% | 48% | 37% | 36% |
| Règle simple seule | 63% | 48% | 38% | 40% |
| *Un token pris au hasard* | *50%* | *45%* | *38%* | *50%* |

*Lecture honnête : le classement sait écarter les mauvais tokens (les 20 derniers font nettement moins bien que le hasard), mais son top 20 ne bat pas BTC plus d'une fois sur deux. Il sert à choisir PARMI les altcoins, pas à décider d'en détenir.*

- 117 tokens dérivés exclus du classement (actions/ETF tokenisés, versions wrapped/stakées) — liste dans `model_report.json`
- Ce qui compte le plus en ce moment : `catalyst_score` (−), `vol_30d_ann` (−), `pat_death_cross` (+), `pat_bear_flag` (−), `pat_double_bottom_90d` (+), `rsi_14` (+)

**Signaux haussiers fiables (>50%) :** aucun ❌
  → Meilleur signal haussier actuel : `squeeze_breakout` à 42.7%
**Signaux baissiers fiables (>50%) :** 11 / 11

**Mon top 20 quotidien, jugé à 7 j — toutes méthodes confondues depuis mai (ancienne formule incluse) :** 4351 prédictions mesurées — 38% ont monté, 52% ont battu la médiane du marché (50% = hasard)

**Modèle appris (depuis le 26/09/2026 ; mélangé à la règle simple depuis le 11/11/2026) :** 1591 prédictions mesurées sur 77 jours — 21% ont monté, **55% ont battu la médiane du marché**

### ✅ En conditions réelles, mon classement bat le marché (55% de mon top 20).
Ce classement sert à réfléchir, pas à acheter : même un bon modèle se trompe souvent sur 7 jours.

---

## Ce que j'ai appris sur les patterns

### Signaux baissiers (>50% = le signal prédit correctement la baisse)

| Pattern | Hit rate | Échantillons | Tendance |
|---------|----------|--------------|---------|
| `death_cross` | 73.9% | 1267 | → |
| `double_top_90d` | 68.2% | 5825 | → |
| `downtrend` | 66.9% | 29508 | → |
| `evening_star_4h` | 66.4% | 1456 | → |
| `bearish_engulfing_4h` | 65.7% | 1708 | → |
| `shooting_star_4h` | 61.3% | 488 | → |
| `breakdown_30d` | 57.8% | 521 | 📉 |
| `rsi_bearish_divergence` | 57.4% | 2111 | → |
| `macd_bearish_cross` | 56.9% | 13010 | → |
| `bear_flag` | 54.1% | 719 | → |
| `resistance_test` | 52.9% | 3120 | → |

### Signaux haussiers (>50% = le signal prédit correctement la hausse)

| Pattern | Hit rate | Échantillons | Tendance |
|---------|----------|--------------|---------|
| `squeeze_breakout` | 42.7% | 742 | → |
| `double_bottom_90d` | 41.8% | 2992 | → |
| `uptrend` | 39.3% | 18734 | → |
| `hammer_4h` | 37.4% | 468 | → |
| `support_bounce` | 37.1% | 3608 | → |
| `macd_bullish_cross` | 35.6% | 13446 | → |
| `bull_flag` | 35.6% | 427 | → |
| `bullish_engulfing_4h` | 33.9% | 2060 | → |
| `breakout_30d` | 33.6% | 675 | → |
| `morning_star_4h` | 31.2% | 1379 | → |
| `golden_cross` | 30.7% | 1591 | → |
| `rsi_bullish_divergence` | 27.9% | 5465 | → |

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
| 2026-12 | Modèle appris | 226 | 38% | 54% | -3.1% |

**Modèle appris selon le régime de marché** (indice altseason 30 j le jour de la prédiction ; mode altseason actif à partir de 60) :

| Régime le jour de la prédiction | Jours | Prédictions | Ont battu le marché (7 j) | Return médian (7 j) |
|---|---|---|---|---|
| Mode altseason actif (indice ≥ 60) | 29 | 621 | 51% | -3.8% |
| Mode altseason inactif (indice < 60) | 48 | 970 | 58% | -6.0% |

**Dernières prédictions mesurées :**

| Date | Token | Score | Prix prédit | Return 7 j | vs marché | Return 14 j |
|------|-------|-------|-------------|------------|-----------|-------------|
| 13 déc 2026 | **POL** | 57% | 0.06106 | -3.2% | ❌ -4.5pp | … |
| 13 déc 2026 | **ADA** | 57% | 0.1234 | +7.4% | ✅ +6.1pp | … |
| 13 déc 2026 | **JST** | 57% | 0.154 | +2.3% | ✅ +0.9pp | … |
| 13 déc 2026 | **SUN** | 57% | 0.01319 | -0.9% | ❌ -2.2pp | … |
| 13 déc 2026 | **BNB** | 57% | 449.29 | +0.3% | ❌ -1.0pp | … |
| 13 déc 2026 | **GENIUS** | 57% | 0.261 | -13.0% | ❌ -14.3pp | … |
| 13 déc 2026 | **LINK** | 57% | 7.191 | +10.7% | ✅ +9.4pp | … |
| 13 déc 2026 | **SOL** | 57% | 57.43 | +4.5% | ✅ +3.2pp | … |
| 13 déc 2026 | **DOGE** | 57% | 0.04772 | +4.8% | ✅ +3.5pp | … |
| 13 déc 2026 | **NIGHT** | 57% | 0.03795 | +4.1% | ✅ +2.8pp | … |
| 13 déc 2026 | **TRX** | 57% | 0.2763 | +1.8% | ✅ +0.5pp | … |
| 13 déc 2026 | **币安人生** | 57% | 0.4727 | +3.5% | ✅ +2.2pp | … |
| 13 déc 2026 | **ATOM** | 57% | 0.975 | -0.7% | ❌ -2.0pp | … |
| 13 déc 2026 | **GNO** | 57% | 71.19 | -0.3% | ❌ -1.6pp | … |
| 13 déc 2026 | **NEXO** | 57% | 0.527 | -3.0% | ❌ -4.3pp | … |
| 13 déc 2026 | **GMX** | 57% | 7 | +1.7% | ✅ +0.4pp | … |
| 13 déc 2026 | **ONDO** | 57% | 0.2137 | +2.0% | ✅ +0.7pp | … |
| 13 déc 2026 | **SHIB** | 57% | 3.24e-06 | -0.6% | ❌ -1.9pp | … |
| 13 déc 2026 | **XNO** | 57% | 0.228 | -2.6% | ❌ -3.9pp | … |
| 13 déc 2026 | **XTZ** | 57% | 0.1869 | +0.2% | ❌ -1.1pp | … |

**141 prédictions en attente de résultat (< 7 jours).**

---

## 🚀 Les leaders du moment (2e liste, indépendante du score)

*Règle : perf 30 j dans le top 10 % de l'univers **et** à moins de 5 % de son plus haut 90 j. Le score principal est prudent et évite les tokens qui explosent ; cette liste fait l'inverse. Hors altseason, c'est un pari « loterie » : la plupart retombent, quelques-uns explosent. Le backtest initial (juin→sept. 2026) annonçait 67 % de réussite en altseason ; le suivi réel ci-dessous ne le confirme pas : jugez sur la ligne « En direct ».*

**Suivi réel des leaders (jugés à 14 j) :**

| Régime au moment du signal | Signaux | Ont battu le marché | Sont devenus des top 10 % | Excès moyen | Excès médian |
|---|---|---|---|---|---|
| Tous | 1272 | 49% | 25% (hasard : 10 %) | +4.8 pts | -0.3 pts |
| Altseason (indice 30 j ≥ 60) | 399 | 45% | 20% (hasard : 10 %) | +3.5 pts | -2.3 pts |
| Hors altseason | 863 | 51% | 28% (hasard : 10 %) | +5.5 pts | +0.6 pts |
| Régime inconnu (indice pas encore calculable) | 10 | 30% | 10% (hasard : 10 %) | -5.7 pts | -9.3 pts |
| **En direct** (depuis le 29/09/2026) | 322 | 53% | 33% (hasard : 10 %) | +5.4 pts | +1.6 pts |
| Reconstitués (avant le 29/09/2026) | 950 | 48% | 23% (hasard : 10 %) | +4.6 pts | -1.2 pts |

**Leaders aujourd'hui — 🚀 Leader (altseason)** :

| # | Token | Tier | Perf 30 j | Score principal | Exit risk |
|---|-------|------|-----------|-----------------|-----------|
| 1 | **BTTC** | Speculative | +29% | 56.0% | ⚠️ 6 |

*Exit risk élevé = surachat / essoufflement possible. Un leader peut perdre 30 % en quelques jours.*

**Écartés aujourd'hui — « 2e vague »** (déjà +100 % ou plus dans les 6 mois avant la hausse actuelle) : HOME. *Sur 2 ans de données, ces leaders n'ont battu le marché que 43 % du temps à 7 j (32 % à 30 j), contre 50 % / 51 % pour les leaders dans leur 1re hausse.*

---

## 🗓️ Prévision à 30 jours

*Même principe que le score à 7 j, sur 30 j : variables techniques → apprentissage sur ~1000 jours de cours Binance → analyse des erreurs. Chaque jour, le modèle appris et une règle simple (« peu volatil + gros volume ») sont testés sur les 120 derniers jours déjà mesurables ; le meilleur est utilisé (mélange des deux s'ils sont proches). La probabilité affichée découle du **rang** du token : c'est le taux de réussite **réellement observé** pour ce niveau de classement (courbe lissée rang → réussite, ajustée sur les 120 jours de test). Deux tokens voisins dans le classement ont donc des probabilités voisines (≈ 0,1 pt d'écart par rang) : c'est voulu, ce n'est pas une sortie brute du modèle.*

**Méthode du jour : mélange modèle + règle** — auto-évaluation du 2026-07-25 au 2026-11-21 (120 jours jamais vus) :

| Candidat | Top 20 bat le marché à 30 j | Corrélation de rang |
|---|---|---|
| Modèle appris | 67% | +0.216 |
| Règle simple | 69% | +0.203 |
| Mélange ✅ | 69% | +0.230 |

⚠️ Sur cette période, le token médian a fait **-11.7 %** en 30 j et seuls **36%** des tokens ont fini en hausse : « battre le marché » peut vouloir dire « perdre moins ».

Ce qui compte le plus à 30 j : `vol90` (−), `vol30` (−), `size` (+), `vtrend` (−), `pma200` (+), `r90` (+)

**Suivi réel (jugé à 30 j)** : 827 prédictions — **68% ont battu le marché**, 7% ont monté, return médian -24.4 %.

| # | Token | Tier | Prob. de battre le marché à 30 j | Score 7 j | Perf 30 j passée |
|---|---|---|---|---|---|
| 1 | **TRX** | Etabli | 70 % | 57.8 % | -8 % |
| 2 | **XRP** | Etabli | 70 % | 57.9 % | -19 % |
| 3 | **BNB** | Etabli | 70 % | 57.3 % | -19 % |
| 4 | **SOL** | Etabli | 70 % | 57.7 % | -18 % |
| 5 | **BTC** | Etabli | 69 % | 57.6 % | -25 % |
| 6 | **JST** | Etabli | 69 % | 57.8 % | +11 % |
| 7 | **ETH** | Etabli | 69 % | 57.8 % | -12 % |
| 8 | **HYPE** | Etabli | 69 % | 57.7 % | +8 % |
| 9 | **ADA** | Etabli | 69 % | 57.4 % | -13 % |
| 10 | **DOGE** | Etabli | 69 % | 57.5 % | -14 % |
| 11 | **POL** | Etabli | 69 % | 57.6 % | -27 % |
| 12 | **AVAX** | Etabli | 68 % | 57.2 % | -13 % |

---

## 📑 Annonces d'ETF crypto (SEC EDGAR)

*Tout ETF crypto américain dépose ses documents à la SEC avant son lancement : dossier S-1/S-3 et ses amendements, puis enregistrement en bourse (8-A12B) quelques jours avant la cotation. ZEC et NEAR ont fortement monté autour de leurs ETF. Étude du 29/09/2026 : après un dépôt de dossier, 75 % des tokens ont battu le marché à 7 et 14 j ; avant un 8-A12B, la hausse était souvent déjà faite (+33 pts sur les 14 j précédents). Petit échantillon : suivi réel ci-dessous.*

*« En direct » = dépôts publiés depuis le début du suivi (29/09/2026) ; « reconstitué » = dépôts antérieurs retrouvés après coup dans l'historique de la SEC. Seuls les cas en direct comptent pour juger l'idée.*

*Les pourcentages indiquent entre parenthèses le nombre de cas réellement mesurés à cet horizon (un dépôt récent n'est pas encore mesurable à 14 j).*

| Type de dépôt | Suivi | Événements | Battent le marché à 7 j | Excès médian 7 j | Battent le marché à 14 j | Excès médian 14 j |
|---|---|---|---|---|---|---|
| Dossier / amendement (S-1, S-3) | **En direct** | 4 | 25% (1/4) | -0.9 pts | 75% (3/4) | +8.6 pts |
| Dossier / amendement (S-1, S-3) | Reconstitué | 34 | 76% (26/34) | +3.7 pts | 81% (26/32) | +5.3 pts |
| Enregistrement en bourse (8-A12B) | **En direct** | 2 | 100% (2/2) | +8.7 pts | 50% (1/2) | +8.0 pts |
| Enregistrement en bourse (8-A12B) | Reconstitué | 9 | 56% (5/9) | +2.2 pts | 67% (6/9) | +2.7 pts |

**Tokens avec un ETF en préparation ou en lancement :** INJ (🟢 8-A12B le 2026-11-03), SEI (🟢 8-A12B le 2026-10-28), TAO (📝 S-1/A le 2026-10-23)

---

## Mon classement distingue-t-il les gagnants des perdants ?

*Mesuré sur **tout l'univers**, à 7 jours. Q1 = les 20 % de tokens les mieux notés du jour, Q5 = les 20 % les moins bien notés. Si le classement fonctionne, Q1 bat le marché plus souvent que Q5.*

| Modèle | Jours | Corrélation de rang | Top 20 bat le marché | Q1 | Q2 | Q3 | Q4 | Q5 |
|--------|-------|---------------------|----------------------|----|----|----|----|----|
| Ancienne formule | 135 | +0.002 | 50% | 50% | 50% | 51% | 50% | 48% |
| Modèle appris | 77 | +0.067 | 55% | 53% | 50% | 52% | 50% | 44% |

*(Pourcentages Q1…Q5 = part des tokens du groupe qui ont battu la médiane du marché. Hasard = 50 %.)*

---

## Comment j'évolue et comment je m'adapte

### Évolution du régime de marché

| Date | Régime | Indice altseason 30 j | BTC 30 j | Top tokens |
|------|--------|-----------------------|----------|-----------|
| 19 nov 2026 | 🟠 Bitcoin domine (court terme) | 24 | -23.5% | JST, TRX, BNB |
| 20 nov 2026 | 🟠 Bitcoin domine (court terme) | 18 | -28.7% | JST, TRX, SUN |
| 21 nov 2026 | 🟠 Bitcoin domine (court terme) | 17 | -26.2% | JST, TRX, WLFI |
| 22 nov 2026 | 🟠 Bitcoin domine (court terme) | 22 | -25.3% | JST, GPS, WLFI |
| 23 nov 2026 | 🟡 Neutre | 32 | -23.9% | JST, SUN, NEXO |
| 24 nov 2026 | 🟡 Neutre | 32 | -25.3% | JST, GPS, SUN |
| 25 nov 2026 | 🟡 Neutre | 27 | -25.0% | JST, TRX, SUN |
| 26 nov 2026 | 🟡 Neutre | 32 | -24.8% | JST, TRX, BTC |
| 27 nov 2026 | 🟡 Neutre | 36 | -25.8% | JST, BTC, TRX |
| 28 nov 2026 | 🟡 Neutre | 34 | -25.9% | JST, NEXO, TRX |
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

*Avant le 26/09/2026, le régime était déduit de la bull_prob de BTC (ancienne formule).*

### Évolution des patterns clés

**`bear_flag`** (baissier) : 85.1% (17 août 2026) → 54.1% (21 déc 2026) — -31.0% 📉
**`rsi_bullish_divergence`** (haussier) : 36.6% (17 août 2026) → 27.9% (21 déc 2026) — -8.7% 📉
**`downtrend`** (baissier) : 69.3% (17 août 2026) → 66.9% (21 déc 2026) — -2.4% 📉
**`squeeze_breakout`** (haussier) : 23.8% (17 août 2026) → 42.7% (21 déc 2026) — +18.9% 📈
**`rsi_bearish_divergence`** (baissier) : 75.4% (17 août 2026) → 57.4% (21 déc 2026) — -18.0% 📉

### Ce que ça signifie

- Les signaux baissiers **perdent en précision** : le marché sort progressivement du régime baissier.
- Les signaux haussiers **reculent** : dans ce marché, les patterns d'achat ne fonctionnent pas encore.

---

## Le score composite est-il utile ?

J'ai analysé **70759 paires (date, token)** pour mesurer si mon score composite prédit les returns à 14j.

| Sous-score | Corrélation avec return 14j |
|------------|---------------------------|
| solidity | 0.0092 |
| momentum | 0.0466 |
| risk | 0.0220 |
| antiscam | 0.0000 |
| signal | 0.0000 |

**Verdict : corrélations toutes proches de zéro. Le score composite ne prédit PAS les returns.**
C'est pourquoi le score principal vient désormais d'un modèle appris (voir plus haut).

---

## Aujourd'hui — 21 déc 2026

**Régime :** 🌱 Altseason en formation (indice altseason 30 j : 80.0)

**Top 12 du jour** — score = probabilité de battre la médiane du marché sur 7 j (modèle : `ml_blend`) :

| Token | Tier | Score | vs BTC | Exit risk | Catalyseurs |
|-------|------|-------|--------|-----------|-------------|
| **XRP** | Etabli | 57.9% | +0.3pp | 2 | 🔥 Trending #12 sur CoinGecko |
| **JST** | Etabli | 57.8% | +0.2pp | 2 |  |
| **TRX** | Etabli | 57.8% | +0.2pp | 0 |  |
| **SHIB** | Etabli | 57.8% | +0.2pp | 0 |  |
| **ETH** | Etabli | 57.8% | +0.2pp | 0 |  |
| **币安人生** | Etabli | 57.7% | +0.1pp | 0 |  |
| **SOL** | Etabli | 57.7% | +0.1pp | 0 | 🔥 Trending #11 sur CoinGecko |
| **HYPE** | Etabli | 57.7% | +0.1pp | 2 |  |
| **BTC** | Etabli | 57.6% | +0.0pp | 0 | 🔥 Trending #3 sur CoinGecko |
| **XLM** | Etabli | 57.6% | +0.0pp | 2 |  |
| **SUN** | Mid | 57.6% | +0.0pp | 2 |  |
| **POL** | Etabli | 57.6% | +0.0pp | 0 |  |
