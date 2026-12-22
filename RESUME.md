# RESUME — schoulbus (vitrine)

## Goal

Série du 2026-12-21 : brochure « D'Suebelmouk spezial 2026|2027 » (campus au 4 janvier
2027) et retards signalés par les parents. **Le plan maître vit dans le dépôt de
l'application** : `../bus-scolaire-beckerich/docs/vagues-2027.json` et la section
« Campus 2027 et retards signalés » de son `docs/plan.md`. Ici, trois tâches :
schoulbus#61 (T05), #62 (T16), #63 (T26).

## Status

- Fait : agent `regenerateur-captures`, `RESUME.md` versionné (retiré du `.gitignore`).
- Next : T05 — relancer la CI de #59 et #60, fusionner #59 puis #60 dans `dev`, puis la
  publication `dev → main` constatée sur le site (sonde Dokploy).
- Ensuite : T16 après la mise en production du plan campus (app T15) ; T26 publié **en même
  temps** que les retards signalés (app T25), jamais avant — il rouvre le « 0 » et sa note.

## State

- `main` = `dev` = 783d519. PR ouvertes : #59 (docs), #60 (preact, après #59).
- La mémoire « Ce n'est plus React » est en avance : #60 n'est pas fusionnée.

## Blockers

- Aucun propre à la vitrine.

## Files

- `README.md` (réserves), `src/contenu/{fr,de,lb,pt,en}.ts`, `public/captures/`,
  `scripts/captures.source.json`, `CLAUDE.md`.
