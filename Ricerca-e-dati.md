# Ricerca e formato dei dati

La ricerca funziona interamente nel browser, senza server: i dati viaggiano con il sito in file JavaScript, così funzionano anche aprendo le pagine da disco (`file://`), dove il browser non permetterebbe di leggere file JSON.

## `assets/meta.js`
Caricato da home, ricerca e Accadde oggi (circa 1,3 MB):
```js
window.META = {
  arts:  [[id, titolo, data, idRubrica, lingua, [temi], estratto, parole], ...],
  cats:  { "28": "All'ordine del giorno… i commenti a caldo", ..., "doc": "Documenti · I grandi nodi del Novecento" },
  catorder: [28, 20, 57, ...],
  kwn:    { "grecia": "Grecia", ... },          // tema normalizzato → nome visualizzato
  kwslug: { "grecia": "grecia", ... },          // tema → slug della pagina (solo temi con almeno 3 testi)
  ntesti: 5,                                    // numero di file testi-N.js
  docs:  [["d<gid>", titolo, data, "doc", lingua, [], estratto, parole, link, sezione, formato, haTesto], ...]
};
```
- `data` è in formato ISO `AAAA-MM-GG`;
- `lingua` è `it` o `es`, stimata contando le parole funzionali delle due lingue;
- `estratto`: i primi 240 caratteri del testo.

## `assets/testi-1…N.js`
Il testo completo, diviso in parti da circa 12 MB per restare sotto i limiti degli hosting e caricarle con una barra di avanzamento:
```js
window.TESTI = Object.assign(window.TESTI || {}, { "1871": "Alcune considerazioni sul terrorismo…", "d185": "…" });
```
Le chiavi sono gli id degli articoli e `d<gid>` per i documenti. Vengono caricate solo alla prima ricerca a testo pieno.

## L'algoritmo (`assets/cerca.js`)
1. **Normalizzazione**: tutto in minuscolo, accenti tolti, punteggiatura trasformata in spazi, *carattere per carattere* (la funzione `fold`), così la posizione di una parola nel testo normalizzato coincide con quella nel testo originale e l'estratto evidenziato si ritaglia correttamente.
2. **Termini**: le frasi tra virgolette restano intere; le altre parole sono termini separati (almeno 2 caratteri). Un testo deve contenerli **tutti**.
3. **Punteggio** per ogni termine: +12 se compare nel titolo, +7 nei temi, +2 nell'estratto, +1 per ogni occorrenza nel testo (fino a 8), +1 se è inizio di parola.
4. **Filtri** (periodo, rubriche, lingua, temi) applicati prima del punteggio. I conteggi accanto a ogni filtro escludono il filtro stesso (le rubriche contano come se nessuna rubrica fosse selezionata), tranne i temi, che si combinano in AND.
5. **Stato nell'indirizzo**: tutto lo stato sta nell'hash (`#q=…&cat=…`), così il tasto Indietro funziona e una ricerca si può condividere. È accettato anche `?q=` per la `SearchAction` di schema.org.

## Le pagine generate
Le pagine HTML non dipendono da questi file, tranne home (Accadde oggi, «un testo a caso»), ricerca e Accadde oggi. Tutto il resto funziona anche con JavaScript disattivato.


## Dati e verifiche

