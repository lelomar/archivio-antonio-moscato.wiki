# Struttura del progetto

Il repository **è il sito**: la cartella principale viene pubblicata così com'è da GitHub Pages.

```
index.html              home
progetto.html           presentazione, documenti mancanti, codice e licenze
attualita.html          le rubriche
temi.html               indice dei temi            → temi/<slug>.html   (713 pagine)
anni.html               cronologia                 → anni/<anno>.html
accadde-oggi.html       Accadde oggi
cerca.html              ricerca a testo pieno
autori.html             gli autori dei testi
autori-da-verificare.html  attribuzioni incerte, raggruppate per autore proposto
biografia.html          Antonio Moscato: biografia, opere, fonti
criteri.html            criteri di edizione
articoli/<id>.html      un articolo per pagina      (2.929 pagine)
categorie/c<id>.html    una pagina per rubrica
documenti/
  index.html            I grandi nodi del Novecento
  cat<id>.html          sezioni e sottosezioni
  testo/<gid>.html      pagine di lettura dei documenti (170)
  file/                 file originali PDF, DOC, RTF
assets/
  stile.css             tutta la grafica, tema chiaro e scuro
  sito.js               funzioni comuni (filtri, carattere, finestra PDF, copia link)
  cerca.js              motore di ricerca
  oggi.js               Accadde oggi
  meta.js               dati sintetici di articoli, rubriche, temi, documenti
  testi-1…5.js          testo completo per la ricerca (circa 12 MB ciascuno)
  og-archivio.png       immagine di condivisione generale
  og-progetto.png       immagine di condivisione della pagina del progetto
  favicon.svg, apple-touch-icon.png
  fonts/                caratteri Archivo e Literata (licenza OFL), più caratteri-offline.css
                        con le stesse font in base64 per l'apertura da disco (file://)
  img/                  immagini recuperate dagli articoli
dati/                   catalogo, vocabolario dei temi, link esterni, manifesto di integrità,
                        confronto con la Wayback Machine (vedi dati/LEGGIMI.md)
sviluppo/               programmi che generano il sito
sitemap.xml, robots.txt, llms.txt
README.md, CHANGELOG.md, LICENSE, LICENZA.md, CREDITI.md
CITATION.cff, .zenodo.json   metadati per la citazione e per Zenodo
SHA256SUMS              impronte SHA-256 di tutti i file
.github/ISSUE_TEMPLATE/ moduli di segnalazione (documento ritrovato, errore, autore)
```

## Identificativi
- **Articoli**: `articoli/<id>.html`, dove `id` è il numero dell'articolo nel Joomla originale (`index.php?option=com_content&view=article&id=…`). I pochi testi della fase WordPress hanno id `wp-<slug>`.
- **Rubriche**: `categorie/c<id>.html`, con l'id della categoria Joomla. `c-1` raccoglie gli ultimi scritti WordPress, `c0` i testi senza categoria.
- **Documenti**: `documenti/testo/<gid>.html` e `documenti/file/<gid>-<nome>.<ext>`, dove `gid` è l'identificativo del componente DOCman del sito originale.
- **Temi**: `temi/<slug>.html`, slug ricavato dal nome normalizzato (senza accenti, minuscolo, trattini).

## I programmi in `sviluppo/`
| File | Cosa fa |
| --- | --- |
| `mapurl.py`, `extract.py`, `extract2.py` | ricollegano le copie scaricate agli indirizzi originali ed estraggono testi, rubriche, documenti |
| `build2.py` (con `build.py`) | genera tutte le pagine; alla fine richiama gli altri programmi |
| `link_archivio.py` | riscrive i link esterni degli articoli verso le copie della Wayback Machine e scrive `dati/link-esterni.*` |
| `og.py`, `seo.py` | immagini di condivisione, meta tag, dati strutturati, Google Scholar, sitemap |
| `catalogo.py` | catalogo in CSV, JSON e Dublin Core |
| `provenienza.py` | provenienza a livelli (originale, cattura, testo, edizione, interventi): `dati/provenienza.*`, `dati/eventi.csv` |
| `verifica_conteggi.py` | controlla che i testi descrittivi riportino i numeri di `dati/conteggi.json` |
| `confronto.py`, `verifica_wayback.py` | confronto con le pagine originali, sul disco e online |
| `integrita.py`, `crea_bag.py` | impronte SHA-256 e pacchetto BagIt |
| `autori2.py`, `date2.py` | analisi che hanno prodotto `autori_proposte.json` e `date_scrittura.json` |
| `estrai_link.py`, `cerca_link_wayback.py` | elenco dei link esterni e ricerca delle loro copie d'archivio (`link_esterni.json`, `link_wayback.json`) |
| `autori_correzioni.json`, `date_correzioni.json` | correzioni approvate, che prevalgono sui risultati automatici |
| `temi_alias.json`, `temi_wikidata.json` | varianti di grafia dei temi e collegamenti a Wikidata |
| `crea_classificazione.py` → `temi_classificazione.json` | classificazione curata del vocabolario: unificazioni, divisioni, voci ambigue, tipo di ogni entità |
| `temi_identificativi.json` | VIAF, SBN e GeoNames delle entità collegate a Wikidata |
| `contesto_nomi.py` | verifica contestuale: per un cognome usato da solo, quali nomi completi compaiono nei testi così etichettati |
| `vocabolario.py` | vocabolario a due livelli: `dati/vocabolario-temi.*`, `dati/parole-chiave-originali.csv`, `dati/vocabolario-da-verificare.csv`, SKOS |
| `progetto.html`, `criteri.html`, `biografia.html` | testi delle pagine omonime |

## Principi
- **Niente dipendenze esterne**: nessun framework, nessuna libreria, nessun font o script caricato da altri siti; i caratteri sono inclusi nell'archivio. Il sito deve funzionare fra vent'anni da una chiavetta.
- **Link relativi**: ogni pagina usa percorsi relativi, così funziona identica online, offline e in una sottocartella qualsiasi.
- **Nessun tracciamento**: niente cookie, analytics, pixel o pulsanti social che caricano script. I pulsanti di condivisione sono semplici link.
- **Pagine generate**: l'HTML si rigenera dai programmi in `sviluppo/`. Le correzioni durature vanno fatte lì (vedi [[Modificare i contenuti|Modificare-i-contenuti]]).
