# Roberto Gregori – Sito personale

Il sito personale di Roberto Gregori, dottore commercialista, revisore legale ed ex CFO. Presenta la sua esperienza nella finanza d'impresa e i servizi che offre per progetti web e di intelligenza artificiale in ambito finanziario.

**Il sito online:** https://robertogregori.github.io/sito-personale/

---

## Le pagine

- **Home** (`index.html`): presentazione, carriera, competenze e progetti
- **Progetti** (`progetti.html`): due prototipi descritti nel dettaglio
- **Demo Tredici** (`progetti/tredici.html`): un cruscotto di cassa funzionante
- **CV** (`cv.html`): il curriculum completo, stampabile in PDF dal browser
- **Contattami** (`contatti.html`): il form di contatto e il link a LinkedIn
- **Conferma** (`grazie.html`): compare dopo aver provato il form
- **Pagina di errore** (`404.html`): compare se si scrive un indirizzo sbagliato

## Con che cosa è fatto

- **HTML** per i contenuti delle pagine
- **Sass** per scrivere i fogli di stile, poi trasformati in CSS
- **Bootstrap 5** come framework, personalizzato nei colori e nei caratteri
- **Flexbox e Grid** per impaginare le sezioni
- **GitHub Pages** per la pubblicazione

Il sito non usa JavaScript: anche il menu su smartphone e la demo funzionano solo con HTML e CSS.

## Requisiti del progetto

| Requisito | Dove si trova |
|---|---|
| Almeno due pagine | Sette pagine, elencate sopra |
| Pagina CV in HTML | `cv.html` |
| Pagina "contattami" con un form | `contatti.html`, con campi obbligatori (`required`) |
| Framework front end | Bootstrap 5 |
| Favicon | Cartella `img` |
| Menu sticky | Il menu resta in alto mentre si scorre la pagina, anche su smartphone |
| Flexbox e Grid | In tutte le pagine; in particolare nella demo Tredici |
| Sass | Cartella `scss` |
| Sito responsive | Si adatta a smartphone, tablet e computer |
| Tag Open Graph | In ogni pagina, per l'anteprima su LinkedIn e WhatsApp |
| Pubblicazione su GitHub Pages | All'indirizzo indicato in alto |

## Da sapere

- **I due progetti sono prototipi dimostrativi.** Le aziende, i marchi e i numeri sono inventati.
- **Il form di contatto è dimostrativo.** Controlla che i campi siano compilati correttamente, ma non invia messaggi e non salva dati. Per i contatti si usa LinkedIn.
- **Nel sito non ci sono email né numeri di telefono,** per evitare lo spam.

## Come è organizzata la cartella

```
sito-personale/
├── index.html, progetti.html, cv.html, contatti.html, grazie.html, 404.html
├── progetti/     la demo Tredici
├── scss/         i fogli di stile scritti in Sass
├── css/          il foglio di stile finale, usato dalle pagine
├── fonts/        i caratteri tipografici
└── img/          foto, immagini dei progetti e favicon
```

## Crediti

- Caratteri **Alegreya** e **Alegreya Sans** di Juan Pablo del Peral (Huerta Tipográfica), con licenza libera SIL Open Font License
- **Bootstrap 5**, con licenza libera MIT

---

© 2026 Roberto Gregori
