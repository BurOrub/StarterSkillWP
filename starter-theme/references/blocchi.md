# Blocchi del tema (plugin Orub Blocks, in React)

Categoria "Starter" nell'inserimento blocchi. I blocchi sono nel plugin **Orub Blocks** (`wp-content/plugins/starter-blocks/`), una cartella per blocco in `blocks/<nome>/` con `block.json`, `fields.json` (elenco dei campi) e `render.php`. Un solo componente React (`src/engine.jsx`) disegna il pannello di ogni blocco dai suoi `fields.json`: matita nella barra del blocco → finestra con schede, ripetitori, foto, gallerie, link, icone; "Avanzate" anche nella colonna a destra. Il blocco compare nel contenuto come `<!-- wp:starter-theme/<nome> {"name":…,"data":{campo:valore,"_campo":"field_key"}} /-->`. Il tema figlio può avere i suoi in `blocks/`.

## Elenco e campi (`name` dei campi)

| Blocco | Campi |
|---|---|
| `intestazione-pagina` | occhiello, titolo (H1; `<em>` per il corsivo colorato), testo, **posizione_testo** (`sotto` default / `destra`) |
| `hero-media` (Hero con foto e video) | occhiello, titolo, testo, cta_primaria, cta_secondaria, clienti (foto), clienti_testo, foto, etichetta_foto + colore, video, copertina_video, etichetta_video + colore |
| `hero-slideshow` | immagini (1–6), titolo (H1) + `titolo_tag`, testo, durata (secondi, 0 = non cambia), zoom, navigazione (frecce e barrette), fuoco_y (punto focale verticale %). Foto a tutta altezza con dissolvenza e zoom lento; testo in basso a sinistra, frecce a destra. Senza pulsanti né video (per quelli `hero-slider`). Helper in `inc/block-helpers.php` (`starter_slideshow_*`), JS `initHeroSlideshow()`, CSS `.hero-slideshow*` con variabili `--hss-edge`, `--hss-filter`, `--hss-bg` |
| `hero-split` | occhiello, titolo, testo, cta_primaria, cta_secondaria, foto, lato_foto |
| `hero-slider` | immagini (1–6, **foto o video**: un solo elemento = nessuna animazione, un video singolo gira in ciclo), occhiello, titolo, testo, link, **link_2** (secondo pulsante facoltativo), durata |
| `hero-video` | video (mp4/webm), copertina, occhiello, titolo, testo, link, **link_2** |
| `striscia-valori` | voci (icona, titolo) |
| `sezione-affiancata` | occhiello, foto (1–2), formato, lato, sfondo + **testo scritto con blocchi Gutenberg** (InnerBlocks) |
| `testo-affiancato` | lato_media, sfondo, livello, occhiello, titolo, testo, checklist, citazione, link, immagini |
| `sezione-voci` | layout (`numerato`/`card`/`icone`/`passi`), sfondo, livello, occhiello, titolo, testo, link, voci (titolo, testo, icona, link), cta |
| `elenco-servizi` | voci (ancora, icona, occhiello, titolo, etichetta menu, testo, foto, elenco con spunte, pulsante + stile): menu laterale che segue lo scroll, barra di icone su mobile |
| `slider` | Slider singolo o carosello: gallery di immagini e video mp4/webm (didascalia = quella del file), tipo, larghezza (misura del sito / tutto schermo), immagini visibili desktop/tablet(≤1100)/mobile(≤640), distanza in px, anteprima delle vicine (px), proporzione, frecce (sull'immagine / sopra / sotto) + stile (4 pulsanti), paginazione (puntini / contatore / barra), autoplay, ricomincia, didascalie, angoli. Classi `.slider-block*`, JS `initSliders()` |
| `missione-visione` (Due riquadri) | voci (occhiello, titolo, testo) |
| `team` | occhiello, titolo, testo, voci (foto, nome, ruolo, bio) |
| `progetti` | Elenco dei progetti del Portfolio: visualizzazioni `classica` / `masonry` / `blocchi` (3 schemi) / `sfalsata` / `elenco` (3 versioni) / `vetrina` / `slider` (4 versioni) / `carosello` (3 versioni), con schede Layout, Titolo, Categorie, Filtri, Animazioni, Avanzate; i campi si mostrano per visualizzazione. Dettagli in `references/portfolio.md` |
| `elenco-immobili` (Immobili — Elenco) | occhiello, titolo, testo (intestazione di pagina + filtri e griglia) — modulo Immobili |
| `immobili-mappa` (Immobili — Mappa) | occhiello, titolo (tag e dimensione), testo, link; filtro (contratto, tipologia, stato_lavori, zona, nessuno), tendina_zona/tipologia/stato_lavori/contratto, stile (chiara, colorata, scura), altezza, larghezza, raggruppa, colore_1…4 — modulo Immobili; servono i campi `posizione` ("lat,lng") e `posizione_tipo` (punto, zona) negli immobili |
| `immobili-in-evidenza` (Immobili — In evidenza) | occhiello, titolo, testo, link — 3 immobili con Evidenza "In evidenza home" — modulo Immobili |
| `immobili-hero-home` (Immobili — Hero home) | occhiello, titolo, testo, cta_primaria, cta_secondaria — immobile con Evidenza "Hero home" — modulo Immobili |
| `progetto-testo` | occhiello, titolo, testo (paragrafi separati da riga vuota), disposizione (`affiancato`/`centrato`) — schede del Portfolio |
| `progetto-media` | colonne (1/2/3), proporzione, elementi (tipo `immagine`/`video`, immagine, video, copertina, didascalia) — schede del Portfolio |
| `progetto-crediti` | titolo, voci (ruolo, nome, **link** facoltativo al sito del collaboratore) — schede del Portfolio |
| `progetto-testata` | Solo anteprima nell'editor (non inseribile, bloccato, non si salva): mostra copertina, titolo e dati del progetto presi dai dettagli — schede del Portfolio |
| `recensioni` | occhiello, titolo, link, voci (nome, testo, data), video |
| `elenco-sfondo` | Nomi grandi uno sotto l'altro: la voce attiva cambia lo sfondo con la copertina o il video. tipo (Portfolio, Immobili, Articoli, ogni CPT pubblico), quali (tutti, per categoria, a mano), numero, ordine, immagine_riserva, link; titolo_tag e titolo_dimensione, colori, maiuscolo, etichetta; sottotitolo_mostra con tag e dimensione; animazione (dissolvenza, tendina, segui), velo, altezza, allineamento, lineetta. Sfondo iniziale (nessuna voce accesa): sfondo_iniziale colore (della palette, senza velo) o immagine; mai la copertina di una voce. Sotto il nome: etichetta (categoria, zona…) sempre visibile o solo al passaggio (etichetta_mostra), con la descrizione di fianco su una riga. Con il mouse la voce si accende solo sul testo e uscendo si torna allo stato iniziale; il posto del sottotitolo è sempre riservato (l'elenco non si muove mai). In cima alla pagina vale come hero e stampa un H1 nascosto |
| `ultimi-articoli` | occhiello, titolo, testo, link, categoria, numero |
| `prodotti-in-evidenza` | occhiello, titolo, testo, link, sorgente (`evidenza/venduti/recenti/categoria/scelti`), categoria, prodotti, numero |
| `instagram` | occhiello, titolo, account, link, foto |
| `contatti` | occhiello, titolo, shortcode_form (Contact Form 7) + recapiti dalle opzioni Footer |
| `mappa` | indirizzo, pulsante |

