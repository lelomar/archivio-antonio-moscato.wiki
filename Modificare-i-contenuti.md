# Modificare i contenuti

Le pagine HTML sono **generate**: una correzione fatta a mano in un file HTML funziona subito, ma viene sovrascritta alla ricostruzione successiva. Per modifiche durature si interviene sui file in `sviluppo/` e si rigenera (`python3 build2.py <scaricato> <sito>`).

| Voglio… | Dove | Note |
| --- | --- | --- |
| unire due temi, dividere una parola chiave, classificare un'entità | `crea_classificazione.py` (dizionari `UNISCI`, `DIVIDI`, `AMBIGUE`, liste dei tipi), poi `python3 crea_classificazione.py` | le voci si indicano con l'etichetta dell'indice; le parole chiave originali non si toccano mai |
| unire due temi (vecchio metodo, ancora valido) | `temi_alias.json` → `alias` | `"variante": "forma canonica"`, entrambe minuscole e senza accenti |
| cambiare il nome visualizzato di un tema | `temi_alias.json` → `display` | `"forma canonica": "Nome Visualizzato"` |
| modificare la pagina del progetto | `progetto.html` | HTML; il segnaposto `<!--MANCANTI-->` viene sostituito con le tabelle dei documenti mancanti |
| cambiare la descrizione di una rubrica | `build2.py`, dizionario `CATDESC` | chiave = id della rubrica |
| cambiare i nomi delle rubriche | `data2.json` → `catnames` | ricavati dai menu del sito originale |
| cambiare grafica e colori | `assets/stile.css` | variabili in cima (`--red`, `--bg`, `--ink`…), seconda serie per il tema scuro |
| cambiare la ricerca | `assets/cerca.js` | vedi [[Ricerca e dati|Ricerca-e-dati]] |
| cambiare Accadde oggi | `assets/oggi.js` | |
| cambiare la home | `build2.py`, variabile `home` | |
| cambiare menu e intestazione | `build2.py`, `NAV` e funzione `page()` | la fascia dei crediti **deve restare** (vedi [[Crediti e licenze|Crediti-e-licenze]]) |
| cambiare titoli, descrizioni e immagini per i social | `seo.py`, `og.py` | |
| correggere l'autore di un testo | `autori_correzioni.json` | `"id articolo": {"autore": "Nome Cognome", "fonte": "…"}`; prevale sull'attribuzione automatica, che diventa *verificata* |
| correggere una data di scrittura | `date_correzioni.json` | `"id articolo": {"etichetta": "nel gennaio 2004", "indizio": "frase del testo da cui si ricava"}` |
| collegare un tema a Wikidata | `temi_wikidata.json` | `"nome del tema": {"id": "Q…", "desc": "…"}` |
| modificare criteri di edizione o biografia | `criteri.html`, `biografia.html` | |
| registrare una modifica | `CHANGELOG.md` nella cartella del sito, sezione «Non ancora pubblicato» | compare anche nella pagina del progetto |
| aggiungere un documento ritrovato | vedi [[Aggiungere un documento ritrovato|Aggiungere-un-documento-ritrovato]] | |

## Esempio: unire due temi
Le parole chiave "kirchner" e "nestor kirchner" risultano separate. Per unirle:
```json
"alias": {
  "kirchner": "nestor kirchner",
  ...
},
"display": {
  "nestor kirchner": "Néstor Kirchner",
  ...
}
```
Rigenera il sito: la pagina `temi/kirchner.html` sparisce (spostala o cancellala a mano dalla cartella del sito) e i suoi testi confluiscono in `temi/nestor-kirchner.html`.

## Aggiornare un sito già pubblicato
Dopo aver rigenerato:
```bash
cd <cartella del sito>
git add -A && git commit -m "Descrizione della modifica" && git push
```
GitHub Pages aggiorna il sito in un paio di minuti.
