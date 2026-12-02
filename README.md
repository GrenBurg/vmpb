# VMPB — Vroegmiddeleeuwse platbodems

Twee losse webpagina's (geen server of build nodig) over platbodems in Noordwest-Europa, van de Romeinse tijd tot het einde van de vroege middeleeuwen, en een kano die op hun bouwwijze is geïnspireerd.

| Pagina | Inhoud |
|---|---|
| [`schepen.html`](schepen.html) | **Scheepsvondsten op schaal.** 53 vondsten op schaal 1:100 met zij-, boven- en spantaanzicht, geschatte maten, datering, kimconstructie, meest waarschijnlijke voortstuwing (met vondsten van masten, peddels en riemen) en bronvermelding per schip. Plus een stamboom van de kimontwikkeling. |
| [`kano.html`](kano.html) | **Platbodem ontwerper.** Twee standen: *Kano* (3,5–6 m) en *Schip* (5–16 m), elk met eigen schuifbereiken. Schuiven voor lengte, breedte, holte, kimhoek, heves en lijnvoering. Live lijnenplan, hydrostatica, vaareigenschappen, in de kanostand een vergelijking met een Wenonah Spirit II, en een uitslag van vlak en zijden. Materiaal: multiplex (watervast of okoumé) of eiken planken, in gangbare handelsdiktes. |
| [`index.html`](index.html) | Startpagina. |

Openen: dubbelklik het bestand, of zet GitHub Pages aan (Settings → Pages → branch `main`, map `/`).

## Scheepsoverzicht

- **Groepen:** Romeins-Keltische en Gallo-Romeinse prammen, opgeboeide boomstamboten, vroegmiddeleeuwse aken, Utrecht-type, Noordse kielschepen en vergelijkingsmateriaal.
- **Kim:** de stamboom volgt de lijn van gespleten boomstamboot → L-vormige kimbalk uit een kwart stam → kimplank met verdikking (naar Vlierman 1996, fig. 73).
- **Schaal:** alle tekeningen staan op 1:100 bij 96 dpi.
- **Status:** de doorsneden zijn constructieve schetsen, geen opmetingen. De Utrecht 6 is een *plausibele reconstructie*.
- **Afdichting en bevestiging:** "Zo zat het vast" is voorlopig uit de pagina gehaald.

## Kano-ontwerper: methode

**Romp.** Een plat vlak met een kimkromme `C(t)` en een rechte, naar buiten hellende zijplank tot de boord `D(s)`. Voor en achter loopt de heve als cirkelboog op tot het boord. Er zijn geen stevens: vroegmiddeleeuwse aken eindigen in een heve.

**Kimhoek.** Standaard is de kimhoek over de hele lengte constant. Dat past bij een kimplank met een vast gehakt randprofiel; de zijde wordt dan een zuivere kegel, zonder wringing en met minder boog in de uitslag. Als alternatief kan de zijde naar de uiteinden steiler worden. De bronnen (Vleuten 2, Van der Tuuk 2011, Vlierman 1996) geven geen hoeken op meerdere plekken in de lengte; de keuze is dus een interpretatie.

**Kloppende uitslag.** De zijplank is een ontwikkelbaar oppervlak. Voor elk punt op de kim wordt de exacte lineaal (ruling) gezocht met de voorwaarde

```
(D(s) − C(t)) · (C′(t) × D′(s)) = 0
```

Dat is de voorwaarde dat de raakvlakken langs de lijn samenvallen (zie McNeel, *DevSrf*; arXiv 2003.00792). Daarna wordt de strook driehoek voor driehoek plat gelegd. Zo blijven alle randlengtes behouden.

**Controle.** 3D- en 2D-randlengtes komen overeen tot ~1e-15. De afwijking buiten het vlak tussen de linealen wordt per zone getoond (meestal ±0,1–1 mm). Uitvoer:
- DXF R12 in mm, met lagen `VLAK` en `ZIJPLANK`;
- CSV met maten per 25 cm.

