# Trentatré copertine per Calvino

Pagina di esempio del corso di Web Design (Accademia di Belle Arti di Catania, a.a. 2026-27), Lezione 11 (classe NTA) e Lezione 9 (classe Design). Corrisponde ai frame «Esempio · Pagina · 12 colonne» e «Esempio · Pagina · telefono 390» del file Figma «Pagina Calvino», e alla board «Pagina Calvino - Struttura HTML».

## Cosa c'è

| File | A cosa serve |
|---|---|
| `index.html` | La pagina: header, quattro tipi di section (apertura, in-evidenza, in-primo-piano, chiusura), footer. Ogni blocco ha dentro un `div.contenitore` |
| `css/style.css` | Lo stile. In cima i colori funzionali, i corpi e gli spazi; poi il contenitore e le sezioni. Sul telefono tutto in colonna; da 64em i blocchi si affiancano con Flexbox, e le copertine (l'unica Grid) passano da due a sei per riga |
| `img/` | Sei copertine |

## Le immagini

Le copertine sono in `img/`, con questi nomi (minuscolo, senza spazi né accenti):

- `copertina-entrata-in-guerra.jpg`
- `copertina-barone-rampante.jpg`
- `copertina-amori-difficili.jpg`
- `copertina-racconti.jpg`
- `copertina-se-una-notte.jpg`
- `copertina-palomar.jpg`

Larghe circa 600 px: più grandi pesano senza bisogno.

## Pubblicare su GitHub Pages

1. Su github.com: **New repository**. Nome breve, minuscolo, senza spazi (es. `calvino`). Pubblico.
2. **Add file → Upload files**: trascinate il *contenuto* della cartella (non la cartella), compresa `img/`. **Commit changes**.
3. **Settings → Pages** → Source: *Deploy from a branch* → Branch: `main`, cartella `/ (root)` → **Save**.
4. Dopo uno o due minuti la pagina è su `https://nomeutente.github.io/calvino/`.
5. Apritela sul telefono.

Se non funziona: la pagina principale si chiama `index.html` e sta nella radice; i percorsi rispettano maiuscole e minuscole; niente spazi nei nomi dei file.

## Fonte

Testi riscritti a partire da «Come sono stati ridisegnati i libri di Italo Calvino», il Post, 15 ottobre 2023: https://www.ilpost.it/2023/10/15/nuove-copertine-libri-italo-calvino/ · Copertine di Jack Smyth per Mondadori.
