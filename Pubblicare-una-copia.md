# Pubblicare una propria copia

Più copie esistono, più è difficile che questi testi spariscano di nuovo. Ripubblicare l'archivio è incoraggiato, **gratuitamente, senza scopo di lucro e mantenendo i crediti** (vedi [[Crediti e licenze|Crediti-e-licenze]]).

## GitHub Pages
1. Premi **Fork** sul [repository](https://github.com/lelomar/archivio-antonio-moscato).
2. Nel fork: **Settings → Pages → Build and deployment → Deploy from a branch → `main` / `(root)` → Save**.
3. Dopo qualche minuto: `https://<tuo-utente>.github.io/archivio-antonio-moscato/`.
4. In `sviluppo/seo.py` cambia `BASE` con il tuo indirizzo e rigenera, così canonical, sitemap e anteprime puntano alla tua copia.

Il sito pesa circa 170 MB, ben sotto il limite di 1 GB di GitHub Pages; nessun file supera i 25 MB.

## Altri hosting statici
Basta caricare l'intera cartella: non servono PHP, database o configurazioni. Per **Netlify** e **Cloudflare Pages** usa i loro strumenti da riga di comando (`netlify deploy --prod --dir .`, `npx wrangler pages deploy .`): il caricamento trascinando la cartella ha limiti sul numero (circa 4.000 file qui) e sul peso.

## Un dominio proprio
Con GitHub Pages: **Settings → Pages → Custom domain**, poi un record `CNAME` dal tuo dominio verso `<utente>.github.io`. Aggiorna `BASE` in `seo.py`.

## Supporto fisico
Copia la cartella su chiavetta, DVD o disco; indica di aprire `index.html`. Per le biblioteche è utile allegare il file `LEGGIMI.txt`.

## Deposito nell'Internet Archive
Comprimi la cartella in ZIP e caricala su https://archive.org/create come oggetto a sé (collezione *Community Texts* o *Opensource Media*), con titolo, descrizione, autore e licenza. È la copia di sicurezza più durevole. La copia ufficiale è qui: https://archive.org/details/archivio-antonio-moscato