**Buigen.** De kleinste buigstraal van het vlak in de heves wordt vergeleken met de minimale straal per plaatdikte en draadrichting. Bron: tabel van STRUCTAply.

| Dikte | Langs de draad | Dwars op de draad |
|---|---|---|
| 4,5 mm | 1,1 m | 0,6 m |
| 9 mm | 2,3 m | 1,3 m |

**Hydrostatica.**
- Diepgang door bisectie op het deplacement.
- KB, BM = I_T/V, een geschatte KG en daarmee GM.
- Nat oppervlak uit de mesh onder de waterlijn.
- Cb, Cp, Cwp en L/B.
- Rompsnelheid ≈ 0,4·√(g·LWL).

**Plaatgebruik.** Het aantal platen houdt rekening met schuine lassen van 1:8.

**Eiken planken.** Gewicht met ±700 kg/m³ (luchtdroog). Diktes 27, 32, 40, 52, 65 en 80 mm. De uitslag is die van de hele huid; de verdeling in planken en gangen maak je zelf. Buigen van het vlak in de heve, uitgedrukt in straal/dikte:
- ≥ 30 × de dikte: koud te buigen. Vuistregel: zonder stomen 20–30 × de dikte, omdat de buitenvezels maar 2–3 % rekken (G. Wengert, *The Wood Doctor's Rx*, via WOODWEB, "Rx For Bending Wood");
- 20–30 × de dikte: koud riskant, stomen. Boven ongeveer 20 × de dikte is ook gestoomd geen einddruk nodig (FDMC, "Bending basics");
- < 20 × de dikte: stomen met trekband en eindblokken.

Voor multiplex dikker dan 12 mm geeft de STRUCTAply-tabel geen waarde; de tool meldt dat in plaats van een getal te verzinnen.

**Schaal.** In de scheepsstand worden de maattabellen per 50 cm gegeven en is het aantal regellijnen evenredig met de lengte.

## Bronnen

- E. Norde, ‘Verstening en verscheping; het ontstaan van het Zwammerdammer type’, in: R. Oosting & J. van den Akker (red.), *Rivierscheepvaart* (2006), 39–58.
- R. Bockius, ‘Antike Prahme und ihre Rolle innerhalb der Binnenschiffahrt der gallisch-germanischen Provinzen’, idem, 6–24.
- A. van Holk, ‘Een Romeinse aak bij Vleuten-De Meern’, idem, 25–38; J. Bazelmans, ‘Het schip van Vleuten: een vreemde eend in de bijt’, idem, 3–5.
- Woerden-Kerkplein (RAP 910), hfst. 18: ‘De “Woerden 7”: een Romeinse platbodem’.
- W. Brouwers, E. Jansma & M. Manders, ‘Middeleeuwse scheepsresten in Nederland. De vroege middeleeuwen 500–1050’, *Archeobrief* 2015-3, 6–21.
- M. Manders & R. Hoegen, *Waardestelling Vleuten 1*, RAM 198 (RCE 2011).
- M. Manders e.a., *Waardestelling Vleuten 2*, RAM (RCE 2011).
- L. van der Tuuk, ‘Vroegmiddeleeuwse binnenvaartschepen in onze streken’, *Spiegel der Zeilvaart* 2011/1, 47–52.
- L. van der Tuuk, ‘Vroegmiddeleeuwse kielschepen 2’, *Spiegel der Zeilvaart* 35-10 (2011).
- K. Vlierman, *Kleine bootjes en middeleeuws scheepshout met constructiedetails*, Scheepsarcheologie II (Lelystad 1996), 79–169.
- *Leven langs de Limes 4: Zwammerdam* (provincie Zuid-Holland).
- D. Ellmers & R. Pirling, ‘Ein mittelalterliches Schiff’, *Die Heimat* 43 (1972).
- W.B. Waldus & A.B.M. Overmeer, *Scheepsarcheologie in de praktijk in Nederland*, syllabus IFMAF/GIA v1.1 (2014).
- Persoonlijke communicatie met BAAC en Batavialand (2020–2023).
- Referentiekano: Wenonah Spirit II, fabrieksopgave.
