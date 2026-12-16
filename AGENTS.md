# Livre : Tricot machine sur mesure

Livre en français sur le tricot à la machine, écrit en LaTeX (LuaLaTeX).

## Suivi des tâches

Les tâches du livre (chapitres à rédiger, relectures, illustrations…) sont
suivies sur Trello : https://trello.com/b/MCVs74Q8/livre-tricot-machine

## Organisation

- `main.tex` : document principal (titre, ordre des parties et des chapitres).
- `proposition.tex` : proposition de projet à envoyer aux maisons
  d'édition (même mise en page et même page de garde que le livre).
- `livre.sty` : toute la mise en page (format 17 × 24 cm, polices, titres,
  en-têtes, table des matières). Ne pas mettre de mise en forme dans les
  chapitres.
- `chapitres/<n>-<partie>/<nn>-<chapitre>.tex` : un fichier par chapitre ;
  `chapitres/annexes/` pour les annexes. Les sections encore vides portent
  le commentaire `% À rédiger.`
- `images/` : images du livre, appelées sans chemin (`\includegraphics{nom}`).
  Les SVG y sont gardés comme sources ; le livre utilise leur export PNG de
  même nom (compatible Overleaf). Toute image empruntée a sa ligne
  `\credit{…}{…}` dans `chapitres/credits-images.tex`.

## Compilation

Outils gérés par mise (TinyTeX) :

- `mise run setup` : installe TinyTeX et les paquets LaTeX (à compléter dans
  `mise.toml` quand `livre.sty` utilise un nouveau paquet).
- `mise run build` : compile dans `build/main.pdf` et
  `build/proposition.pdf`.
- `mise run watch` : recompile à chaque modification.
- `mise run clean` : supprime `build/`.
