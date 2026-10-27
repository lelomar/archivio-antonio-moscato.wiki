# Consultare l'archivio

## Online
https://lelomar.github.io/archivio-antonio-moscato/ – funziona con qualsiasi browser recente, anche da telefono.

## Offline, sul proprio computer
1. Nella [pagina del repository](https://github.com/lelomar/archivio-antonio-moscato) premi **Code → Download ZIP**.
2. Decomprimi il file (circa 170 MB).
3. Apri **`index.html`** con un doppio clic.

Non serve installare nulla né essere connessi. Tutto, compresa la ricerca, funziona dentro il browser.

## Su chiavetta USB, DVD o disco di rete
Copia l'intera cartella così com'è e indica a chi la riceve di aprire `index.html`. È il modo consigliato per consegnare l'archivio a biblioteche, scuole, istituti storici, sedi sindacali.

### Se un browser fa i capricci con i file locali
Alcuni browser limitano le pagine aperte con `file://` (per esempio l'anteprima dei PDF nella finestra). In quel caso avvia un piccolo server dalla cartella:

```bash
cd archivio-antonio-moscato
python3 -m http.server 8000
```
e apri http://localhost:8000.

## Come è organizzato
| Sezione | Cosa contiene |
| --- | --- |
| **Home** | ultimi testi, rubriche, temi ricorrenti, istogramma per anno, Accadde oggi |
| **Rubriche** | le categorie originali del sito: *All'ordine del giorno… i commenti a caldo*, *Ipocrisie e dimenticanze*, *Imperialismi*, *Il dibattito sul "socialismo reale"*, *Medio Oriente*, *L'America Latina*, *Actualidad latinoamericana*, *Archivio Newsletter* e altre |
| **Temi** | 713 persone, organizzazioni, luoghi, eventi, concetti e pubblicazioni, ricavati dalle parole chiave che Moscato assegnava agli articoli; l’indice si filtra per tipo, e ogni pagina riporta le parole chiave originali da cui il tema deriva |
| **I grandi nodi del Novecento** | saggi e documenti (PDF, DOC, RTF) con pagina di lettura nel browser |
| **Cronologia** | tutti i testi anno per anno e mese per mese |
| **Accadde oggi** | i testi pubblicati in un dato giorno dell'anno, con un pulsante per copiarli sui social |
| **Ricerca** | ricerca a testo pieno con filtri |
| **Autori** | chi ha scritto i testi: Moscato e gli altri autori che ospitava, con le attribuzioni ancora da verificare |
| **Antonio Moscato** | la biografia, l'elenco delle opere e le fonti |
| **Criteri di edizione** | come sono stati trattati i testi: cosa è stato tolto, cosa non è stato toccato |
| **Il progetto** | perché esiste questo archivio, come è stato fatto, cosa manca, il design, il registro delle versioni |

## Usare la ricerca
- Scrivi una o più parole: trova i testi che le contengono **tutte**. Maiuscole e accenti non contano.
- Metti una **frase tra virgolette** per cercarla esatta: `"rivoluzione spagnola"`.
- Le parole valgono anche come inizio di parola: `togliatt` trova Togliatti e togliattismo.
- **Dove cercare**: in tutto il testo, oppure solo nei titoli e nei temi.
- **Filtri** (colonna sinistra): periodo (menu o clic sull'istogramma), rubriche, lingua (italiano/spagnolo), temi. I numeri accanto ai filtri dicono quanti risultati restano.
- **Ordine**: pertinenza, più recenti, meno recenti.
- La prima ricerca a testo pieno di una sessione carica un indice di circa 50 MB: può richiedere qualche secondo.

### Link diretti a una ricerca
La ricerca si può aprire già compilata con un link:

| Link | Effetto |
| --- | --- |
| `cerca.html?q=Togliatti` | cerca "Togliatti" |
| `cerca.html#q=POUM&cat=doc` | "POUM" solo nei documenti |
| `cerca.html#tema=grecia&y1=2015&y2=2015` | tema Grecia, solo 2015 |
| `cerca.html#q=Cuba&lang=es&ord=new` | "Cuba", testi in spagnolo, i più recenti prima |

Parametri: `q` (testo), `dove` (`tit` per titoli e temi), `ord` (`new`, `old`), `y1` e `y2` (anni), `cat` (id rubrica, `doc` per i documenti; più valori separati da `|`), `lang` (`it`, `es`), `tema` (uno o più temi separati da `|`), `p` (pagina).

## Leggere un articolo
In cima a ogni articolo ci sono la rubrica, la **data di pubblicazione sul sito** e l'**autore**. Quando l'autore non è certo lo si dice: «attribuzione da verificare» per i nomi trovati dal programma ma non confermati, «presunto» per i testi senza firma attribuiti a Moscato perché pubblicati sul suo sito. Se Moscato ha introdotto o commentato il testo di un altro autore, la riga lo segnala. Per i testi scritti prima della pubblicazione c'è anche la **data di scrittura**, con la frase del testo da cui è ricavata.

Le **note** si aprono in un riquadro sopra il testo, senza perdere il segno. I **link interni** portano alle pagine dell'archivio. I **link a siti esterni** aprono la copia della Wayback Machine salvata nei giorni in cui Moscato li citava: passandoci sopra si vede la data della copia, e il piccolo **«orig.»** accanto porta all'indirizzo originale, che spesso oggi non funziona più. I link di cui non esiste alcuna copia restano all'indirizzo originale e sono segnati **«non archiviato»**.

In fondo all'articolo:
- la **scheda d'archivio**: identificativo, indirizzo sul vecchio sito, copia della Wayback Machine da cui il testo è stato ricostruito;
- **come citare**: la citazione pronta, in italiano e in formato APA, con il pulsante per copiarla;
- **segnala una correzione**: un modulo su GitHub o un'email già compilata con l'indirizzo dell'articolo, per correggere autore, data o altro.

Ogni pagina si stampa pulita, senza menu e pulsanti (Cmd/Ctrl+P).

## Accadde oggi
La pagina `accadde-oggi.html` mostra cosa Moscato pubblicava in quel giorno dell'anno, dal 2009 al 2021. Ogni giorno dell'anno ha almeno un testo. Il pulsante **«Copia per i social»** prepara una riga pronta da incollare, con il link. Si può aprire su un giorno preciso: `accadde-oggi.html#10-26`.

## Leggere i documenti
I DOC e gli RTF originali non si aprono nel browser: per questo ogni documento ha una **pagina di lettura** con il testo convertito, e il pulsante per scaricare il file originale. I PDF si sfogliano in una finestra sopra la pagina, con il pulsante di download. Dieci file (dei 180 presenti) sono stati salvati dall'Internet Archive solo in parte e sono segnalati come **incompleti**.
