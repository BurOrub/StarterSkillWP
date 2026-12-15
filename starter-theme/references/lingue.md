# Siti in più lingue: plugin Orub Lingue

Plugin facoltativo (`wp-content/plugins/starter-lingue`, repository `BurOrub/StarterLingueWP`), da installare **solo sui siti da tradurre**: in *Aspetto → Installa plugin* è tra i consigliati. Richiede tema 1.0.15+, Orub Blocks 0.3.3+ e, per modificare dal sito, Orub Live 0.2.3+. Con WPML attivo resta spento. Senza altre lingue accese carica solo le impostazioni.

## Come funziona

- **Un solo originale, un solo ID.** La traduzione di pagina, articolo, progetto, immobile o prodotto è un post nascosto di tipo `starter_tr`, collegato dalla tabella `{prefisso}starter_lingue`. Non cercare "la pagina inglese" tra le pagine: non c'è. Indirizzi: `/en/…`, `/de/…`.
- **Testi sparsi** (menu, header, footer, moduli, categorie, negozio, banner dei cookie): opzione `starter_lingue_testi_{lingua}`, si traducono in *Aspetto → Testi tradotti*.
- **Immagini** (testo alternativo, titolo, didascalia, descrizione): solo dalla Libreria media, salvate nei meta dell'allegato; restano nel file CSV. In fondo a *Testi tradotti* c'è l'elenco di quelle da tradurre, con il link alla scheda dell'immagine.
- **Barra nera del pannello** (`inc/admin-bar.php`): bandierine per scegliere la lingua degli elenchi, salvata nel meta utente `starter_lingue_vista`. Con una lingua scelta, gli elenchi dei tipi traducibili (`edit.php`) mostrano solo gli originali con una traduzione non cestinata in quella lingua (`posts_where`), con titolo e link di modifica della traduzione. I conteggi in alto restano quelli di tutte le voci.
- **Impostazioni**: opzione `starter_lingue`, in *Personalizza → Opzioni → Traduzioni* (lingue, dove porta il selettore, lingua del browser alla prima visita).
- **Esporta / importa**: file CSV da *Personalizza → Opzioni → Traduzioni* (`inc/csv.php`: UTF-8 con BOM, separatore `;`, in lettura anche `,` e tabulazione). Una colonna per lingua (una o tutte insieme), slug e meta di Yoast compresi; le pagine mancanti nascono in bozza. Con Yoast attivo la riga *Meta description* c'è anche se manca nell'originale: è l'unico caso in cui l'importazione scrive sull'originale, e solo se lì è vuota. La prima riga e l'ultima colonna (codici) servono all'importazione; un file non UTF-8 viene rifiutato.

## Lingue

Elenco in `inc/config.php`: `starter_lingue_catalog()` (codice → lingua di WordPress, nome originale, nome italiano) e bandiere in `starter_lingue_flag()`. Per aggiungerne una su un sito c'è il filtro `starter_lingue_catalog`.

Oggi: it, en, fr, de, es, pt, nl, pl, ro, ru, uk, cs, sv, da, zh, ja, ar.

- I testi fissi del tema (`languages/*.po/.mo`) e quelli del banner dei cookie sono pronti solo in **inglese e tedesco**: le altre lingue ripiegano sull'inglese finché non si traducono in *Testi tradotti*.
- La scheda PDF degli immobili usa Helvetica: cinese, giapponese, arabo e cirillico non si stampano.

## Arabo (da destra a sinistra)

`<html dir="rtl" lang="ar">` lo scrive WordPress. Il tema usa flex e griglie, che si girano da sole; `assets/rtl.css` del plugin (caricato solo se `is_rtl()`) corregge il resto. Quando scrivi CSS nuovo per il tema:

- **mai nascondere con `left: -9999px`**: in RTL la pagina diventa larghissima. Usa `clip-path: inset(50%)` con 1px di lato;
- preferisci `margin-inline`, `padding-inline`, `inset-inline` a sinistra/destra;
- le tracce dei caroselli mosse con `transform` o `scrollLeft` restano `direction: ltr`, con i figli `rtl`;
- telefoni ed email: `unicode-bidi: plaintext`, altrimenti il `+39` finisce in fondo.

## Motori di ricerca

Il plugin stampa in `wp_head` un `<link rel="alternate" hreflang="…">` per ogni lingua in cui la pagina esiste, più `x-default`; la lingua della pagina è in `<html lang="…">`. Con Yoast: titolo e descrizione per lingua, `og:locale`, sitemap. Non aggiungere a mano meta tag della lingua.

## Regole per il codice

- Un testo nuovo dell'interfaccia del tema passa da `__( '…', 'slug-theme' )`, così si può tradurre.
- Un testo nuovo nelle Opzioni passa dalle funzioni del tema per i testi traducibili (`starter_wpml_register_string()`, `starter_wpml_translate_string()`): valgono anche per Orub Lingue.
- Prima di pubblicare prova la pagina in una lingua accesa, e in arabo se il sito la usa, a 1280 e 390 px.
