# Ultramaster KR-106 UI v0.6.6 - solo widget

Interfaccia grafica Zynthian Tomita per un sintetizzatore KR-106 gia installato.
Il bundle contiene solo il widget Python e i relativi metadati UI.
Non installa il DSP, non modifica preset, snapshot o dsp.ttl.

## OVERSAMP
Solo 2x e 4x (p46 valori 2 e 4). La posizione OFF e stata rimossa.
Il file DSP e i limiti LV2 del sintetizzatore installato restano invariati.

## Funzioni conservate
- ZYNPRESS fisso, navigazione con tap singolo tra gruppi della pagina,
  doppio tap/Bold press tra pagine.
- NAV MODE assente; OSC MODEL (p55) nascosto.
- ARP QUANTIZE e arpeggiatore originale, senza RND sperimentale.
- Switch multiposizione con tap ciclico e drag.

## Distribuzione
In Webconf il widget si installa tramite una ricetta di catalogo dopo
che la release GitHub sia stata pubblicata e la ricetta resa disponibile.
L'utente non deve eseguire alcun comando da terminale. E necessario che
KR-106 audio sia gia installato su Zynthian.
