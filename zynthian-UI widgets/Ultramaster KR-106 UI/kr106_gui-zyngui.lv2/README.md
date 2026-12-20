# Ultramaster KR-106 UI v0.6.9.1 Recovery TEST - solo widget

Interfaccia grafica Zynthian Tomita per il sintetizzatore KR-106 originale
**gia installato**. Il bundle contiene solo il widget Python e i metadati UI.
Non installa il DSP e non modifica preset, snapshot, pagine native o `dsp.ttl`.

## MIDI Learn (come nella UI universale Calf Monosynth)

- Il pulsante **LEARN** nella barra superiore segue il ciclo:
  LEARN (inattivo) -> LEARN CHAIN -> LEARN GLOBAL -> LEARN (annulla).
- In CHAIN o GLOBAL, toccare il parametro oppure ruotare il suo encoder
  hardware per selezionarlo. Durante la selezione il valore audio non cambia.
- Il parametro in attesa mostra **LEARN?** in verde. Muovere quindi il knob,
  fader o pad MIDI CC esterno da associare. A binding acquisito, la GUI
  torna automaticamente allo stato LEARN (inattivo).
- Per interrompere un'operazione non conclusa, ripremere LEARN fino allo stato
  inattivo, oppure premere Z per tornare alla vista standard.
- **UNLEARN** -> **SELECT CC** -> **UNLEARN ALL** -> UNLEARN (annulla).
  In SELECT CC, toccare il parametro o ruotare il relativo encoder per
  cancellare esclusivamente quel collegamento MIDI.
- In UNLEARN ALL compare una conferma grafica CANCEL / CONFIRM: l'azione
  elimina soltanto i binding dei parametri del KR-106 corrente (anche quelli
  non visibili nel pannello), non quelli di altre chain o altri plugin.
- I CC gia assegnati mostrano in verde **CC NN** dopo la prima interazione
  con la UI (touch, encoder o frecce). L'indicazione permane nei cambi pagina
  e viene aggiornata dopo un MIDI Learn. Se lo stesso
  parametro ha piu binding appare **CC NN+**. Durante l'acquisizione appare
  temporaneamente **LEARN?**.
- Per evitare il problema di caricamento della v0.6.9, i CC sono letti
  gradualmente *solo dopo un'azione dell'utente*, non durante l'avvio.
- LEARN e UNLEARN usano direttamente le API MIDI del sistema Zynthian.

## Grafica

- L'intestazione visualizza solo **KR-106**, senza ULTRAMASTER.
- **LEARN**, **UNLEARN** (grigio chiaro) e **Z** sono nella barra superiore.
- **GUI 0.6.9.1** e' visibile in basso nella colonna PLAY di SET.
- PORTAMENTO: encoder E1 RATE, E2 OFFSET, E3 MODE (come v0.6.7).

## Funzioni conservate

- Su/Giu': pressione breve tra i gruppi, passando alla pagina successiva/precedente
  dopo l'ultimo/primo gruppo (senza ricominciare); pressione Bold tra le pagine
  (la navigazione short/bold standard di Zynthian, senza doppio tap).
  NAV MODE non appare.
- OSC MODEL (p55) nascosto; parametro del DSP non modificato.
- OVERSAMP solo 2x e 4x (p46 valori 2 e 4), nessuna patch LV2.
- ARP QUANTIZE e arpeggiatore originale, senza RND sperimentale.
- Switch multiposizione con tap ciclico e trascinamento.
- Z apre la vista nativa Zynthian quando necessario.

## Installazione

Solo widget da collocare in:
`/zynthian/zynthian-plugins/lv2-widgets/kr106_gui-zyngui.lv2`

Eseguire un backup del widget precedente prima di sostituirlo, quindi
riavviare l'interfaccia Zynthian. Il motore audio KR-106 deve gia esserci.

**Stato:** base v0.6.8.1 verificata sul Raspberry; la v0.6.9.1 e'
una correzione candidata. I CC verdi e UNLEARN ALL richiedono ancora
collaudo sul Raspberry.


### v0.6.8.1 recovery
All'avvio il widget non interroga piu' le associazioni MIDI CC dell'host. La scritta verde LEARN? viene mostrata sul parametro selezionato. Il motore DSP rimane invariato.

### v0.6.9 CC persistenti e UNLEARN ALL
La scansione delle associazioni MIDI non viene effettuata durante il disegno
della pagina, ma per singolo parametro a UI gia' avviata. La cancellazione
globale richiede conferma ed e' limitata al processore KR-106 in uso.

## Stabilita e recupero dopo v0.6.9

La v0.6.9 avviava letture automatiche dei CC all'apertura della GUI.
Questa revisione usa la stessa apertura prudente della v0.6.8.1 funzionante:
**nessuna lettura CC durante l'avvio.** Le etichette verdi vengono
popolate dopo la prima interazione (touch, encoder o frecce) con il widget,
e aggiornate quando si effettua LEARN o si cambia pagina.

Installazione manuale: usare SFTP/WinSCP, non bisogna eseguire script.
1. Rinominare la cartella precedente
   /zynthian/zynthian-plugins/lv2-widgets/kr106_gui-zyngui.lv2
   per conservarla come backup. Non aggiungere .lv2 al nome del backup.
2. Estrarre questo archivio sul PC. Copiare direttamente la cartella
   `kr106_gui-zyngui.lv2` dentro `/zynthian/zynthian-plugins/lv2-widgets/`.
3. Verificare che il file sia in
   `/zynthian/zynthian-plugins/lv2-widgets/kr106_gui-zyngui.lv2/manifest.ttl`
   e NON in `kr106_gui-zyngui.lv2/kr106_gui-zyngui.lv2/manifest.ttl`.
4. Riavviare la UI Zynthian da Webconf.

Se la UI manca ancora, ripristinare il backup v0.6.8.1 e controllare
la configurazione dei widget / il log dell'interfaccia.
