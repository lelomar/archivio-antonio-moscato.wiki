# Come è stato ricostruito

La cronaca tecnica del recupero, ottobre 2026.

## 1. Il punto di partenza
Il sito `antoniomoscato.altervista.org` era stato «archiviato» da Altervista per inattività: i contenuti esistevano ancora sui loro server, ma erano raggiungibili solo dal titolare dell'account. Restavano le **copie dell'Internet Archive** (Wayback Machine), raccolte tra il 2009 e il 2026.

Il sito aveva avuto due vite:
- **2009–2021: Joomla 1.5**, con il tema JA Purity II. Gli articoli stavano nel componente `com_content`, i saggi scaricabili nel componente **DOCman** (`com_docman`).
- **2021: WordPress** su Altervista, con una manciata di post, quasi tutti duplicati di articoli Joomla.

## 2. Lo scaricamento
Con [wayback-machine-downloader](https://github.com/StrawberryMaster/wayback-machine-downloader) (variante mantenuta dalla comunità) sono stati scaricati circa **12.700 file**, 1 GB, per oltre 56.000 catture.

Gli indirizzi con parametri (`index.php?option=…&id=…`) vengono salvati dal programma con un nome cifrato: `index__q<hash>.php`, dove `<hash>` sono i primi 12 caratteri dello **SHA-256 della query string decodificata**. A colpo d'occhio la cartella era illeggibile.

## 3. La mappa degli indirizzi (`mapurl.py`)
Rifacendo lo stesso calcolo per ognuna delle 56.351 righe dell'indice delle catture (`.cdx.json`), ogni file è stato ricollegato al suo indirizzo originale: **12.603 file su 12.705**. Da quel momento era possibile sapere che `index__q945637638b1b.php` era l'articolo 1871, *I maestri del terrorismo*.

## 4. L'estrazione (`extract.py`, `extract2.py`)
- **Articoli Joomla**: dal blocco `.contentheading` (titolo e link con l'id), `.createdate` (data in italiano, convertita in ISO) e `.article-content` (testo). Di ogni articolo esistevano più copie (pagina intera, versione stampabile, PDF generato): è stata scelta la più completa. Risultato: **2.931 articoli**, uno dei quali (id 2) era la pagina di accesso del vecchio sito («Effettuare accesso») ed è stato escluso subito: ne restano 2.930.
- **Rubriche e sezioni**: dai menu del sito, con il nome più frequente per ogni categoria.
- **DOCman**: dalle pagine `cat_view` (albero delle sezioni, titoli, descrizioni, date) e `doc_details`; i file veri da `doc_download`, riconosciuti dai primi byte (`%PDF`, `{\rtf`, `PK`, `D0 CF 11 E0`). Risultato: **247 documenti censiti, 173 recuperati**.
- **WordPress**: 72 post, di cui 62 già presenti come articoli Joomla. I 10 unici sono stati aggiunti in una rubrica a sé: 2.930 + 10 = **2.940 testi**.

## 5. Il recupero mirato dei documenti mancanti
Per i 74 documenti senza file, uno script (`recupero/recupera.py`) ha interrogato l'indice delle catture per **tutte** le versioni di ogni link di download e per la cartella `dmdocuments/`, provando fino a dieci copie per documento. Ne sono emersi **altri 7**. Uno di questi (gid 273) era però anch'esso troncato al primo megabyte. Per gli altri 67 l'Internet Archive non aveva mai salvato il file, solo la pagina che lo linkava. Di questi, 11 erano link a video e audio esterni: ne restavano 56 mancanti. Dopo la pubblicazione due di questi sono stati ritrovati grazie a un lettore, in copie dello stesso testo che non sono il file originale (versione 1.2.2): restano **54 documenti mancanti**. Il conto completo: 173 + 7 + 2 = **182 documenti nell'archivio**, di cui 170 integri, 10 incompleti e 2 copie fornite dai lettori; 54 + 11 = **65 assenti**; in tutto 247.

**Dieci file** recuperati (nove nella prima ricostruzione, uno nel recupero mirato) pesano esattamente 1.048.576 byte: sono stati troncati al primo megabyte al momento dell'archiviazione. Non si sono potuti riparare e sono segnalati come incompleti. Nel catalogo lo stato del file (integro, incompleto, mancante, audio/video) e il modo del recupero (prima ricostruzione, recupero mirato) sono due campi distinti.

## 6. La pulizia dell'HTML (`build.py`)
- rimossi script, moduli di condivisione (AddThis, Tweet), iframe dei social; i video incorporati diventano link;
- eliminati stili e font di Word, conservando solo allineamenti e rientri;
- **riscritti tutti i link interni**: articolo → `articoli/<id>.html`, categoria → pagina rubrica, documento → pagina di lettura o file, ricerche del vecchio sito → ricerca interna; i link a pagine non recuperate puntano alla Wayback Machine e sono segnati con ↗;
- rimossi i link `file:///C:/…` lasciati dalle note di Word.

## 7. La conversione dei documenti
I DOC, DOCX e RTF sono stati convertiti in HTML con **LibreOffice**, i PDF in testo con **pdftotext**: 170 documenti hanno così una pagina di lettura e il loro testo entra nella ricerca (circa 1,5 milioni di parole).

## 8. Temi e collegamenti
Le parole chiave (`meta keywords`) che Moscato assegnava a ogni articolo sono diventate un indice di temi. Le varianti dello stesso nome sono state unite a mano (circa 80 fusioni in `temi_alias.json`: Trotsky/Trotskij, USA/Stati Uniti, Bergoglio/Papa Francesco…). I **testi correlati** di ogni articolo si calcolano sui temi in comune, pesati con l'IDF, con un piccolo bonus per la stessa rubrica e una penalità per la distanza negli anni.

## 9. La generazione (`build2.py`)
Produce tutte le pagine, gli indici per la ricerca, le immagini di condivisione (`og.py`) e i metadati per motori di ricerca e social (`seo.py`). Una ricostruzione completa richiede circa 40 secondi.

## 10. Verifica
Dopo ogni ricostruzione: controllo di tutti i link interni (zero rotti su circa 3.900 pagine) e test automatico della ricerca e delle pagine principali in un browser simulato (jsdom).

Il lavoro tecnico è stato svolto da Leonardo Lomartire con l'assistenza di Claude (Anthropic).

## 11. Revisione di qualità (26 ottobre 2026)
Un controllo su tutti i testi ha portato a togliere **12 pagine**: 6 pagine di servizio del vecchio Joomla senza contenuto (ricerca interna, traduttori automatici, accesso, iscrizione alla newsletter) e 6 articoli pubblicati due volte con lo stesso testo. I vecchi indirizzi restano validi e rimandano alla pagina giusta. Sono stati eliminati anche i residui di formattazione di Word visibili nel testo e i pulsanti di condivisione copiati da altri siti. Gli articoli passano così da 2.940 a **2.928** (in tutto le pagine di servizio escluse sono 7, contando quella di accesso).

## 12. Un testo recuperato in seguito (28 ottobre 2026)
L'articolo 12, «Benvenuti!», la lettera con cui Moscato presentava il sito nella home page (firmata «Recanati 1 febbraio 2016»), non era stato estratto: la sua pagina non ha l'intestazione standard degli articoli Joomla. È stato recuperato dalla stessa copia della Wayback Machine con `sviluppo/estrai_aggiunti.py`, che ne conserva il testo senza modifiche e documenta ciò che è stato escluso (l'intestazione vuota del modulo «Ultimi articoli inseriti» e i pulsanti di condivisione). La data di creazione (16 giugno 2009) viene dai metadati della stessa pagina importata nel blog WordPress. Gli articoli passano a **2.929**; la lettera è riprodotta per intero nella home dell'archivio, con il rimando alla sua scheda.

Contestualmente è stata migliorata l'accessibilità: link «Salta al contenuto», contorno visibile per la navigazione da tastiera, contrasto dei testi secondari portato oltre la soglia WCAG AA (4,5:1), lingua spagnola dichiarata sui 110 articoli in spagnolo, testo alternativo su tutte le immagini, annunci della ricerca per i lettori di schermo, rispetto dell'impostazione «riduci movimento».
