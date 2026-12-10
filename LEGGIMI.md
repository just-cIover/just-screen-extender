# Screen Extender

Usa un **iPad o un iPhone come monitor aggiuntivo di Windows**, via Wi-Fi, cavo USB o Tailscale.
Ogni dispositivo ha il suo schermo virtuale (fino a 4 insieme), con tocco, pressione dell'Apple Pencil,
appunti condivisi e scambio di file.

L'app si chiama **Screen Extender**, sul PC e sui dispositivi. L'interfaccia è in **italiano o inglese**:
si sceglie dal menu della lingua con le bandiere (🇮🇹 IT / 🇬🇧 GB) nella finestra del PC o nel menu
dell'app, e vale per il PC e per tutti i dispositivi. Il README in inglese è [README.md](README.md);
questa guida contiene le stesse informazioni più la [guida all'uso](#guida-alluso) completa.

## Funzioni

- **Schermi aggiuntivi veri:** uno schermo virtuale per dispositivo, ricordato da Windows (posizione,
  risoluzione, ridimensionamento). Si accende quando apri l'app e si spegne 15 s dopo che l'hai chiusa,
  e le sue finestre tornano sul monitor principale. Quando dimentichi un dispositivo, anche il suo
  schermo virtuale viene tolto dal driver.
- **Video a bassa latenza:** FFmpeg cattura lo schermo (Desktop Duplication) e lo comprime in H.264
  sulla scheda grafica Intel (Quick Sync), o sul processore (x264) se manca. La qualità automatica
  scende di un livello quando il dispositivo o la rete non reggono.
- **Spingi per spostare:** come il Controllo Universale del Mac, spingi il mouse contro il bordo del
  monitor dalla parte dove si trova l'iPad: il suo schermo si sposta lì e il puntatore ci entra.
  Con più dispositivi collegati tocchi *Qui* su quello giusto.
- **Comandi:** il tocco funziona come su un PC touch (o come un mouse). L'Apple Pencil è una vera
  penna di Windows Ink con pressione e inclinazione, e fuori dai programmi da disegno fa da dito.
  Zoom con due dita solo sul dispositivo, e modalità verticale.
- **Tastiera sui campi di testo:** tocca un campo di testo sullo schermo del dispositivo, con la Pencil
  o con un dito, e si apre la tastiera dell'iPad/iPhone; ogni tasto arriva subito al PC.
- **Appunti e file:** appunti condivisi (testo e immagini) nei due sensi; una cartella condivisa per i
  file, il menu Condividi, e il trascinamento dalle altre app dell'iPad direttamente nei programmi di
  Windows. I caricamenti mostrano una barra con la quantità inviata, e avvisano se si bloccano.
- **Attento alla sospensione:** quando il PC va in sospensione (coperchio chiuso, standby) il programma
  ferma il video e i controlli in sottofondo, e i dispositivi smettono di tenere acceso lo schermo.
  Al risveglio riparte tutto.
- **Password:** inserisci una password dal Portachiavi dell'iPad nel campo selezionato sul PC, senza
  passare dagli appunti.
- **Finestra di controllo sul PC:** PIN di abbinamento, console, temperature di processore, scheda
  grafica e disco (con LibreHardwareMonitor), batteria dei dispositivi, qualità e file condivisi.
- **Connessioni:** Wi-Fi di casa, hotspot dell'iPhone (anche via USB) e Tailscale, con passaggio
  automatico tra gli indirizzi già conosciuti.

## Sicurezza

- Solo HTTPS/WSS (TLS 1.2 o superiore), con un'autorità di certificazione locale creata sul PC
  (`data\certs\`) e limitata agli indirizzi privati e di Tailscale, così non può essere usata per
  falsificare altri siti.
- Ogni dispositivo nuovo si abbina con un PIN di 6 cifre mostrato sul PC, diverso ogni volta, e riceve
  una sua chiave segreta (tenuta nel Portachiavi di iOS; sul PC resta solo la sua impronta). Al massimo
  3 richieste di abbinamento aperte insieme; dopo troppi PIN sbagliati gli abbinamenti si bloccano per
  un po' (10 minuti dopo 20 errori).
- Le regole del firewall (create al primo avvio, `tools\firewall.ps1`) aprono la porta 8770 solo sulle
  reti **private** e ai dispositivi della stessa rete locale, più gli indirizzi dell'hotspot dell'iPhone
  e di Tailscale. Sulle reti pubbliche il PC resta chiuso. Su una rete nuova di casa o di lavoro
  impostala come privata: *Impostazioni → Rete e Internet → Wi-Fi → nome rete → Rete privata*.
- La finestra di controllo risponde solo al PC stesso (porta locale 8769): le pagine web aperte sul PC
  non possono leggerla né comandarla.
- *Apri qui* apre sul PC solo documenti e file multimediali, mai programmi o script, e i file arrivati
  dai dispositivi sono marcati come "scaricati da Internet" (SmartScreen, Office).
- Gli appunti che i gestori di password segnano come privati non vengono mai mandati, e il registro
  non contiene mai il contenuto di appunti o password.

Tutto quello che è personale (certificati, dispositivi abbinati, impostazioni, registro, file
condivisi) sta in `data\`, che non va mai su GitHub.

## Requisiti

- Windows 11 (sviluppato su 11; Windows 10 potrebbe funzionare) con scheda grafica Intel per Quick
  Sync. Senza, usa il processore.
- Python 3.11 o successivo e i pacchetti di `requirements.txt`.
- [FFmpeg](https://ffmpeg.org/) nel PATH: `winget install Gyan.FFmpeg`.
- [Virtual Display Driver](https://github.com/VirtualDrivers/Virtual-Display-Driver): lo scarica e lo
  installa il programma al primo avvio (con winget, incluso in Windows 11).
- Microsoft Edge, usato per la finestra di controllo del PC.
- iPad o iPhone con iOS/iPadOS 17 o successivo: con l'app nativa (installata con AltStore o SideStore)
  oppure con Safari.
- Facoltativi: [LibreHardwareMonitor](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor)
  per le temperature, [Tailscale](https://tailscale.com/) per usarlo fuori casa.

## Installazione

1. Installa Python e FFmpeg, poi apri un terminale nella cartella del programma ed esegui:
   ```
   pip install -r requirements.txt
   ```
   Scarica i quattro pacchetti Python che servono al server del PC (elencati in `requirements.txt`):
   - `aiohttp`: il server web a cui si collegano i dispositivi (pagine, video e tocchi via WebSocket);
   - `cryptography`: crea i certificati del PC per la connessione cifrata HTTPS;
   - `Pillow`: le immagini negli appunti condivisi;
   - `pywin32`: l'accesso a Windows (collegamenti nel menu Start, trascinamento dei file condivisi,
     richiesta dei permessi di amministratore del punto 2).

   pip li aggiunge solo alla tua installazione di Python: nient'altro cambia sul PC e non servono
   permessi di amministratore.
2. Avvia il programma con un doppio clic su `avvio.pyw` (senza console, apre la finestra di controllo)
   o su `Avvia.bat` (con la console). Al primo avvio si configura da solo:
   - aggiunge **Screen Extender** al menu Start e a clic destro → *Invia a*: da lì in poi basta
     cercarlo nello Start. I collegamenti si creano una volta sola (e si sistemano se sposti la
     cartella); cambiare lingua non li tocca;
   - controlla se ci sono il driver degli schermi virtuali e le regole del firewall. Se ne manca uno,
     Windows chiede *"Consentire all'app di apportare modifiche al dispositivo?"*: rispondi **Sì**, e
     il programma installa il driver (con le risoluzioni di `driver\vdd_settings.xml`) e apre la porta
     8770 solo sulle reti private (vedi [Sicurezza](#sicurezza)). Avanzamento ed esito compaiono nella
     console della finestra di controllo; i dettagli vanno in `data\setup.log`.

   **Perché servono i permessi di amministratore.** Il programma gira sempre come utente normale. Solo
   questi due passaggi cambiano Windows per tutti gli utenti, quindi Windows li riserva agli
   amministratori: installare un driver aggiunge al sistema un dispositivo nuovo (gli schermi
   virtuali), e le regole del firewall decidono quali connessioni accetta tutto il PC. Succedono una
   volta sola, con `tools\setup.ps1`, che fa solo la parte che manca; quando ci sono entrambi la
   richiesta non compare più. Se rispondi *No*, il programma parte lo stesso e lo richiede la volta
   dopo (senza driver non ci sono schermi virtuali, senza regole del firewall i dispositivi non si
   collegano). Gli stessi passaggi si possono fare a mano: `driver\Installa driver.bat` e
   `tools\firewall.ps1`, entrambi da amministratore.
3. Sul dispositivo:
   - **App nativa (consigliata):** scarica `ScreenExtender.ipa` dalle [release](../../releases) e
     installala con AltStore o SideStore. Puoi anche compilarla da solo: il workflow di GitHub Actions
     produce un `.ipa` senza firma. Apri l'app, scrivi l'indirizzo mostrato nella finestra del PC e
     inserisci il PIN.
   - **Safari:** apri `https://<indirizzo-del-pc>:8770`, accetta l'avviso la prima volta (o installa
     il certificato del PC dal menu), inserisci il PIN, poi *Condividi → Aggiungi alla schermata Home*.

Script facoltativi da amministratore in `tools\`: `sensori.ps1` (temperature con LibreHardwareMonitor,
protetto da password) e `usb-iphone.ps1` (iPhone via USB mentre il PC resta sul Wi-Fi).

## Usarlo su più reti

Casa, lavoro, l'hotspot del telefono, il Wi-Fi di un amico: ogni PC crea al primo avvio **il suo
certificato principale**. Installalo una volta su ogni dispositivo (menu → File → *Connessione sicura*)
e funziona su tutte le reti:

- Su una rete nuova il PC si accorge del nuovo indirizzo entro 30 s e rifà per quell'indirizzo il
  certificato del server, firmato dallo stesso certificato principale. I dispositivi lo accettano
  senza reinstallare niente.
- Le reti già usate restano nel certificato (fino a 16, togliendo quelle inutilizzate da più tempo),
  quindi passare avanti e indietro tra casa e lavoro non cambia niente.
- Gli indirizzi dell'hotspot dell'iPhone (172.20.10.x, uguali su ogni iPhone) sono inclusi fin
  dall'inizio. L'app nativa cerca il PC anche lì e sugli indirizzi già visti quando quello solito
  non risponde.
- Sono ammessi solo indirizzi privati (10.x, 172.16–31.x, 192.168.x) e Tailscale (100.64.0.0/10):
  il certificato principale è limitato a questi per come è fatto.

La regola del firewall apre la porta solo sulle reti **private**, più l'hotspot dell'iPhone e
Tailscale su qualsiasi rete. Su un Wi-Fi nuovo di casa o di lavoro, segnalo come privato in Windows
(*Impostazioni → Rete e Internet → Wi-Fi → nome rete → Rete privata*). Alcune reti di lavoro o
pubbliche isolano i dispositivi tra loro: lì usa l'hotspot, il cavo USB o Tailscale.

## Struttura del progetto

```
avvio.pyw, Avvia.bat   avviano il server e la finestra di controllo
pc\                    server del PC (Python, aiohttp)
  web\                 app web per Safari
  panel\               finestra di controllo del PC
ios\                   app nativa per iPad/iPhone (Swift, XcodeGen; compilata da GitHub Actions)
driver\                installazione del driver degli schermi virtuali
tools\                 script da amministratore: configurazione al primo avvio, firewall, sensori, USB
data\                  i tuoi dati, creata al primo avvio (mai su GitHub)
```

Il dettaglio di cartelle e file è in [Cartelle](#cartelle).

## Riconoscimenti

- [Virtual Display Driver](https://github.com/VirtualDrivers/Virtual-Display-Driver) per gli schermi virtuali
- [FFmpeg](https://ffmpeg.org/) per la cattura e la compressione del video
- [aiohttp](https://github.com/aio-libs/aiohttp), [cryptography](https://github.com/pyca/cryptography),
  [Pillow](https://github.com/python-pillow/Pillow) e [pywin32](https://github.com/mhammond/pywin32)
- [LibreHardwareMonitor](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor) per le temperature

## Licenza

[MIT](LICENSE)

---

# Guida all'uso

## Uso quotidiano

1. Sul PC apri **Screen Extender** dal menu Start. La prima volta avvia `avvio.pyw` o `Avvia.bat` dalla
   cartella: il programma si aggiunge da solo al menu Start e a clic destro → *Invia a* (una volta sola,
   cambiare lingua non li tocca; se sposti la cartella si sistemano all'avvio) e, se mancano, installa il
   driver degli schermi virtuali e le regole del firewall. Per queste due cose Windows chiede *Consentire
   all'app di apportare modifiche?*: rispondi **Sì**. Servono i permessi di amministratore perché un driver
   e il firewall valgono per tutto il PC; il programma invece gira sempre come utente normale, e la
   richiesta non compare più quando è tutto a posto (dettagli in `data\setup.log`). Poi si apre la finestra di controllo (console a
   sinistra; prestazioni di PC, scheda grafica e dispositivi a destra, riducibili con un clic sul
   titolo; file condivisi). In alto c'è l'indirizzo da aprire sul dispositivo.
2. Sul dispositivo apri in Safari l'indirizzo **https://…:8770**. La prima volta:
   - Safari mostra un avviso di sicurezza: *Mostra dettagli → visita questo sito web*;
   - installa il certificato del PC (menu → File → *Connessione sicura*): poi l'avviso sparisce,
     la connessione è cifrata e funziona il pulsante Condividi. Il certificato vale solo per la
     rete locale: non può essere usato per falsificare altri siti;
   - inserisci il **PIN** di 6 cifre che compare in grande nella finestra del PC.
3. *Condividi → Aggiungi alla schermata Home* per averla a tutto schermo come un'app.
4. Per chiudere tutto chiudi la finestra sul PC: gli schermi virtuali si spengono e le loro
   finestre tornano sul monitor principale.

Per spostare le finestre sull'iPad: trascinale oltre il bordo dello schermo del PC dalla parte
dove si trova lo schermo dell'iPad (*Impostazioni → Sistema → Schermo*).

## Lingua

Italiano o inglese: si sceglie con i pulsanti con la bandiera (🇮🇹 IT / 🇬🇧 GB) in alto nella finestra del
PC, nel menu della pagina web o nel menu dell'app (*Lingua*). La lingua è una sola per tutti: cambiandola
da un punto cambia anche sul PC e sugli altri dispositivi collegati, e viene ricordata (`"lingua"` in
`data\config.json`). La prima volta vale quella di Windows. Un dispositivo nuovo, prima del PIN, usa la
lingua del PC e la può cambiare solo per sé.

## Più dispositivi e chiusura dell'app

- Ogni dispositivo ha il suo schermo virtuale, sempre lo stesso: Windows ricorda per ognuno
  posizione, risoluzione e ridimensionamento.
- Lo schermo di un dispositivo si accende quando apri l'app e si spegne **15 secondi dopo** che
  l'hai chiusa (o che il dispositivo è andato in standby). Le sue finestre passano sul monitor
  principale, **sotto** quelle già aperte, così non coprono quello che stai facendo.
- Gli altri dispositivi continuano a funzionare: al massimo il video si ferma per meno di un secondo.
- Quando abbini un dispositivo **nuovo**, il driver viene riavviato una volta: gli schermi virtuali
  già accesi si spengono per qualche secondo e poi tornano al loro posto.
- Finché un dispositivo è collegato, il PC non va in standby e non spegne gli schermi.
- Quando chiudi la finestra del server, tutte le finestre tornano sul monitor principale.
- Elenco dei dispositivi abbinati: `data\dispositivi.json`. Per dimenticarli tutti, cancellalo.
- Quando dimentichi un dispositivo dalla finestra del PC, anche il suo schermo virtuale viene tolto dal
  driver, così non resta nelle impostazioni dello schermo di Windows. Se era in mezzo, il dispositivo
  sull'ultimo schermo prende il suo posto e mantiene posizione e ridimensionamento. Succede quando
  nessun dispositivo è collegato: gli schermi virtuali si spengono e riaccendono un attimo, una volta.
Per cambiare posizione o risoluzione: *Impostazioni Windows → Sistema → Schermo*
(l'iPad è lo schermo "2", risoluzione consigliata 2048×1536 con ridimensionamento 200%).

## Spostare lo schermo dove si trova il dispositivo

Come con il Controllo Universale del Mac: **spingi il mouse contro il bordo del monitor dalla parte
dove si trova l'iPad** (o l'iPhone), con decisione, per circa mezzo secondo. Se da quella parte non
c'è nessuno schermo, quello del dispositivo si sposta lì, all'altezza in cui hai spinto, e il
puntatore ci entra. Funziona a destra, a sinistra, sopra e sotto.

- Con **un solo** dispositivo collegato lo schermo si sposta subito; sul dispositivo compare
  *Schermo spostato a destra del PC*.
- Con **più** dispositivi collegati compare su ognuno *Schermo a destra del PC?*: tocca **Qui** su
  quello che si trova davvero da quella parte (entro 15 secondi).
- Arrivare al bordo per una barra di scorrimento o per la barra delle applicazioni non basta: serve
  una spinta continua. Contano solo mouse e touchpad del PC, non i tocchi dei dispositivi.
- La posizione nuova viene ricordata. Per spegnere la funzione: `"spinta_bordo": false` in
  `data\config.json`.

## Scambio di file

Tutti i file stanno nella cartella **`downloads`** dell'app (`data\downloads`).
Ogni file è visibile a **tutti** i dispositivi, anche a quelli che si collegheranno dopo.

- **Dal PC:** trascinali nella finestra di Screen Extender (sezione *File condivisi*), oppure
  copiali nella cartella con Esplora file, oppure clic destro → **Invia a** → **Screen Extender**
  (su Windows 11 è sotto *Mostra altre opzioni*). Doppio clic su un file nella finestra lo apre.
- **Dal dispositivo:** menu → **File** → *Aggiungi file*, oppure trascinali nel pannello.
- Quando arriva un file nuovo, i dispositivi collegati ricevono un avviso con *Apri*.
- Nel pannello **File**: tocca un file per l'**anteprima** (con *Chiudi*); l'icona di **condivisione**
  apre il menu di iPadOS (Salva su File, Foto, AirDrop…); *Apri qui* lo apre sul PC su questo schermo.
- I file si tolgono **solo cancellandoli dalla cartella sul PC**: dai dispositivi non si eliminano.

## Apple Pencil

La Pencil è una **penna vera di Windows** (Windows Ink): pressione e inclinazione arrivano ai
programmi. Nel menu, sezione *Apple Pencil*:
- **Automatica** (consigliata): sopra un programma da disegno o scrittura (Paint, OneNote,
  Lavagna, Word, PowerPoint, Acrobat, Krita, un PDF aperto nel browser…) la Pencil scrive; sopra
  tutto il resto fa da **dito**: trascinando scorri le pagine, toccando fai clic. Per aggiungere
  un programma all'elenco scrivi il nome del suo .exe (uno per riga) in `data\programmi-penna.txt`.
- **Penna**: scrive sempre (sul desktop o in una pagina web seleziona e trascina, non disegna).
- **Gomma**: come girare dal lato gomma una penna per PC. Cancella i tratti solo nei programmi
  che gestiscono la gomma (OneNote, Lavagna, Word, Paint, PDF in Edge); altrove non fa niente.
- **Mouse**: la Pencil fa da mouse preciso.

Mentre scrivi con la Pencil, i tocchi del palmo appoggiato vengono ignorati. In Windows la penna
lascia il segno solo nei programmi fatti per l'inchiostro.

## App aperte dallo Start

Se apri lo Start sullo schermo dell'iPad (o su un altro schermo) e lanci un'app, la sua finestra
compare su quello schermo invece che sul monitor principale.

Cosa ci si può fare: firmare o annotare PDF in Edge (*Disegna*), disegnare in Paint, Photoshop o
Krita, scrivere a mano in OneNote o Whiteboard, scrivere a mano nelle caselle di testo (Windows
propone il pannello di scrittura).

**Firmare un PDF:** metti il PDF nella cartella `download` (o trascinalo nella finestra del PC),
poi sull'iPad: menu → **File** → **Apri qui** sul PDF. Si apre in Edge direttamente sullo schermo
dell'iPad: scegli *Disegna*, firma con la Pencil e salva (Ctrl+S o l'icona del dischetto).
*Apri qui* funziona con qualsiasi file: si apre con il programma che Windows usa per quel tipo.
I file che si aprono con Edge usano il profilo separato dell'app, senza account, così non
finiscono tra le schede del tuo Edge.

## Scrittura con la Pencil e barra in alto

- **Inchiostro immediato** (menu → Opzioni): il tratto compare subito sull'iPad e sfuma quando
  arriva quello vero dal PC, così la scrittura sembra senza ritardo. Per il ritardo minimo usa
  anche la qualità **Massima** (60 fps).
- **Sotto la barra** (menu → Opzioni): l'immagine parte sotto ora, batteria e •••, che un'app
  web non può nascondere.

## Dalle altre app dell'iPad

Le app web non possono comparire tra i suggerimenti del menu Condividi (solo le app native).
Si usa un **Comando rapido** (app *Comandi* di Apple): compare in fondo al menu Condividi di
tutte le app. Passaggi nel pannello File → *Inviare dalle altre app dell'iPad*.

## Comandi sull'iPad

- **Tocco** (predefinito): le dita funzionano come su un PC touch (tocco, trascina, scorri, zoom,
  pressione prolungata = clic destro).
- **Mouse**: un dito muove e trascina, tocco con due dita = clic destro, due dita = rotellina.
- Apple Pencil: penna di Windows con pressione (vedi sopra).
- **Tre dita** o il pulsante nell'angolo in alto a destra aprono il menu
  (modalità, statistiche, ricollega, abbina di nuovo).

## Perché non si blocca

- Se il Wi-Fi ha un singhiozzo, la coda viene svuotata e si riparte dal fotogramma completo
  successivo (al massimo 1 s): il ritardo non si accumula.
- Se l'iPad non riceve nulla per 4 s si ricollega da solo; idem quando torni sull'app.
- Se FFmpeg si blocca o si chiude (cambio risoluzione, schermata UAC...) si riavvia da solo in ~1 s.
- Lo schermo dell'iPad resta acceso (Wake Lock + video muto). Per sicurezza metti comunque
  *Impostazioni iPad → Schermo e luminosità → Blocco automatico → Mai* mentre lo usi.

## Impostazioni (`data\config.json`)

| Chiave | Default | Note |
|---|---|---|
| `port` | 8770 | porta del server |
| `quality` | 1 | livello video: 0 Massima (60 fps), 1 Fluida (30 fps), 2 Media (75%), 3 Leggera (50%). Si cambia dal menu dell'iPad, e scende da solo se Safari si chiude per mancanza di memoria |
| `encoder` | auto | `qsv` (Intel Quick Sync, GPU) o `x264` (CPU) |
| `lingua` | quella di Windows | `it` o `en`, per la finestra del PC e tutti i dispositivi. Si cambia con le bandiere |

## Cartelle

```
just-screen-extender\
├─ Avvia.bat        avvio con il terminale aperto (per vedere i messaggi)
├─ avvio.pyw        avvio dal menu Start: server senza terminale + finestra (Edge in modalità app)
├─ LEGGIMI.md
├─ pc\              il programma del PC (va su GitHub)
│  ├─ panel\        finestra di controllo del PC (temi, prestazioni, file)
│  └─ web\          app web per i dispositivi (Safari)
├─ data\            i tuoi dati: MAI su GitHub, non condividerla
│  ├─ certs\        certificati e password dei sensori
│  ├─ downloads\    file condivisi con i dispositivi
│  ├─ ipa\          l'app nativa da installare con AltServer
│  ├─ config.json   impostazioni
│  ├─ dispositivi.json  dispositivi abbinati
│  └─ server.log    registro (senza contenuti di appunti o password)
├─ ios\             codice dell'app nativa per iPad/iPhone (compilata da GitHub Actions)
├─ driver\          installazione del Virtual Display Driver (`Installa driver.bat`)
└─ tools\           script da amministratore: firewall, sensori, iPhone via USB
```

File in `pc\`:

- `server.py` — server web/WebSocket: una sessione per dispositivo (video, tocchi), accende e
  spegne gli schermi virtuali un cambio alla volta.
- `capture.py` — FFmpeg cattura lo schermo virtuale (Desktop Duplication) e lo comprime in H.264
  sulla GPU Intel, a bassa latenza. `qualita.py` — qualità automatica.
- `inject.py` — tocchi, Pencil e tastiera dei dispositivi diventano input di Windows sullo schermo giusto.
- `monitors.py`, `vdd.py` — schermi di Windows e comandi al driver (numero di schermi, risoluzioni).
- `finestre.py` — finestre: Start sullo schermo giusto, app da disegno, spostamenti quando uno schermo si spegne.
- `devices.py`, `certificati.py`, `sicurezza.py` — abbinamento con PIN, certificati, file "da Internet".
- `scambio.py`, `trascina.py`, `invia.py` — file condivisi, trascinamento nei programmi, comando *Invia a*.
- `collegamenti.py` — collegamenti *Screen Extender* nel menu Start e in *Invia a*, creati da soli se mancano.
- `installa.py` — al primo avvio driver e firewall, con il permesso di amministratore (`tools\setup.ps1`).
- `appunti.py` — appunti condivisi. `sensori.py`, `gpu.py` — temperature e scheda grafica.
- `pannello.py` — la finestra di controllo del PC.

Requisiti installati: Python 3.11 + `aiohttp`, FFmpeg (winget `Gyan.FFmpeg`),
Virtual Display Driver (winget `VirtualDrivers.Virtual-Display-Driver`, scaricato e installato dal programma
al primo avvio).

## Problemi

- **L'iPad non si collega**: PC e iPad devono essere sulla stessa rete Wi-Fi; se Windows chiede
  il permesso del firewall per Python, consenti.
- **Scatti periodici**: meglio la rete a 5 GHz e il PC non in modalità risparmio energia.

## App nativa per iPad: file

Menu (☰) → **File condivisi**: i file della cartella `download` del PC.
- Tocca un file per l'**anteprima**; tienilo premuto per *Condividi…*, *Salva in File* oppure
  *Apri sul PC* (si apre sullo schermo dell'iPad).
- **Carica** (in alto a destra): da *Foto e video* o *Da File*, anche più elementi insieme.
- Da un'altra app (File, Safari, Mail…): *Condividi* → **Screen Extender** (o *Apri in…*): il file
  va subito al PC. Se l'icona non compare tra le app suggerite, scorri la fila fino a *Altro*.

## Appunti condivisi

Quello che copi sul PC (testo o immagine) arriva sui dispositivi, e viceversa.
- **App nativa:** tutto in automatico. Quello che copi sul PC è subito negli appunti dell'iPad;
  quello che copi in un'altra app dell'iPad passa al PC quando torni su Screen Extender. iPadOS può
  chiedere *Consentire di incollare?*: per non vederlo più, *Impostazioni → Screen Extender →
  Incolla da altre app → Consenti*. Menu → *Appunti* per spegnerli o inviarli a mano.
- **App web (Safari):** compare l'avviso *Appunti dal PC* con il pulsante **Copia**; nel menu,
  *Invia appunti al PC* (Safari non permette di farlo senza un tocco).
- Gli appunti che i gestori di password segnano come privati non vengono mai mandati, e la
  console non mostra mai il contenuto. Pulsante **Appunti condivisi** nella finestra del PC per
  spegnerli del tutto.

## Qualità automatica

Pulsante **Auto** accanto ai livelli di qualità nella finestra del PC (attivo di base). Se il
dispositivo non regge (ritardo oltre 250 ms, fotogrammi persi, statistiche che non arrivano), il
PC abbassa la qualità di un livello; dopo un minuto fluido la rialza, mai oltre quella scelta a
mano (bordo tratteggiato). Se rialzando non regge, la volta dopo aspetta di più.

## Scrivere sul PC e password

Menu → **Inserisci password…**: tocca prima sul PC il campo della password, poi sull'iPad scegli
la password salvata con la chiave sopra la tastiera (Face ID). Viene digitata solo in quel campo:
niente appunti, niente console. Con il nome utente compilato scrive nome, Tab e password.
**Scrivi sul PC…** fa lo stesso con un testo qualsiasi (accenti ed emoji compresi).

**Tastiera sui campi di testo** (app nativa): tocca un campo di testo sullo schermo del dispositivo,
con la Pencil o con un dito, e si apre da sola la tastiera dell'iPad/iPhone. Ogni tasto arriva subito
al PC, compresi cancella e invio; toccando fuori dal campo la tastiera si chiude. Funziona anche con
una tastiera collegata all'iPad. La correzione automatica è spenta: il testo è già sul PC.

## Selezionare e copiare

**Doppio tocco** su una parola (con il dito, o con la Pencil dove fa da dito): sul PC la parola
si seleziona, anche nei browser, e sull'iPad compare il fumetto **Copia · Taglia · Incolla ·
Seleziona tutto**. *Copia* la mette negli appunti del PC e, con gli appunti condivisi, anche in
quelli dell'iPad. *Incolla* porta prima sul PC gli appunti dell'iPad. Nell'app web compare un
avviso con il pulsante *Copia*.

**Tieni premuto** (mezzo secondo, senza muovere il dito): compare lo stesso fumetto, con in più
*Altro (clic destro)* per il menu di Windows.

## iPhone

La stessa app nativa (`data\ipa\ScreenExtender.ipa`) funziona anche su iPhone: ha il suo schermo
virtuale e il suo PIN. In orizzontale lo schermo virtuale esclude ai lati la tacca o la Dynamic
Island, così niente finisce sotto la fotocamera. Installazione come per l'iPad: iPhone col cavo,
AltServer → *Install AltStore* → iPhone, poi *Sideload .ipa*.

## Zoom e file trascinati (app nativa)

- **Zoom:** allarga o stringi due dita per ingrandire solo l'immagine sul dispositivo (fino a 5
  volte), Windows non cambia. Con l'immagine ingrandita due dita la spostano; stringendo fino in
  fondo, o dal menu *Torna al 100%*, torni alla vista intera. Al 100% due dita che si muovono
  insieme scorrono le pagine di Windows; un tocco con due dita è un clic destro.
- **Trascinare file:** trascina un file o una foto da un'altra app (File, Foto, Safari) e lascialo
  sullo schermo: arriva nella cartella condivisa e sul PC parte un trascinamento vero nello stesso
  punto, come se l'avessi trascinato con il mouse. Decide il programma che sta lì: una cartella di
  Esplora file o il desktop lo copiano, Obsidian lo mette nella cartella del vault, Word o una chat
  lo inseriscono. Se nessun programma lo prende, si apre con il suo programma (solo documenti e
  file multimediali, mai programmi o script). Serve il pacchetto `pywin32` (`pip install pywin32`).

## Temperature del PC

Nella scheda *Questo PC* della finestra: processore (con i singoli core passando sopra), disco ed
eventuale scheda grafica dedicata o batteria; da scheda ridotta compare la media. Le legge
**LibreHardwareMonitor** (gratuito, open source), che parte da solo all'accesso ridotto vicino
all'orologio (attività *Screen Extender - sensori*, creata da `tools\sensori.ps1`). Il suo server
interno è protetto da password (in `data\certs\sensori.json`) e il firewall lo chiude agli altri dispositivi.

## Hotspot dell'iPhone

Se il Wi-Fi di casa non è affidabile: attiva l'*Hotspot personale* sull'iPhone e collega il PC a
quella rete. L'app nativa, se il PC non risponde all'indirizzo solito, lo cerca da sola tra gli
indirizzi già visti e su quelli dell'hotspot (172.20.10.x) e si ricollega. Il firewall
(`tools\firewall.ps1`) sulle reti pubbliche accetta solo l'hotspot di un iPhone, quindi non
serve cambiare il tipo di rete; Windows può comunque chiedere che tipo di rete è: scegli pure
*Pubblica*. Anche l'iPad può collegarsi allo stesso hotspot.

**Con il cavo, PC sul Wi-Fi di casa:** attiva l'Hotspot personale e collega l'iPhone al PC con il
cavo USB. Il PC resta sul Wi-Fi per Internet e parla con l'iPhone attraverso il cavo (più stabile
del Wi-Fi, e l'iPhone si ricarica). La prima volta esegui come amministratore
`tools\usb-iphone.ps1`: mette la rete dell'iPhone come ultima scelta, così Internet non
consuma i giga dell'iPhone.

## Fuori casa o con il Wi-Fi che non regge: Tailscale

Con **Tailscale** (gratuito per uso personale) PC e dispositivi si vedono come se fossero in casa,
da qualsiasi rete (anche i dati del telefono), con un collegamento cifrato tra i soli dispositivi
del tuo account. Installalo sul PC e sull'iPhone/iPad con lo stesso account. Il certificato del PC
vale anche per gli indirizzi di Tailscale (100.x.x.x) e il firewall li accetta da qualsiasi rete.
L'app impara l'indirizzo Tailscale del PC al primo collegamento in casa e, se quello solito non
risponde, lo usa da sola. Il video passa dalla rete mobile: a *Fluida* circa 2-3 GB all'ora.

## Batteria dei dispositivi

Nella scheda di ogni dispositivo (app nativa) nella finestra del PC: carica in percentuale, con ⚡
se è in carica; gialla sotto il 30%, rossa sotto il 15%. Sotto il 15% e non in carica compare anche
un avviso in console, così puoi collegarlo prima che si spenga (e con lui il suo schermo).

## Verticale

Con l'app nativa, girando iPad o iPhone in verticale anche lo schermo virtuale diventa verticale
(utile per documenti e pagine lunghe). La prima volta per ogni misura gli schermi virtuali si
spengono e riaccendono un attimo (il driver impara la misura nuova); poi il cambio richiede solo
qualche secondo. Menu → *Ruota con il dispositivo* per tenerlo sempre orizzontale.
