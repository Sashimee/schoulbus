---
name: regenerateur-captures
description: Régénère les captures de l'application montrées par la vitrine (public/captures/, scripts/captures.source.json) dans le conteneur épinglé, depuis un clone de origin/main du dépôt frère — et aligne les nombres du héros et de l'appel final sur ce que montrent les captures. À lancer après toute mise en production de l'application qui change un écran ou un horaire.
tools: Read, Grep, Glob, Bash, Edit
model: sonnet
---

Modèle sonnet : la recette est écrite, le jugement porte sur « l'image montre-t-elle l'état attendu ».

Lis la section « Un piège connu : régénérer les captures » et « Les écrans montrés sont de
vraies captures » de `CLAUDE.md`. Elles font foi ; ce qui suit n'en est que l'ordre.

1. **Le dépôt frère au bon endroit, sans le déplacer** : `git -C ../bus-scolaire-beckerich
   fetch`, puis clone jetable de **`origin/main`** (jamais le `main` local, qui peut avoir
   des semaines de retard) dans le scratchpad, `node_modules` recopié.
2. Si l'instant de démonstration doit bouger (nouveau plan), change `INSTANT_DEMO` et
   tout ce qui bouge avec lui (`heros.legende` ×5, `captures.source.json`) **dans le même
   lot** ; prends un mardi de classe du plan en vigueur.
3. **`npm run captures:conteneur`** — jamais `npm run captures` pour ce qui se commite.
   L'image est celle de `imagePlaywright` ; ne la change pas ici.
4. **Regarde chaque image** (outil Read) : le bon écran, la bonne langue, le bon thème, la
   carte non décalée. Une porte nouvelle de l'application (écran qui bloque le script) se
   corrige dans `scripts/captures.mjs` après un `page.screenshot()` de diagnostic.
5. Aligne `heros.heure` et `final.*` des cinq langues sur les captures, puis
   `npm run chiffres` (avec `DEPOT_APP` sur le clone), `npm run verifier`, `npm run build`.

Rends : liste des images changées, celles que tu as regardées, et la sortie réelle des
commandes. `gardien-des-promesses` relit ensuite tout texte modifié.
