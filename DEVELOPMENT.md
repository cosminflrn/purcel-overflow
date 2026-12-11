# Purcel Overflow

Tower-defense în browser: porci roz invadează biroul unui programator. Live: https://cosminflrn.github.io/purcel-overflow/

## Reguli
- Răspunsuri și texte scurte, în română. Atent la design: fără texte tăiate sau suprapuneri; verifică cu capturi.
- O ramură (`main`), un commit (amend + force-push). Autor: `Cosmin Florian <105228071+cosminflrn@users.noreply.github.com>`.
- Nicio mențiune a uneltelor AI folosite la dezvoltare (fără linii de co-autor). Agentul din joc e parte din joc.
- La fiecare versiune: crește `VERSION` în `index.html`, un rând în tabelul din `README.md`, capturi noi dacă se vede
  ceva schimbat (`node tools/capturi-readme.js`).

## Structură
- Tot jocul e în `index.html` (canvas 2D, Web Audio, fără librării). PWA: `manifest.webmanifest`, `icon-*.png`.
- `tools/`: teste Playwright: `balans.js`, `capcane.js`, `parcurgere.js`, `fuzz.js`, `capturi-readme.js`.
- În cod: `LEVELS`, `TOWERS`, `PIGS`; `GOOD`/`BAD` (comenzile agentului din joc); `newGame`, `updateGame`,
  `startWave`; `drawWorld`, `drawPanel`, `drawHUD`; `window.__po` pentru teste.
