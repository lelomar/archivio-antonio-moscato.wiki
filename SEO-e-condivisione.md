# SEO, condivisione e dati strutturati

Generati da `sviluppo/seo.py` e `sviluppo/og.py` alla fine di ogni ricostruzione. L'indirizzo pubblico è la costante `BASE` in `seo.py`: **se pubblichi una copia altrove, cambiala**.

## In ogni pagina
- `<meta name="description">` specifica: estratto per gli articoli, testo dedicato per temi, anni e progetto;
- `<link rel="canonical">` verso l'indirizzo pubblico;
- **Open Graph** e **Twitter Card** (`summary_large_image`) con titolo, descrizione e immagine 1200×630;
- favicon SVG e icona per iOS;
- **JSON-LD** schema.org:
  - home: `WebSite` con `SearchAction` (`cerca.html?q={search_term_string}`), `about` → `Person` Antonio Moscato, `creator` → Leonardo Lomartire;
  - articoli: `Article` con data, sezione, lingua, parole chiave;
  - pagina del progetto: `Article` con autore Leonardo Lomartire e `about` Antonio Moscato (nascita, morte, Università di Lecce, Wikipedia);
  - documenti: `CreativeWork`; indici e rubriche: `CollectionPage`.
- pulsanti di condivisione (WhatsApp, Facebook, X, LinkedIn, Telegram, email, copia link) come **semplici link**, senza script dei social.

## File alla radice
- `sitemap.xml` con tutte le pagine;
- `robots.txt`;
- `llms.txt`: descrizione sintetica dell'archivio per i sistemi di intelligenza artificiale, con le pagine principali e le indicazioni per citarlo.

> Su un indirizzo `utente.github.io/progetto/` i motori **non leggono** il `robots.txt` di una sottocartella: la sitemap va inviata a mano in **Google Search Console** e **Bing Webmaster Tools**.

## Immagini di condivisione (`og.py`)
`og-archivio.png` (tutte le pagine) e `og-progetto.png` (pagina del progetto): fondo rosso, titolo in P052 (clone libero di Palatino), testi in Lato, istogramma dei testi pubblicati per anno. Generate a doppia risoluzione e ridotte a 1200×630. Richiedono Pillow e i font `fonts-urw-base35` e `fonts-lato`; i percorsi dei font sono in cima al file.

## Verificare le anteprime
Prima di condividere un link: [Sharing Debugger di Facebook](https://developers.facebook.com/tools/debug/) e [Post Inspector di LinkedIn](https://www.linkedin.com/post-inspector/). Servono anche a svuotare la cache se l'anteprima è vecchia.
