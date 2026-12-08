# Template futuristico Caldo & Freddo

Nato il 8 dicembre 2026 dalla pagina https://caldoefreddoroma.com/videoconsulenza-caldaia/ (ID 53477).

## Come riusarlo
- Il modo piu' veloce: `copy_page_style` con sorgente la pagina 53477 su una nuova bozza (copia CSS e opzioni pagina), oppure `duplicate_as_draft` con `as_new=true`.
- In alternativa: incollare `template-futuristico.css` come CSS della singola pagina con `update_page_css`. Mai come stile globale.

## Struttura HTML (dentro un solo blocco testo Avada)
`<article class="leak-guide">` con, in ordine:
1. `header.lg-hero`: colonna testo (`span.lg-kicker`, `h2.lg-main-title`, `p.lg-lead`, `a.lg-btn`, `p.lg-meta`) e `figure` con l'immagine hero 16:9 (finestra di videochiamata).
2. `nav.lg-nav` con i link di indice.
3. `div.lg-note` per la risposta rapida.
4. `section.lg-section` per ogni parte, con `div.lg-grid3` > `div.lg-card` > `span.lg-num` per le card.
5. `aside.lg-cta` per l'invito a chiamare.
6. `details` / `summary` per le domande frequenti.
7. `aside.vr-author-box` (testo: "Tecnico termoidraulico, divulgatore, influencer.") e `section.lg-section` con `div.lg-grid3.lg-related` per le guide collegate.

## Regole
- Il tema ripete l'immagine in evidenza sopra il contenuto: il CSS la nasconde gia'.
- Un solo H1 (quello del tema). Nel contenuto solo H2 e H3.
- Immagine hero: foto di Valerio, 1440x810 webp, titolo a sinistra su gradiente blu, niente pulsanti dentro l'immagine.
- Testi: "riparazione e manutenzione", mai "ripariamo e manuteniamo".
