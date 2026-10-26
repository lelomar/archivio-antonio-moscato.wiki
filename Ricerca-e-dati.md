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
