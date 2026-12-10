# A quale domanda risponde

*Riflessioni su scienza, intelligenza artificiale e pensiero critico*  
Matteo Fraschini · Prima edizione, novembre 2026

Breve saggio distribuito gratuitamente, in versione HTML e PDF.

- **Leggi online:** https://matteogithub.github.io/a-quale-domanda-risponde/
- **Scarica il PDF:** https://matteogithub.github.io/a-quale-domanda-risponde/A_quale_domanda_risponde.pdf

© 2026 Matteo Fraschini. Quest'opera è distribuita con licenza
[Creative Commons Attribuzione - Non commerciale - Non opere derivate 4.0 Internazionale (CC BY-NC-ND 4.0)](https://creativecommons.org/licenses/by-nc-nd/4.0/deed.it).
Il testo integrale della licenza è nel file [LICENSE](LICENSE).

---

## Compilare il libro

Il libro è un progetto [Quarto](https://quarto.org) (tipo *book*).

```sh
quarto preview          # anteprima locale
quarto render           # genera HTML e PDF in _book/
quarto publish gh-pages # pubblica su GitHub Pages (ramo gh-pages)
```

Il PDF richiede LuaLaTeX con il font EB Garamond (incluso in TeX Live).
La copertina è in `cover/cover.tex`; dopo una modifica va ricompilata con
`lualatex cover.tex` (nella cartella `cover/`) e l'immagine aggiornata con
`pdftoppm -r 150 -png -f 1 -l 1 -singlefile cover.pdf ../images/cover`.
