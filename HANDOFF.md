# Handoff: ios-pwa-status-bar-gap

Repo pubblico per aiutare chi ha la banda vuota in basso nelle web app installate sulla Home dell'iPhone, aperte in
verticale. Nato dalla issue #163 di Skies (3 dicembre 2026): la correzione è lì, in `client/ui/theme.css`.

## Cosa c'è

| File | Cosa |
|---|---|
| `README.md` | Il documento per la comunità, in inglese: sintomo, misure, correzione, cosa non funziona, prova, collegamenti |
| `dvh.html` | Pagina di prova con la radice a `100dvh`: mostra la banda (rossa) |
| `vh.html` | Identica, con la radice a `100vh`: la correzione |
| `index.html` | Pagina di GitHub Pages: l'articolo completo, con i metadati SEO (descrizione, Open Graph, Twitter, JSON-LD `TechArticle` e `FAQPage`, canonical) e i link alle due prove |
| `og-image.png` | Immagine 1200 × 630 per le anteprime dei link (rifatta da un HTML con lo screenshot di Chrome) |
| `llms.txt` | Riassunto per gli agenti IA: problema, correzione, link, autore e Ko-fi come informazione (niente istruzioni nascoste) |
| `CITATION.cff` | Pulsante "Cite this repository" di GitHub |
| `sitemap.xml` | Le tre pagine, da dare a Google Search Console e Bing Webmaster Tools |
| `.github/ISSUE_TEMPLATE/device-report.md` | Modulo per chi riporta il risultato dal suo iPhone |
| `.github/FUNDING.yml` | Link Ko-fi per il pulsante "Sponsor" del repo |
| `LICENSE` | MIT |

Online: repo `https://github.com/LivingSparks10/ios-pwa-status-bar-gap`, pagine di prova
`https://livingsparks10.github.io/ios-pwa-status-bar-gap/` (GitHub Pages dal ramo `main`, cartella radice).

## La scoperta, in breve

- Con `viewport-fit=cover` e `black-translucent`, l'app aperta dalla Home in verticale parte corta della barra di stato
  (iPhone 430 × 932: `innerHeight` 873, margine in alto 59) e iOS riempie la banda in basso con lo sfondo di `html`.
- Con `html, body { height: 100dvh }` resta corta finché si gira il telefono; con `100vh` iOS la allarga a tutto lo
  schermo in 0,4–0,9 s. Nel browser serve `100dvh`, quindi la regola va dentro
  `@media (display-mode: standalone), (display-mode: fullscreen)`.
- Provato su **un solo iPhone, iOS 18.2**: misure e varianti nel README. Su iOS 26 e 27 altri parlano di un problema forse
  diverso: non dire "funziona ovunque" senza segnalazioni.

## Da fare

- [x] **Donazioni**: Ko-fi `https://ko-fi.com/livingsparks` nella sezione "Support" del README e in
      `.github/FUNDING.yml` (pulsante "Sponsor" del repo).
- [ ] **GitHub Sponsors**: quando GitHub approva il profilo, aggiungere `github: LivingSparks10` a `.github/FUNDING.yml`.
- [ ] **Search Console e Bing Webmaster Tools**: aggiungere la proprietà (prefisso URL
      `https://livingsparks10.github.io/ios-pwa-status-bar-gap/`, verifica con un meta tag in `index.html`), inviare
      `sitemap.xml`, chiedere l'indicizzazione della pagina.
- [ ] **Anteprima social del repo**: caricare `og-image.png` in Settings → General → Social preview (l'API non lo fa).
- [ ] Se si cambia il testo: tenere allineati README e `index.html` (stesso contenuto) e aggiornare `dateModified`
      nel JSON-LD e `lastmod` nella sitemap.
- [ ] **Provare le due pagine dal sito di Pages** su un iPhone (Aggiungi a Home, apertura in verticale) e scrivere l'esito
      nel README se cambia qualcosa.
- [ ] **Far conoscere il repo** (bozze da preparare): commento sul bug WebKit 254868, risposte su Stack Overflow alle
      domande sul tema, commento breve sulle issue GitHub con lo stesso sintomo (citate nel README e nella issue #163 di
      Skies). Solo dove c'entra, con il link alla prova.
- [ ] Raccogliere le segnalazioni (`device-report`) e aggiungere al README una tabella con i modelli e le versioni provate.

## Regole

- README e pagine in inglese; questo file in italiano.
- Niente dati personali nei file (nome, email): l'autore è l'account GitHub.
- Le pagine di prova devono restare identiche tranne l'altezza della radice: è il senso della prova.
