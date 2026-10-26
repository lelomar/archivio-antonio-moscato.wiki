# Aggiungere un documento ritrovato

Quando qualcuno ritrova uno dei [[documenti mancanti|Documenti-mancanti]], il file va integrato senza toccare l'HTML a mano.

## 1. Identificare il documento
Ogni documento ha un **gid**, il numero che il sito originale usava nel componente DOCman. Lo trovi:
- nella tabella della pagina [[Documenti mancanti|Documenti-mancanti]], o nella pagina `progetto.html#mancanti` dell'archivio, passando il mouse sul titolo: il link è `documenti/cat<sezione>.html#d<gid>`;
- in `recupero/mancanti.json`.

## 2. Mettere il file al suo posto
Nella cartella dei dati scaricati:
```
scaricato/recupero/file/<gid>-<Nome_del_file>.<ext>
```
Esempio: `scaricato/recupero/file/24-Andres_Nin_e_la_rivoluzione_spagnola.doc`

## 3. Registrarlo in `rapporto.json`
`scaricato/recupero/rapporto.json` è un dizionario con il gid come chiave:
```json
{
  "24": {
    "file": "recupero/file/24-Andres_Nin_e_la_rivoluzione_spagnola.doc",
    "ext": "doc",
    "from": "Copia inviata da Mario Rossi, novembre 2026"
  }
}
```
`ext` può essere `pdf`, `doc`, `docx`, `rtf`. Il campo `from` è libero e documenta la provenienza.

## 4. Convertire e rigenerare
```bash
cd sviluppo
python3 build2.py ../scaricato ../sito          # copia il file in documenti/file/
bash converti_documenti.sh ../sito              # crea il testo per lettura e ricerca
python3 build2.py ../scaricato ../sito          # genera la pagina di lettura e aggiorna tutto
```
Il documento sparisce automaticamente dall'elenco dei mancanti nella pagina del progetto, compare nella sua sezione con la pagina di lettura ed entra nella ricerca.

## 5. Ringraziare
Aggiungi il nome di chi ha ritrovato il file nella sezione «Contributi successivi» di `CREDITI.md`, se è d'accordo.
