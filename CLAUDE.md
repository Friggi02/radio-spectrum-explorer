# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Repo `Friggi02/ham-toolkit`, **pubblico**, GitHub Pages su https://friggi02.github.io/ham-toolkit/. La knowledge base di radio (diario, manuali, riferimenti, attrezzatura) sta nel repo privato accanto, `../radio-kb`.

- **Il sito è pubblico**: niente dati personali (nominativo, QTH, nomi, attrezzatura). Negli esempi si usano nominativi e località generici, il nominativo dell'utente si inserisce dall'interfaccia e resta nel `localStorage`.
- **Identità git**: commit con `andreafrigerio02@gmail.com` (account Friggi02), mai la mail di lavoro.

## Ham Toolkit

HTML/CSS/JS puro, nessuna build, nessun test, nessuna dipendenza. Serve un server statico (service worker e `fetch` di `bands.json` non funzionano da `file://`):

```bash
python -m http.server 8000   # dalla radice del repo, poi http://localhost:8000
```

La verifica visiva si fa col browser (Browser pane o skill `playwright-cli`). Push su `main` = pubblicazione (GitHub Pages dalla radice di `main`).

Struttura: ogni strumento è una cartella con il suo `index.html` self-contained; la home `index.html` è l'indice.

| Cartella | Strumento |
|---|---|
| `spettro/` | Radio Spectrum Explorer (dettagli sotto) |
| `codici-q/` | Codici Q e abbreviazioni CW: elenco con ricerca (codice + definizione, senza accenti), pagina flashcard (`#flashcard`) nei due sensi con le carte sbagliate che tornano nel mazzo, pagina alfabeto fonetico (`#alfabeto`) con tabella ed esercizio di spelling su nominativi casuali. Dati nell'array `Q` (`[codice, domanda, risposta, uso ham, gruppo]`, gruppi `top`/`std`/`aero`/`slang`/`cw`) e `ABC` |
| `dipolo/` | Calcolatore dipolo a mezz'onda: da frequenza (preset bande ham e ascolti SDR) e fattore k a lunghezza del braccio. Dice quanto estendere i telescopici del kit RTL-SDR (tolti i 2 cm interni, tabella di risonanza dalla guida del kit) e dove tagliare un dipolo in filo |
| `ruota/` | Gestore della ruota sui ponti: stazioni anche solo col nome, modificabili dopo (✎, con confronto QRZ e "Usa nome completo" per consolidare; la logica è in `makeAssist()`, condivisa tra modulo e modifica), nome mostrato sempre con cognome quando QRZ lo conosce, nominativo e nome separati, nome proposto da **QRZ XML API** (`xmldata.qrz.com`, CORS aperto, account gratuito; se il nome è scritto a mano la proposta QRZ va confermata con un bottone), pulsante "Entra in ruota" per il mio nominativo, drag & drop con card che segue il puntatore e le altre che scivolano (pointer events sulla `window`, perché spostare il nodo nel DOM fa perdere il pointer capture), turno corrente, "tocca a te tra N". Funziona offline tranne QRZ; stato, credenziali QRZ (password solo se "ricorda") e cache dei nomi in `localStorage` |

PWA: `manifest.webmanifest` + `sw.js` (service worker con cache **stale-while-revalidate**: le modifiche pubblicate si vedono dalla visita successiva) + `pwa.js` (registra il SW, incluso da ogni pagina) + `icons/` (PNG generati dallo stesso disegno di `icon.svg`). **Un nuovo strumento o un nuovo file** va aggiunto a `FILES` in `sw.js` (altrimenti non è disponibile offline), alle `shortcuts` del manifest e alla home; ogni pagina include `../manifest.webmanifest`, `../pwa.js` e il link `← Ham Toolkit`. **Stile unico in `base.css`**, incluso da tutte le pagine prima del loro `<style>`: token di colore chiaro/scuro (`--bg`, `--surface`, `--ink`, `--muted`, `--faint`, `--line`, `--line-strong`, `--accent` ambra, `--ok`/`--warn`/`--danger` con le varianti `-soft`), stondature (`--r-sm` 8, `--r` 10 per campi e pulsanti, `--r-lg` 12 per contenitori, `--r-pill`), spazi `--s1…--s5`, font `--font`/`--mono` e scala `--fs-2xs…--fs-xl`, più i componenti `.card`, `.btn` (`.primary`, `.ghost`, `.big`), `.field`, `.chip`, `h1` (titolo pagina: maiuscolo ambra), `h2` (etichetta di sezione), tabelle e `details`. **Nelle pagine niente colori, raggi, font o dimensioni scritti a mano**: solo token (eccezione: dimensioni "display" con `clamp()` per numeri e nominativi grandi). Lo spettro segue lo stesso tema anche nel canvas: `app.js` legge i token con `readTheme()` (oggetto `THEME`, funzione `font()`) e ridisegna quando il sistema cambia tema; i colori delle categorie restano quelli di `bands.json`.

Il service worker scarica i file con `cache: 'reload'` e riconvalida con `cache: 'no-cache'`, così non salva mai copie vecchie dalla cache HTTP del browser. Quando si rimuove un file, incrementare `VERSION` in `sw.js`.

### Radio Spectrum Explorer (`spettro/`)

- **Tutto il contenuto è data-driven da `bands.json`** (`meta`, `axis`, `categories` con colori, `bands`). Aggiungere/correggere bande = modificare il JSON, non `app.js`.
- Le bande sono una **lista piatta** con gerarchia via `parent`; la profondità determina il level-of-detail (le figlie compaiono zoomando). Ogni banda ha `scope` (`physics` / `world` / `europe` / `italy` → gruppi ITU / CEPT / PNRF), `source` con `authority` e `sourceTier` (`primary`/`secondary`): mantenere la citazione della fonte è un requisito del progetto.
- **Frequenze singole**: una voce con `freq` (Hz) al posto di `from`/`to` è un marcatore ● (riga dedicata in cima al gruppo + linea verticale). Compare quando la banda `parent` è larga almeno `MARKER_PARENT_PX`: il `parent` deve contenerla.
- `app.js` è un unico file con stato globale: la vista è `view = {min,max}` in **log10(Hz)**; `applyFilters()` produce `bands`/`markers` visibili da `allRanges`/`allMarkers` (filtri per ente e categoria); `computeLanes()`/`packGroup()` impacchettano le bande in corsie senza sovrapposizioni per gruppo di scope; `draw()` (via `scheduleDraw()` su rAF) ridisegna righelli (lineari sotto `LINEAR_TICKS_SPAN`), gruppi, bande, marcatori, scrollbar custom e cursore; `itemAt()` fa l'hit-testing (marcatori prima delle bande). Input con **pointer events** (mouse, touch, pizzico). Lo stato della vista vive nell'hash dell'URL (`writeHash()`/`readHash()`: `v`, `sel`, `f`, `hs`, `hc`, `mk`). Le costanti di layout (`PAD`, `LANE_MIN/MAX`, `MIN_BAND_PX`, …) sono in testa al file.
- `sdr.js` aggiunge al pannello dettagli il blocco "Ascolto con RTL-SDR + SDR++" (modo, banda, direct sampling, dipolo del kit) tramite `SDR.renderBlock(b)` in `renderPanel()`.
- La luce visibile usa `wavelengthToRGB()` per il gradiente reale (categoria con `gradient: true`).

