# Struttura del progetto

Il repository **è il sito**: la cartella principale viene pubblicata così com'è da GitHub Pages.

```
index.html              home
progetto.html           presentazione, documenti mancanti, codice e licenze
attualita.html          le rubriche
temi.html               indice dei temi            → temi/<slug>.html   (732 pagine)
anni.html               cronologia                 → anni/<anno>.html
accadde-oggi.html       Accadde oggi
cerca.html              ricerca a testo pieno
articoli/<id>.html      un articolo per pagina      (2.928 pagine)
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
  img/                  immagini recuperate dagli articoli
sviluppo/               programmi che generano il sito
sitemap.xml, robots.txt, llms.txt
README.md, LICENSE, LICENZA.md, CREDITI.md
```

## Identificativi
- **Articoli**: `articoli/<id>.html`, dove `id` è il numero dell'articolo nel Joomla originale (`index.php?option=com_content&view=article&id=…`). I pochi testi della fase WordPress hanno id `wp-<slug>`.
- **Rubriche**: `categorie/c<id>.html`, con l'id della categoria Joomla. `c-1` raccoglie gli ultimi scritti WordPress, `c0` i testi senza categoria.
- **Documenti**: `documenti/testo/<gid>.html` e `documenti/file/<gid>-<nome>.<ext>`, dove `gid` è l'identificativo del componente DOCman del sito originale.
- **Temi**: `temi/<slug>.html`, slug ricavato dal nome normalizzato (senza accenti, minuscolo, trattini).

## Principi
- **Niente dipendenze esterne**: nessun framework, nessuna libreria, nessun font o script caricato da altri siti. Il sito deve funzionare fra vent'anni da una chiavetta.
- **Link relativi**: ogni pagina usa percorsi relativi, così funziona identica online, offline e in una sottocartella qualsiasi.
- **Nessun tracciamento**: niente cookie, analytics, pixel o pulsanti social che caricano script. I pulsanti di condivisione sono semplici link.
- **Pagine generate**: l'HTML si rigenera dai programmi in `sviluppo/`. Le correzioni durature vanno fatte lì (vedi [[Modificare i contenuti|Modificare-i-contenuti]]).
