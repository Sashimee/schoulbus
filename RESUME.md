# RESUME — schoulbus (vitrine)

## Goal

Série du 2026-12-21 : brochure « D'Suebelmouk spezial 2026|2027 » (campus au 4 janvier
2027) et retards signalés par les parents. **Le plan maître vit dans le dépôt de
l'application** : `../bus-scolaire-beckerich/docs/vagues-2027.json` et la section
« Campus 2027 et retards signalés » de son `docs/plan.md`. Ici, trois tâches :
schoulbus#61 (T05), #62 (T16), #63 (T26).

## Status

- Fait : agent `regenerateur-captures`, `RESUME.md` versionné (#64) ; #59 et #60 fusionnées ;
  publication `dev → main` #65 (6827eaf) **constatée en ligne le 2026-12-22** — Dokploy
  déployé à 15:06 UTC, cinq langues en 200, apex en 301, paquet preact ≈ 21 ko. T05 (#61) et
  #58 fermés.
- Fait (2026-12-22) : #67 — la note du « 0 » et la tuile « Trois choses sortent » nomment
  tout ce que l'export Google Agenda de production envoie. PR #68 → dev, publication #69
  (98e829f) **constatée en ligne** : Dokploy à 20:46 UTC, cinq langues en 200, apex en 301.
  L'identifiant interne de l'enfant (app#66) entre dans la note avec T16 (consigné sur #62).
- Next : T16 (#62) attend la mise en production du plan campus
  (app T15) ; T26 (#63) se publie **en même temps** que les retards signalés (app T25), jamais
  avant — il rouvre le « 0 » et sa note.
- **Boucle `/loop` en pause depuis le 2026-12-26 vers 08:30 UTC, à la demande d'Alex**
  (relayée par l'Orchestrator). Elle surveillait la mise en production de T15 (app#30) sur
  `origin/main` de l'application, encore en 672ca25, pour reprendre T16 aussitôt. Ne la
  relancer que sur demande d'Alex, directe ou par l'Orchestrator.

## State

- `main` = 98e829f (publication #69). `dev` = `main` + ce RESUME.
- Issues ouvertes : #62 (T16), #63 (T26).
- Tableau de bord : https://claude.ai/artifact/AtA7gfbHxmURXUVACbnaZk — données construites
  par `construire.py` (scratchpad de la session, hors dépôt : plan `origin/dev` de
  l'application, `gh`, git), téléversées en ressources puis pointées par `datasets/*`.

## Blockers

- Aucun propre à la vitrine. Côté application : `Waiting on Alex:` accès à la base de
  production pour la sauvegarde (app#23).

## Files

- `README.md` (réserves), `src/contenu/{fr,de,lb,pt,en}.ts`, `public/captures/`,
  `scripts/captures.source.json`, `CLAUDE.md`.