## Regole SEO dei titoli (importante)

- **Prima sezione di una pagina**: l'**occhiello** (con la parola chiave) è l'**H1** piccolo (`<h1 class="…__eyebrow eyebrow">`) e il titolo grande scende a **H2** (`starter_page_header_titles()`; hero-slider con occhiello). Senza occhiello il titolo è l'H1.
- **Sezioni successive**: con occhiello, l'occhiello è **H2** e il titolo **H3**; senza occhiello il titolo è H2. Usa sempre `starter_section_heading_tags( $has_eyebrow, $livello )` per ottenere i tag; per il blocco "intestazione di sezione" centrato usa `starter_block_head( $titolo, $testo, $occhiello )`.
- **`sezione-affiancata`**: il titolo lo scrive l'utente come blocco Intestazione di Gutenberg, quindi l'occhiello è un semplice `<p class="eyebrow">` e l'H2 resta quello scritto a mano.
- **Una sola H1 per pagina.** Un blocco che può comparire in mezzo alla pagina (hero-video) non usa H1.
- **Occhiello e titolo vicini**: nessuno spazio in mezzo (come nell'intestazione di pagina). Dentro `.section-head__text` la regola è `.eyebrow + h2/h3 { margin-top: -14px }` per annullare il `gap`.

L'elenco completo dei blocchi con la descrizione e i nomi dei campi è anche su GitHub: `BLOCCHI.md` nel repository StarterBlocksWP (si rigenera dai file `block.json` e `fields.json`).

## Creare un nuovo blocco

1. Cartella `blocks/mio-blocco/` nel plugin (o nel tema figlio). `block.json`: `name` (`starter-theme/mio-blocco`), titolo, icona, keywords, `supports`.
2. `fields.json`: elenco dei campi. Tipi: `text`, `textarea`, `number`, `select`, `button_group`, `true_false`, `link`, `image`, `file`, `gallery`, `starter_icon`, `repeater` (anche annidato), `taxonomy`, `relationship`, `url`, `email`, `wysiwyg` (area di testo con HTML), `message`, `tab` (schede). Ogni campo: `key` (unica, `field_…`), `name`, `label`, e se serve `choices`, `default_value`, `return_format`, `conditional_logic` ([[{field: key, operator: '==', value}]], gruppi esterni = OR, regole interne = AND). Per i pulsanti il campo stile ha chiave `field_btn_…` (scelte lette dal tema); `sfondo_sezione` e `classi_custom` in una scheda "Avanzate" in fondo. Blocco con testo libero dentro: `"starterInner": {"template": [...]}` in `block.json` e `$content` nel render.
3. `render.php`: campi con `starter_bf( 'nome' )` (non `get_field`); un campo mai salvato vale `null`: non trattarlo come stringa vuota senza controllare. Esci con `starter_block_placeholder( ! empty( $is_preview ), 'messaggio' )` se mancano i dati; tag dei titoli da `starter_section_heading_tags()`, pulsanti con `starter_link_attrs()` + `starter_flip_text()`. Disponibili `$block` (array con `id`), `$content`, `$is_preview`.
4. Pagine di esempio: aggiungi il blocco a `starter_pg_keys()` in `inc/starter-pages.php`.
5. CSS in `starter.css` con un prefisso già previsto dai bucket (o aggiungi il prefisso in `tools/build.js`). `npm run build`. Il plugin si ricompila con `sh build.sh` (esbuild del tema); `build/` va committato.
6. Hero che rende trasparente l'header: aggiorna `starter_body_class_has_hero()`.
7. **Verifica sempre**: (a) HTML del blocco su una pagina reale (confronto prima/dopo, ignorando id casuali); (b) nell'editor la matita apre la finestra e ogni interruttore/scelta mostra solo i campi giusti e nasconde gli altri (le `conditional_logic` funzionano: non devono regredire); (c) spazi: ogni campo ha 8–16px sopra e sotto, nessun campo attaccato al bordo del suo riquadro; (d) anteprima nell'editor (`CSS/gutenberg.css`).
8. **Campi di un tipo di contenuto** (Portfolio, Immobile, termini): JSON in `meta/<nome>.json` (`object`: `post_type` o `taxonomy`, `name`, `title`, `fields`). Riquadro nella schermata di modifica, meta con i nomi dei campi; nel tema si legge con `starter_field( 'nome', $id )` (`'term_12'` per i termini). Valori iniziali di un contenuto nuovo: filtro `starter_meta_initial`; valore in uscita: `starter_meta_value`.

## Pulsanti dei blocchi

- **Campo `link`**: valore `{title, url, target, icon}`. `icon` assente = freccia predefinita (blocchi vecchi), `''` = nessuna icona, altrimenti il nome nella libreria icone. In render: `starter_link_title( $link )`, `starter_link_attrs()`, `starter_link_icon( $link, $default )` (`inc/block-helpers.php`). Il pannello React mostra testo, indirizzo, apertura e icona; Orub Live ha la stessa finestrella.
- **Pulsanti nativi di Gutenberg**: attributo `starterIcon` sul blocco `core/button` (plugin: `src/button-icon.jsx`, `inc/button-icon.php`, anteprima in `CSS/gutenberg.css`); Orub Live lo modifica dal sito (`clean_link` con `icon`, `core/button` salva `starterIcon`).

- Tutti i pulsanti sono `.button`: primario `button` (o `button button--light` nella hero), secondario `button button--outline`, su sfondo colorato `button button--on-accent`. Niente più `pill-button`. L'hover riempie dal basso con `--color-accent-cta` e il testo diventa **nero** (`--color-text`). Il testo del pulsante passa da `starter_flip_text()` (effetto "flip").
- Doppia CTA nelle hero: `link` + `link_2` dentro `.hero-slider__actions` (flex con gap, a capo su mobile). Il secondo compare solo se compilato; su fondo scuro è outline chiaro (`.hero-slider .button--outline`).

## Blocchi core di Gutenberg usati dal generatore

Il generatore scrive anche blocchi core (Gruppo, Intestazione, Paragrafo, Pulsanti, **Copertina con parallasse**). **Il markup salvato deve essere identico a quello che WordPress si aspetta**, altrimenti nell'editor il blocco risulta "contiene contenuto imprevisto o non valido". Per la Copertina con immagine di sfondo in parallasse l'ordine corretto è: `div.wp-block-cover` → `div.wp-block-cover__image-background` (senza `role`) → `span[aria-hidden].wp-block-cover__background` con `has-background-dim-70` (la dimRatio è a passi di 10) → `div.wp-block-cover__inner-container`. Se cambia la versione di WordPress, ricontrolla (vedi "validazione blocchi" in `test-build-deploy.md`).

## Tag HTML di occhiello e titolo (SEO)
Ogni modulo con "Occhiello" e/o "Titolo" ha, subito sotto, i selettori **Tag HTML dell'occhiello** e **Tag HTML del titolo**: Automatico (default), H1–H6, span, p. "Automatico" lascia la gerarchia calcolata dal tema (`starter_section_heading_tags()`), quindi i contenuti esistenti non cambiano. I selettori sono due campi `occhiello_tag` e `titolo_tag` (select, scelte da `starter_heading_tag_choices()`) da mettere in `fields.json` subito dopo occhiello e titolo; nel render si usa `starter_heading_tag( 'occhiello'|'titolo', $tag_automatico )` o `starter_section_heading_tags()`.

## Dimensione dei titoli: regola per i blocchi nuovi
**Regola fissa (Denis, 2026-12-18): ogni titolo o sottotitolo di un blocco nuovo ha sempre DUE campi, uno accanto all'altro:**
1. **Tag HTML** (`*_tag`): Automatico, H1–H6, span, p. Nel render `starter_pick_tag( starter_bf( 'x_tag' ), 'h2' )`.
2. **Dimensione** (`*_dimensione`): solo le misure già presenti nel tema (Titolo grande, Titolo 1–6, XXL, XL, Grande, Media, Piccola). Le `choices` si copiano da `titolo_dimensione` di `blocks/elenco-sfondo/fields.json`; nel render la classe la dà `starter_font_size_class( $valore )`.

Tag e dimensione sono indipendenti (un H3 può essere grande come un H1). **Mai** creare misure nuove, `font-size` nel CSS del blocco o campi in px. Se un blocco nasce senza questi due campi non è finito.

## Contatti
Il blocco ha il suo elenco **Recapiti** (icona + testo; email e numeri diventano link da soli). Se è vuoto usa i recapiti di Opzioni → Footer.

## Testi dei blocchi: formattazione
I testi scritti nei blocchi si stampano con `starter_inline()` (non con `esc_html()`): ammette grassetto, corsivo, sottolineato, a capo e link, niente altro HTML. In un nuovo blocco usare sempre `starter_inline()` per titoli, occhielli, testi e voci. I pulsanti (`starter_flip_text()`) restano testo semplice.
