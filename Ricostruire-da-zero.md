# Ricostruire da zero

Questa procedura rigenera l'intero archivio partendo dall'Internet Archive. Serve per verificare il lavoro, per rifarlo su un altro sito scomparso o se un giorno l'Internet Archive restituisse documenti oggi mancanti.

## Requisiti

| Strumento | A cosa serve | Installazione |
| --- | --- | --- |
| Python 3.9+ | tutti i programmi | già presente su Mac e Linux |
| beautifulsoup4, lxml | lettura dell'HTML | `pip install -r sviluppo/requirements.txt` |
| Ruby + wayback_machine_downloader_straw | scaricamento | `gem install wayback_machine_downloader_straw` |
| LibreOffice | conversione DOC/RTF | `brew install --cask libreoffice` · `apt install libreoffice` |
| pdftotext (poppler) | testo dei PDF | `brew install poppler` · `apt install poppler-utils` |
| Pillow + font P052 e Lato | immagini di condivisione (facoltativo) | `pip install pillow` · `apt install fonts-urw-base35 fonts-lato` |
| Node.js + jsdom | test automatici (facoltativo) | `npm i jsdom` |

Su Mac con Ruby di sistema troppo vecchio: `brew install ruby` e aggiungi la cartella degli eseguibili delle gemme al `PATH` (`gem env | grep "EXECUTABLE DIRECTORY"`).

## Cartelle di lavoro
Conviene tenere separati i dati grezzi, i programmi e il sito:

```
lavoro/
  scaricato/        ← copie della Wayback Machine (1 GB, NON nel repository)
    recupero/       ← facoltativo: documenti recuperati in un secondo momento
  sviluppo/         ← i programmi (copia della cartella sviluppo/ del repository)
  sito/             ← il sito generato (= il repository)
```

## Passo 1 · Scaricare le copie
```bash
wayback_machine_downloader antoniomoscato.altervista.org -d lavoro/scaricato -c 2
```
Può richiedere ore. Se l'Internet Archive risponde `503` o `429`, aspetta e rilancia lo stesso comando: riprende da dove si era fermato. Tieni la concorrenza bassa (`-c 1` o `-c 2`).

## Passo 2 · Ricollegare i file agli indirizzi originali
```bash
cd lavoro/sviluppo
python3 mapurl.py ../scaricato          # → map.json
```

## Passo 3 · Estrarre articoli, rubriche e documenti
```bash
python3 extract.py ../scaricato data.json   # articoli, date, documenti → data.json (circa 115 MB)
python3 extract2.py ../scaricato            # menu, rubriche, albero DOCman → data2.json
```

## Passo 4 · Prima generazione del sito
```bash
mkdir -p ../sito/assets
cp -R ../sito-repository/assets/{stile.css,sito.js,cerca.js,oggi.js,favicon.svg,apple-touch-icon.png,fonts} ../sito/assets/
python3 build2.py ../scaricato ../sito
```
Questo copia i documenti in `sito/documenti/file/`, necessari al passo successivo.

## Passo 5 · Convertire i documenti
```bash
bash converti_documenti.sh ../sito          # → dconv/txt (PDF) e dconv/html (DOC, RTF)
```

## Passo 5b · Link esterni (facoltativo, serve internet)
```bash
python3 estrai_link.py ../sito             # → link_esterni.json
python3 cerca_link_wayback.py              # → link_wayback.json (alcune ore; si può interrompere e riprendere)
```
I due file sono già nel repository: rilanciarli serve solo per aggiornare la ricerca delle copie d'archivio. Allo stesso modo `autori_proposte.json` e `date_scrittura.json` sono il risultato già calcolato di `autori2.py` e `date2.py`.

## Passo 6 · Generazione completa
```bash
python3 build2.py ../scaricato ../sito
```
Circa due minuti. Oltre alle pagine, rigenera link esterni, immagini di condivisione, meta tag, catalogo, confronto documentale e manifesto di integrità. Al termine stampa `DONE`. Da qui in poi, dopo ogni modifica ai contenuti, basta ripetere questo passo.

## Passo 7 · Verificare
Controllo dei link interni:
```bash
cd ../sito && python3 - <<'PY'
import os,re,html
bad=0
for dp,dn,fn in os.walk('.'):
    dn[:]=[d for d in dn if d not in('sviluppo','.git')]
    for f in fn:
        if f.endswith('.html'):
            s=open(os.path.join(dp,f),encoding='utf-8').read()
            for h in re.findall(r'(?:href|src)="([^"]+)"',s):
                h=html.unescape(h)
                if re.match(r'^(https?:|//|mailto:|tel:|#|data:)',h): continue
                if not os.path.exists(os.path.normpath(os.path.join(dp,re.split(r'[#?]',h)[0]))): bad+=1; print(f,h)
print('link rotti:',bad)
PY
```
Poi apri `index.html` e prova una ricerca a testo pieno.

## Variabili
- `MOSCATO_WORK`: cartella dei dati di lavoro (`map.json`, `data*.json`, `temi_alias.json`, `progetto.html`, `dconv/`). Predefinita: la cartella in cui si trovano i programmi.
- L'URL pubblico usato per canonical, Open Graph e sitemap è la costante `BASE` in `seo.py`.
