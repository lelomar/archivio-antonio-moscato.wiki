# Contribuire

## Hai un documento mancante?
È il contributo più prezioso. L'elenco è in [[Documenti mancanti|Documenti-mancanti]]. Va bene qualsiasi versione: il file originale, una bozza, una scansione del testo stampato.
- Apri una [issue](https://github.com/lelomar/archivio-antonio-moscato/issues/new) con il titolo del documento e il file allegato (le issue accettano allegati fino a 25 MB), oppure
- scrivi a **lelomar@gmail.com**.

Ogni documento ha anche una **scheda su GitHub**, raccolte nella lavagna [Caccia ai documenti di Antonio Moscato](https://github.com/users/lelomar/projects/2): puoi commentare quella del documento che cerchi o allegarvi il file. [Vedi tutte le schede](https://github.com/lelomar/archivio-antonio-moscato/issues?q=label%3A%22documento+mancante%22).

## Hai trovato un errore?
Un refuso, una data sbagliata, un testo nella rubrica sbagliata, due temi da unire, un link che non funziona: apri una [issue](https://github.com/lelomar/archivio-antonio-moscato/issues/new) indicando la pagina.

## Hai un ricordo di Antonio Moscato?
Se sei stato suo studente o lo hai conosciuto, scrivi a lelomar@gmail.com: le testimonianze potranno confluire in una sezione dell'archivio.

## Vuoi modificare il codice?
1. Fai un fork e lavora su un ramo.
2. Modifica i programmi in `sviluppo/` o i file in `assets/`, non l'HTML generato (vedi [[Modificare i contenuti|Modificare-i-contenuti]]).
3. Rigenera e verifica che non ci siano link rotti (vedi [[Ricostruire da zero|Ricostruire-da-zero]], passo 7).
4. Apri una *pull request* spiegando cosa cambia e perché.

Principi da rispettare: nessuna dipendenza esterna, nessun tracciamento, link relativi, funzionamento offline, crediti intatti.

## Aggiungi il tuo nome
Ogni contributo va registrato nella sezione «Contributi successivi» di `CREDITI.md`.


## Correggere l'autore di un testo

Gli autori degli articoli sono stati ricavati in automatico dalle firme nei testi (`sviluppo/autori2.py`, risultati in `sviluppo/autori_proposte.json`). Circa 480 attribuzioni sono incerte e sono elencate nella pagina [Autori da verificare](https://lelomar.github.io/archivio-antonio-moscato/autori-da-verificare.html). In fondo a ogni articolo ci sono due pulsanti: **Segnala su GitHub** apre il modulo «Correggi l'autore di un testo» già compilato con l'indirizzo dell'articolo; **Scrivi una email** apre un messaggio a lelomar@gmail.com con oggetto «correzione proposta progetto moscato». Le correzioni approvate vanno in `sviluppo/autori_correzioni.json` (`{"<id articolo>": {"autore": "Nome Cognome", "moscato": "introduzione di Antonio Moscato"}}`) e alla costruzione successiva compaiono come attribuzione *verificata*.
