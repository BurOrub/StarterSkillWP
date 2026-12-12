# Opzioni del tema (Customizer)

Pannello **Aspetto → Personalizza → Opzioni** (`starter_options`). Le opzioni sono `theme_mod` con prefisso `starter_`.

## Sezioni

- **Identità del sito** (nativa): logo, icona sito, logo chiaro per header trasparente e footer.
- **Generale**: commenti, larghezza contenuti, **Bordi del sito** (angoli di card, tab, immagini, riquadri e campi: tutto segue questa scelta, tranne i pulsanti; carrello/cassa fissi a 4px), animazioni (**caricamento delle pagine**: nessuno / dissolvenza / tenda dal basso con testo, percentuale, nome del sito o logo, colori; scroll fluido Lenis), SVG come vettori, **allineamento della paginazione** (vale per tutti i CPT), social (7 URL + 5 icone SVG personalizzate), briciole di pane (stile inline o barra), WhatsApp.
- **Tipografia**: Font 1 e 2 (di sistema o Google), Font 3 e 4 caricati dall'utente (varianti peso/stile, TTF/WOFF/WOFF2…), "Applica a" H1–H6/Body.
- **Colori**: sfondo e testo, colore principale e secondario (con "Applica a" titoli), pulsante principale e secondario, pulsante Menu mobile, form newsletter del footer, icone social, link, tag. I colori sono "Colori con nome" (slot) risolti da `starter_resolve_named_color()`.
- **Stile testi**: dimensioni di display, title-1…5, eyebrow, x-large…small, button per desktop/tablet/mobile (variabili `--wp--preset--font-size--*`).
- **Pulsanti**: arrotondamento, maiuscolo, **dimensione** (più piccola/standard…) e **padding** personalizzato, 4 varianti (Pieno 1/2, Contorno 1/2) con colori a riposo e hover.
- **Header**: versione (Standard/Centrato/Ridotto/**Pillole**: senza sfondo, menu e icone in pillole con gli angoli di "Bordi del sito", niente social, solo icone shop; **Essential** (`transparent`): trasparente sopra la hero, chiaro e sottile scorrendo, menu a tutto schermo sotto gli 820 px, logo chiaro dal campo "Logo per l'header trasparente"), flottante, tutta larghezza, CTA, stile icone (con bordo/semplici/strette), ordine social/icone, divisore, ricerca, preferiti, logo allo scroll (uguale/più piccolo/icona), sottomenu col click.
- **Footer**: stile 1–6 (6 = lineare) e **costruttore a zone** (`inc/footer-builder.php`, theme mod JSON `starter_footer_builder`): ogni stile ha zone (colonne/righe) in cui si scelgono i componenti da un menu a tendina (testo, logo, logo gigante, menu, link, contatti, social, form/shortcode, immagine, sedi, copyright, link legali). Restano campi comuni: Contatti (voci), copyright con `{anno}` e `{sito}`, link Privacy/Cookie/Termini/Credits. I vecchi campi (Colonna testo, Frase grande, Sedi, Spazio libero, pagamenti, Mostra i social) non hanno più un controllo: sono solo i valori di partenza delle zone non modificate. Un footer del tema figlio ottiene il costruttore dichiarando le sue zone con il filtro `starter_footer_style_slots`.
- **Blog**: colonne 1–4, ultimo articolo in evidenza, tag, categorie, aside, autore, correlati.
- **Moduli (CPT)** (`inc/modules.php`): un interruttore per modulo (Portfolio, Immobili…), tutti spenti di partenza; spento = file non caricato, pagina del modulo in bozza. Nuovo modulo = una voce in `starter_modules()`.
- **Immobili** (`inc/modules/immobili/`, solo con il modulo acceso): shortcode del modulo "Richiedi informazioni".
- **Portfolio** (`inc/portfolio.php`, solo con il modulo acceso): dati nella testata del progetto, "Altri progetti" (categorie, riassunto e cliente, proporzione, animazione logo, video hover: prefisso `starter_portfolio_rel_*`) e **Passaggio tra i progetti** (`starter_portfolio_single_*`). L'elenco non ha opzioni qui: è il blocco `progetti` in una pagina. Nessun archivio del CPT. Vedi `portfolio.md`.
- **Shop** (solo con WooCommerce): filtri, colonne, card, avviso negozio in test, preferiti.

## Header e footer propri di un sito (dal tema figlio)

Il tema figlio può aggiungere una versione di header o di footer con tre filtri del padre: `starter_header_style_choices` e `starter_footer_style_choices` (`slug => nome`, compaiono nei menu di Personalizza) e `starter_header_style_layout` (da quale delle quattro disposizioni parte l'header). Il footer è un file `template-parts/footer/footer-{slug}.php` **nel figlio**; l'header si disegna nel `style.css` del figlio sulla classe `body.header-style-{slug}`. Nel codice leggi la versione in uso con `starter_header_style()`, `starter_header_layout()` e `starter_footer_style()` (con ripiego se la versione non esiste più). Esempio pronto: `esempi/header-footer-propri/` del figlio.

## Antispam: Cloudflare Turnstile (`inc/turnstile.php`)

Opzioni → Generale → Antispam. **Le due chiavi si inseriscono una volta sola** (`starter_turnstile_sitekey`, `starter_turnstile_secret`, quest'ultima campo password): al salvataggio il tema le copia in Contact Form 7 (`WPCF7::update_option( 'turnstile', array( sitekey => secret ) )`, hook `customize_save_after`), quindi i moduli le usano senza altri passaggi. Se i campi del tema sono vuoti e le chiavi sono già in CF7, un'importazione **una tantum** (`admin_init`, opzione `starter_turnstile_imported`) le porta nel tema; non si ripete e non sovrascrive chiavi già presenti.
- `starter_turnstile_login`: protegge `wp-login.php` (accesso, registrazione, password dimenticata). **Regola anti-blocco: senza entrambe le chiavi nel tema non mostra e non controlla niente** (le chiavi di CF7 da sole non bastano). Se Cloudflare non risponde o la chiave segreta è sbagliata lascia passare (`starter_turnstile_verifica()`); XML-RPC, REST e WP-CLI non sono toccati. Spegnimento di emergenza: `define( 'STARTER_TURNSTILE_LOGIN_OFF', true );` in wp-config.php. Rischio residuo: una chiave del *sito* sbagliata non si scopre dal server (il riquadro dà errore, nessun token, accesso bloccato): dopo averla inserita, provare l'accesso da una finestra privata prima di uscire.
- `starter_turnstile_orders`: Turnstile anche sugli ordini WooCommerce (`inc/checkout-turnstile.php`); dopo l'attivazione fare un ordine di prova con ogni metodo di pagamento.
- Prove in locale: chiavi di Cloudflare per i test, chiave del sito `1x00000000000000000000AA` + segreta `1x0000000000000000000000000000000AA` (passa sempre), segreta `2x0000000000000000000000000000000AA` (fallisce sempre), token `XXXX.DUMMY.TOKEN.XXXX`.
- Trappola Personalizza: si salvano solo le impostazioni *modificate*; un valore di partenza non basta a farle comparire nel database.

## Installazione, aggiornamenti e compatibilità

- **Cartella del tema**: il figlio cerca il padre in `starter-theme` (`Template: starter-theme`). Lo zip di *Code → Download ZIP* di GitHub crea `StarterThemeWP-main`: il figlio dice "Non si trova il tema genitore". Si installano gli zip delle **Releases** (`starter-theme.zip`, prima il padre, poi il figlio). Se il padre è attivo da solo con la cartella sbagliata, `inc/folder-fix.php` mostra il pulsante *Correggi il nome* (rinomina la cartella, copia le impostazioni `theme_mods_*`, aggiorna `template`/`stylesheet`; rifiuta se `starter-theme` esiste già o la cartella non è scrivibile).
- **Aggiornamenti da GitHub** (`inc/updater.php`): la notifica compare se l'ultima Release ha un tag più alto di `Version:`. Il tag `vX.Y.Z` deve essere uguale a `Version:` di `style.css`; l'automazione di GitHub crea lo zip.
- **Compatibilità** (`inc/compatibility.php`): dopo aver provato il tema su una nuova versione di WordPress o WooCommerce si alza il numero (maggiore.minore) in `starter_compat_tested()`.

## Aggiungere un'opzione

1. Registrala in `inc/customizer-extra.php` (o nella sezione giusta di `functions.php`) con `add_setting` + `add_control`; sanitizzazione adeguata (`sanitize_text_field`, `esc_url_raw`, checkbox → bool, select → whitelist).
2. **Default** accanto all'uso (`get_theme_mod( 'starter_x', default )`) o in una funzione `*_defaults()`; mai due default diversi per la stessa opzione.
3. **Descrizione di una riga** che dice a cosa serve e cosa cambia, scritta per un non sviluppatore.
4. Se produce CSS, usa `body_class` (es. `icons-boxed`, `logo-scroll-icon`) o una variabile CSS inline; niente stile scritto nell'opzione.
5. Se influenza il layout, controlla header/footer in tutte le versioni e a 390px.

## Valori che spesso servono nei test

`starter_header_style`, `starter_footer_style` (`style-1`…`style-6`), `starter_footer_builder` (JSON delle zone modificate), `starter_preloader` (`none|dissolvenza|tendina`), `starter_portfolio_single_transition` (`nessuna|cover|tendina|dissolvenza`), `starter_header_scroll_logo` (`none|small|icon`), `starter_header_show_search`, `starter_header_show_wishlist`, `starter_content_width`, `starter_footer_newsletter_shortcode`, `starter_shop_wishlist_page`.

Per cambiare un'opzione da riga di comando (test): `set_theme_mod( 'starter_footer_style', 'style-2' );` via `wp eval` o script PHP che carica `wp-load.php`.
- **Protezione con password** (`starter_pw_enabled`, `starter_pw_password`; `inc/password-gate.php`): Opzioni → Generale, in fondo.
- **Font 3/4**: il peso di una variante può essere un intervallo (`400 900`, `starter_font_face_weight_choices()`); **AVIF** di partenza 60; **Codici e script → Nell'head** esce dopo CookieYes (priorità 10).
- **Strumenti → Contenuti di prova**: pagine Privacy e Cookie complete (`inc/legal/*.html`), pulsanti *Imposta CookieYes in italiano* e *Adatta CookieYes al sito*.
