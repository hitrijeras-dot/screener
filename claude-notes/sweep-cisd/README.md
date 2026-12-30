# Sweep CISD (29. 12. 2026)

Juretov setup: zaprta **1h sveča vzame vrh/dno prejšnje 1h sveče in zapre nazaj noter** (sweep), nato na nižjem okviru (5m/15m/1m) čaka **CISD** in vstopi z limitom na povratek.

## Pravila (enaka v aplikaciji `sweep-cisd/` med `/*SC-CORE*/` in `/*SC-CORE-END*/` in v TV indikatorju `sweep_cisd.pine`)
- SHORT: P zelena, C rdeča, C.high > P.high, C.close med P.open in P.close (in nad P.low). LONG zrcalno.
- Ekstrem = najvišji (najnižji) high (low) nižjega okvira v sveči C.
- CISD = odpiralna cena zadnjega vala v smeri sweepa (zadnja sveča v smeri na/pred ekstremom, nazaj dokler so prejšnje iste barve).
- Potrjen, ko sveča nižjega okvira zapre čez CISD (short: pod).
- Stop = ekstrem ± 0,1 %. Cilj = odpiralna cena P. Limit velja 2 uri po zaprtju C.
- Statusi v aplikaciji: čaka CISD, CISD potrjen – čaka limit, limit zadet – v trejdu, cilj dosežen, stop, cilj brez povratka, poteklo, neveljavno.

## Backtest (29. 12. 2026, 30 dni, top 40 Bybit perpov, 5m, tveganje 50 $ na 10.000 $)
- Vsi setupi: 1619 trejdov, 46,8 % zadetih, −10.683 $. R ≥ 1: −3.173 $. R ≥ 1,5: −1.051 $. R ≥ 3: +22 $.
- Brez provizij je R ≥ 1,5 s stopom ≥ 0,3 % +1.539 $ – provizije (ozki stopi = velike pozicije) pojejo rob.
- Zaključek: sam po sebi ni dovolj; naslednji koraki – filter višjega okvira, sweep pomembnih nivojev, min. stop 0,4–0,5 %, cilj 2R.

## Aplikacija `sweep-cisd/`
- Samostojna PWA, barve kot Juretove TV sveče (ozadje #b8b8b8, gor #00fff6, dol bela, črni robovi). 30. 12. 2026: moderen videz (kartice, Inter, statistika na vrhu, segmentni filtri, krog do zaprtja 1h) in okvir 1h na grafu (na 1h se nivoji vzamejo iz 5m).
- Seznam (smer, status, R, RSI 1h ob zaprtju C, RSI 5m zdaj), graf (Lightweight Charts 4.1.3, lokalno) z likvidnostjo, sweepom, CISD, ciljem, stopom + RSI panel, kartica z načrtom.
- Samodejni sken 20 s po zaprtju vsake HTF sveče in vsakih 5 min.
- 30. 12. 2026: izbira Sweep 1h ali 4h. Pri 4h se CISD išče na 15m (pri 1h na 5m), limit velja 2 HTF sveči (8 h), RSI 4h/15m, graf tudi 4h. TV indikator: višji okvir = 240 v nastavitvah.
- 30. 12. 2026: privzeti prikaz **Sveže** = sweep iz zadnje zaprte HTF sveče, status čaka CISD ali CISD potrjen (limit še ni zadet); kartica kaže starost (pred X min) in oddaljenost cene do limita. CISD se šteje samo na **zaprti** sveči nižjega okvira (odprta sveča se odreže pred `setup`, jedro ostane enako). Zvonček 🔔 = zvok + obvestilo brskalnika za nov svež sweep ali wait→conf (deluje, ko je aplikacija odprta). Odprt graf se osveži vsako minuto brez premika pogleda.

## Backtest 2 (30. 12. 2026, 60 dni, top 40 perpov, 324 kombinacij, tveganje 50 $, provizije)
- 1h brez filtrov: 3360 trejdov, −21.613 $. 4h brez filtrov: 840 trejdov, −5.803 $.
- **Najboljše in stabilno (obe polovici na plusu): 4h sweep + trend (1D EMA20) + nivo 4 sveče (P vrh/dno = najvišji/najnižji zadnjih 4 4h sveč) + min stop 0,5 % + R ≥ 1 + stop nad wickom 5m** → 125 trejdov, +1.160 $, PF 1,28, DD 755 $, win 38 %. Soseščina (nivo 4–6, min stop 0,4–0,5 %) tudi na plusu.
- Stop: wick 5m (zadnji vrh med sweepom in CISD) ≈ wick sweepa (+1.081 $); wick 15m slabše (+449 $).
- 1h: najboljše (trend 4h EMA50, nivo 12, min stop 0,5 %, R ≥ 1,5, wick 5m) +792 $, a druga polovica minus → ni stabilno.
- Opozorilo: veliko kombinacij = nevarnost prilagajanja; december je bil skoraj ravna črta.

## Filtri v aplikaciji in indikatorju (privzeto po backtestu)
- Trend (1h → 4h EMA50, 4h → 1D EMA20, zadnja zaprta sveča), Nivo N sveč (privzeto 4), Min stop 0,5 %, Min R 1, Stop nad: wick sweepa / wick 5m / wick 15m (privzeto 5m). V indikatorju: "Wick zadnjega vrha (graf)" = wick na okviru grafa.
- Aplikacija za vsak sweep izračuna vse tri stope (vrstice z `mode`), filter izbere eno.
- 30. 12. 2026: filter RSI (OB/OS 65/35 ali 70/30 v smeri trejda, RSI višjega okvira ob zaprtju sweep sveče) in razvrščanje (Najnovejše, R, RSI = najbolj raztegnjen v smeri trejda, Do limita). Samo v aplikaciji (izven SC-CORE). Backtest: 4h + nivo 4 + min stop 0,5 + R≥1 + wick 5m BREZ trenda, z RSI 70/30 → 34 trejdov, +694 $, PF 1,6 (obe polovici +). S trendom skupaj skoraj ni trejdov (4 pri 65/35). 1h: RSI ne pomaga.
- 30. 12. 2026 (Juretova želja): na seznamu ni več R in stopa, filtri Min R / Min stop / Stop nad odstranjeni (ne filtrirajo več; stop je vedno wick 5m, R in stop ostaneta samo v grafu in kartici "Načrt trejda"). RSI filter samo 30/70. Backtest brez R/min stop: 4h + RSI 30/70 brez trenda + nivo 4 → 44 trejdov, +645 $, PF 1,48 (obe polovici +); 4h + trend + nivo 4 → 192 trejdov, +419 $, PF 1,07.
- 30. 12. 2026: Jure: aplikacija je za hitro iskanje kovancev, ne za rezultate → privzeto brez filtrov (trend Vse, nivo vsak, RSI Vse, prikaz Sveže); povzetek backtesta skrit v zložljivem okencu.