La cartella [`dati/`](https://github.com/lelomar/archivio-antonio-moscato/tree/main/dati) contiene tre strumenti per controllare l'archivio, rigenerati a ogni costruzione (`sviluppo/catalogo.py`, `sviluppo/integrita.py`, `sviluppo/confronto.py`).

Il **catalogo** (`catalogo-articoli.csv`, `catalogo-documenti.csv`, `catalogo.json`, `catalogo-dc.xml`) descrive ogni testo e documento: titolo, autore, data, rubrica, lingua, temi, indirizzo originale e copia della Wayback Machine di provenienza; per i documenti anche lo stato di recupero. I campi `autore`, `nota_autore` e `attribuzione` (alta, media, presunta, verificata) dicono chi ha scritto il testo e con quale certezza; `data_scrittura` riporta la data di scrittura quando il testo dichiara di essere più vecchio della pubblicazione.

Il **vocabolario dei temi** ha due livelli. Le **parole chiave originali** (`parole-chiave-originali.csv`, 14.090 righe) sono conservate esattamente come furono scritte, articolo per articolo, con la posizione e il trattamento ricevuto: tema, unificata con un'altra forma, divisa in più temi, esclusa (con il motivo). Le **entità** (`vocabolario-temi.csv`, `.json`, `.skos.ttl`, 2.948 voci) hanno un'etichetta normalizzata, un tipo (persona, organizzazione, luogo, evento, concetto, pubblicazione), le forme originali da cui derivano con la loro frequenza, il numero di testi e, per 208 voci, gli identificativi Wikidata, VIAF, SBN e GeoNames. I cognomi usati da soli sono unificati con un nome completo solo se nei testi compare una sola persona con quel cognome (`sviluppo/contesto_nomi.py`); i casi incerti restano separati e sono elencati in `vocabolario-da-verificare.csv`. Le voci usate in un solo testo non sono ancora classificate.

I **link esterni** (`link-esterni.csv`, `.json`) elencano i 3.904 indirizzi di altri siti citati negli articoli, con la data della prima citazione e la copia della Wayback Machine più vicina a quella data: 3.230 hanno una copia, 578 no, 96 non sono verificabili (per lo più rimandi di Google). Negli articoli i link puntano alla copia, con l'indirizzo originale accanto.

Il **manifesto di integrità** (`manifesto-integrita.csv` e `SHA256SUMS` nella radice) contiene l'impronta SHA-256 di ogni file. Verifica: `shasum -a 256 -c SHA256SUMS`. Il pacchetto depositato su Zenodo è in formato BagIt 1.0 (`sviluppo/crea_bag.py`).

Il **confronto documentale** (`confronto-wayback.md`, `.csv`, `.json`) mette a confronto 200 testi scelti a caso, stratificati per anno con seme fisso 1938, con le pagine originali della Wayback Machine. Il controllo sulle copie online si lancia con `python3 sviluppo/verifica_wayback.py`.

### Provenienza a livelli
Ogni testo è descritto come una catena di oggetti distinti, ciascuno con identificativo, impronta SHA-256 e legame esplicito con quello da cui deriva: **originale** (`AM-1871.o`, la pubblicazione sul sito di Moscato), **cattura** (`.c`, la copia della Wayback Machine), **testo estratto** (`.t`, con l'impronta del testo semplice), **edizione** (`.e`, la pagina dell'archivio in una versione precisa) e **interventi** (`.i1`, `.i2`…, gli eventi che hanno modificato qualcosa fra un livello e l'altro, con tipo, quantità e agente). I dati sono in `provenienza.json`, `provenienza.csv` ed `eventi.csv`, generati da `sviluppo/provenienza.py`; il modello, con le corrispondenze con PREMIS, PROV-O e Dublin Core, è spiegato in [`dati/MODELLO.md`](https://github.com/lelomar/archivio-antonio-moscato/blob/main/dati/MODELLO.md). Nella pagina di ogni articolo la scheda d'archivio mostra la stessa catena.

### Conteggi
Tutti i numeri dichiarati (articoli, documenti integri, incompleti, mancanti…) sono calcolati a ogni costruzione e scritti in `conteggi.json`; la pagina del progetto e quella dei documenti li leggono da lì, e la costruzione si ferma se i totali non tornano. `sviluppo/verifica_conteggi.py` controlla che README, wiki e metadati non riportino cifre superate.

Ogni pagina di articolo e documento contiene inoltre i meta tag `citation_*` (titolo, autore, data, lingua, PDF) letti da Google Scholar.
