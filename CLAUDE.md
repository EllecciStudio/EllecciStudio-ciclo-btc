# EllecciStudio-ciclo-btc · CycleDial

App di Luigi (Ellecci Studio) per seguire **il ciclo di Bitcoin** in una pagina. Nata il 21/11/2026 da un video analizzato nel secondo cervello (scheda 118; le fonti delle altre parti: schede 119, 120 e 121).
Nome e logo provvisori: **CycleDial** (la «C» di Ellecci diventa un quadrante con la lancetta), colore principale azzurro `#5CC8FF`.
Luigi non è uno sviluppatore: spiegagli tutto in italiano semplice. Non invia ordini e non tocca soldi.

**Questo file è un indice** (22/12/2026). Stile, orologio del ciclo, legge di potenza, cicli, finestra di acquisto ed esiti delle prove sono in `docs/STRUTTURA.md`:
leggi la voce giusta prima di modificare una parte e aggiorna quella, non questo file.

## Regole
- Repository **pubblico** (GitHub Pages gratis, minuti di Actions gratis): solo prezzi pubblici, niente dati personali, niente chiavi.
- **Nell'app (e in questo repository pubblico) non si nomina nessuno** (regola di Luigi, ribadita il 21/11/2026): né le persone né i video, le live o i siti
  da cui sono nate le idee, nemmeno l'autore della legge di potenza. Nei testi dell'app nemmeno i fornitori dei dati: si scrive «dati di mercato pubblici»,
  «chiusura giornaliera», «prezzo di adesso» (i nomi restano solo negli indirizzi e nei commenti tecnici di `dati.py`, dove servono per funzionare).
  I nomi stanno solo nelle schede del secondo cervello. Prima di ogni push cerca nel codice nomi di persone, canali, video, live e siti.
- Nessuna formula segreta: ogni indicatore ha la regola scritta nella pagina. L'indice di rischio segue `dati/REGOLE_RISCHIO.md`
  (decise prima dei risultati, varianti A/B/C, nessuna informazione futura). **Non cambiare le regole dopo aver visto i risultati**: una versione nuova
  si aggiunge come variante in più, si prova da zero e si mostra insieme alle altre.
- Online: https://elleccistudio.github.io/EllecciStudio-ciclo-btc/ (GitHub Pages dal ramo `main`, attivato da Luigi il 21/11/2026).
- Stile: **Kit Ellecci 3** con l'azzurro (vetro quasi trasparente, Outfit sottile, puntini in un angolo, gel azzurro con testo scuro), due temi come le altre app: `vetro` scuro predefinito e `chiaro` (`localStorage` `cd_tema`).
  Movimento ogni volta che si apre una sezione, fermo con «riduci movimento». Elemento-firma: l'orologio del ciclo nella prima scheda di Oggi. Niente doppio asse nei grafici.
- La finestra di acquisto (`finestra` in `ciclo.json`) la legge anche il riassunto del mattino di bot-btc: se cambi nome o struttura, controlla anche lì.

## Dove sono le cose
- `index.html`: tutta l'app (HTML, CSS, JS), grafici con `lib/chart.umd.js` (Chart.js 4.4.1 locale). Pagine con l'hash: `#oggi`, `#rischio`, `#medie`, `#interesse`, `#cicli`, `#potenza`.
- `manifest.webmanifest` + `assets/icona-180/192/512.png` (logo Ellecci Studio, come le altre app): nome «CycleDial · Ellecci Studio» quando la si installa sul computer o sul telefono.
- `calcoli.py`: chiusure settimanali (domenica UTC), medie, indice di rischio (percentile solo sul passato).
- `dati.py`: scarica Bitstamp (aggiorna `dati/bitstamp_btcusd_1d.csv`, solo giorni chiusi), alternative.me (paura e avidità), calendario della settimana
  (nfs.faireconomy.media, solo USA importanza alta/media, titoli tradotti in `TRADUZIONI`) e scrive `dati/ciclo.json`. Se una fonte non risponde tiene il dato di prima.
  `--senza-rete` per provare in locale. La banda del bot (110 giorni, 2,5%) è ricalcolata dai prezzi: lo stato vero resta quello di BandPilot.
- `strumenti/prova_rischio.py`: prova dell'indice → `dati/prova_rischio.json` (letto da `dati.py`).
- `.github/workflows/dati.yml`: ogni giorno 01:23 UTC (riserva 07:47) su `ubuntu-latest` + a ogni modifica dei calcoli; fa commit su `main` dei soli dati.
- Prezzo «adesso»: chiesto dal browser a Binance (riserva Coinbase); se non risponde si mostra la chiusura giornaliera (nella pagina senza nomi).

## Collaudo
Playwright a 390 e 1440 px, temi scuro e chiaro, tutte e 5 le pagine: niente errori in console, niente scorrimento orizzontale.
Dalla sessione cloud Bitstamp, alternative.me e il calendario sono bloccati: si prova con `--senza-rete` e dati finti solo nel collaudo.
