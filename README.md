# Vitrine — Bus scolaire Beckerich

Page de présentation de l'application [Bus scolaire Beckerich](https://app.schoulbus.lu).
Elle explique ce que fait l'application, ce qu'elle ne sait pas faire, et mène vers elle.
Son dépôt est `../bus-scolaire-beckerich`.

**C'est un projet distinct de l'application.** Deux dépôts, deux constructions, deux
déploiements. La vitrine ne partage avec l'application que sa charte graphique, reprise
par script, et son adresse, posée dans un seul fichier.

| | Application | Vitrine |
| --- | --- | --- |
| Rôle | outil quotidien, personnalisé par enfant | page publique, une seule fois lue |
| Rendu | application monopage | HTML statique pré-rendu, une page par langue |
| Référencement | `noindex` — ne doit pas concurrencer la page officielle de la commune | indexée, c'est son métier |
| Langues | fr, de, lb, pt, en | fr, de, lb, pt, en |
| Données | horaires, arrêts, adresses | aucune — elle ne fait que décrire |

## Le flux de branches

`main` est le site en production : ce qui y arrive part en ligne. On n'y travaille jamais
directement, ni sur `dev`, qui est la branche d'intégration.

```
branche de travail  ──►  dev  ──►  main (en ligne)
```

Une branche par sujet, partant de `dev`. Quand tout passe, fusion dans `dev` ; quand `dev`
est sain, fusion dans `main`. Un correctif d'une ligne suit le même chemin qu'un lot
entier. La vérification continue tourne sur `dev`, sur `main` et sur les *pull requests*.

## Commandes

```bash
npm run dev          # serveur de développement
npm run build        # construction + pré-rendu des cinq langues dans dist/
npm run preview      # sert dist/ tel qu'il sera publié
npm run verifier     # types, lint, tests, contrastes, dérive des jetons
```

Individuellement :

```bash
npm run typecheck
npm run lint
npm test
npm run contraste          # chaque couple encre/fond sur la composition réelle
npm run jetons:verifier    # les jetons ont-ils divergé de ceux de l'application ?
npm run jetons:reprendre   # les reprendre depuis l'application
npm run chiffres           # régénérer src/contenu/chiffres.ts depuis les données
npm run assets:qr          # régénérer le QR vers URL_APP
npm run assets:partage     # régénérer les vignettes de partage et les icônes matricielles
npm run captures           # rephotographier l'application (voir plus bas)
npm run captures:conteneur # la même chose dans le conteneur épinglé — CELLE QU'ON COMMITE
```

### Les écrans montrés sont de vraies captures

Les cinq cadres de la page — celui du héros et les quatre de la bande « Quatre écrans » —
contiennent des photographies de l'application, pas des reconstructions : `public/captures/{écran}-{langue}-{thème}.webp`, soit quatre écrans ×
cinq langues × deux thèmes = quarante fichiers, produits par `npm run captures`.

Ils l'ont longtemps été. `src/composants/Ecrans.tsx` redessinait les écrans en DOM et en
CSS, ce qui suivait le thème et la langue sans effort et ne pixellisait jamais. Mais une
reconstruction est une deuxième source de vérité sur le même produit, et c'est la deuxième
qui dérive : la nôtre annonçait « Étape 2 sur 4 » quand l'assistant en compte sept, plaçait
la journée courte le mercredi quand ce sont le mardi et le jeudi, et donnait une adresse
dans une rue qui n'existe pas. Aucun test ne pouvait le voir, faute d'avoir quoi comparer.

Le script photographie le **serveur de développement de l'application**, jamais le site
publié, et neutralise tout ce qui n'est pas reproductible : horloge figée au mardi
15 septembre 2026 à 07:25, tuiles de carte servies depuis `scripts/fixtures/tuiles/`,
perturbations et traductions servies vides, révision affichée fixée à celle qui est
photographiée. Le foyer de démonstration est posé par le **lien de partage de
l'application** — une interface publique et versionnée — et non par une clé de stockage
recopiée ici. Son adresse est au niveau de la rue, jamais au numéro : la fiche de la
semaine dessine le vrai voisinage sur une carte.

Trois choses que le script REFUSE de laisser passer, plutôt que de produire une image qui
a l'air d'aller : une tuile absente des fixtures, une carte modale par-dessus l'écran, un
foyer incomplet. Il vérifie aussi le poids — 60 ko par fichier, 1,4 Mo pour l'ensemble.

Les captures sont **déterministes au bit près à environnement égal**, ce qui est toute la
condition pour que l'intégration continue puisse les comparer. « À environnement égal » est
la partie qui compte : six des vingt-quatre fichiers engendrés sur une machine de
développement diffèrent de ceux du conteneur, la pile de polices et la version de Chromium
décidant du rendu au pixel près.

**Ce sont donc les captures DU CONTENEUR qui sont commitées.** `npm run captures` sert à
itérer ; `npm run captures:conteneur` produit ce qui est versionné, dans la même image que
l'intégration continue. Régénérer avec le premier et commiter le résultat fait échouer le
contrôle de dérive — sans que rien ne soit faux dans les images, ce qui est la façon la
plus déroutante d'échouer.

> Les tuiles de `scripts/fixtures/tuiles/` proviennent d'OpenStreetMap et sont soumises à
> l'ODbL. L'attribution est rendue dans l'image elle-même, par Leaflet.

### Les ressources engendrées sont commitées

`public/partage*.png`, `public/apple-touch-icon.png`, `public/favicon-32.png`,
`public/qr-application.svg` et `public/captures/` ne sont PAS produits par `npm run build`. Ils sont engendrés à
la main, puis commités — sans quoi la construction, et donc le conteneur, dépendraient de
`satori`, de `resvg` et d'une bibliothèque de QR pour redessiner à l'identique des fichiers
qui ne changent qu'avec le titre de la page.

Le risque de ce choix est qu'ils cessent un jour de correspondre au texte : l'intégration
continue les régénère donc à chaque poussée et refuse la révision s'ils ont bougé.

Les vignettes sont dessinées avec la police du site, lue dans `node_modules` et convertie
en tracés. Elles ne dépendent donc d'aucune police installée sur la machine — c'est ce qui
distingue ce script de celui de l'application, dont la vignette prend la police du système.

## Ce qu'il faut savoir avant d'y toucher

### La charte est écrite ici, désormais — et seulement la charte

Il faut distinguer deux choses qui vivaient au même endroit.

**`src/styles/jetons.css` reste une copie conforme** de la couche `tokens` de
l'application. On ne la modifie pas : on modifie celle de l'application, puis
`npm run jetons:reprendre`. `npm run jetons:verifier` échoue si les deux ont divergé, et
fait partie de `npm run verifier`. Ce fichier n'a pas été touché par la refonte.

**Les COULEURS, elles, ne viennent plus de là.** La vitrine a sa propre palette — crème,
sarcelle, corail — déclarée dans la couche `vitrine` de `src/styles/vitrine.css`, qui
redéfinit les rôles (`--encre`, `--surface`, `--accent`…) après la couche `tokens` dans la
cascade. Tout ce qui lisait `var(--encre)` lit la nouvelle valeur sans avoir été réécrit,
et `jetons.css` continue de passer son contrôle de dérive.

Pourquoi cet écart, alors que les deux dépôts partageaient tout : l'application est un
outil qu'on ouvre à 07:25 dans une main, et son fond sombre sert la lisibilité d'une heure
lue à bout de bras. La page qu'on lit une fois doit d'abord donner envie de la lire
jusqu'aux limites, et un dégradé sombre y lit « produit » plutôt que « voisin qui
explique ». Le prix est réel et il est assumé : les deux sites ne se ressemblent plus au
premier coup d'œil, et une capture de l'application posée dans un cadre crème montre deux
palettes à la fois.

Sémantique des deux accents, à ne pas diluer : **sarcelle = ce qui est vrai et
vérifiable** (heures, arrêts, action principale) ; **corail = ce qui presse ou ce qui
nuance** (décompte, limites, « bientôt »). Rien de décoratif ne prend le corail.

Comme dans l'application : **aucune valeur brute hors de la couche des jetons, aucun
`style={{…}}` dans une composante** — il n'y a plus d'exception depuis que la barre de
progression a disparu de l'en-tête —, **toute cible tactile ≥ 44 px, tout couple
encre/fond vérifié à 4,5:1**. Les surfaces étant désormais opaques, `npm run contraste` ne
simule plus d'empilement : il calcule exactement. Le pire cas est à **5,05:1** en thème
clair et **6,12:1** en sombre. Deux couples seulement sont vérifiés à 3:1, le seuil des
grands caractères et des éléments non textuels : le corail vif du mot « seize minutes »
(28 à 42 px, graisse 600) et le tracé de l'icône des perturbations. Le script nomme chaque
couple et l'endroit où il se rencontre.

### Le mouvement est étagé, pas interrupté

`src/mouvement/useNiveauMouvement.ts` rend trois niveaux :

| Niveau | Quand | Ce qui tourne |
| --- | --- | --- |
| `complet` | souris, écran large, ≥ 4 cœurs | défilement doux, révélations au défilement |
| `reduit` | tactile, ou machine modeste | révélations au défilement conservées, défilement natif |
| `aucun` | « réduire les animations » demandé | rien ne bouge, tout est lisible |

La refonte a **retiré le nuage WebGL, le curseur personnalisé, le brouillage de l'heure et
les projecteurs des cartes**. La charte pose une surface unie : un shader qui peint du
crème uni est un shader qu'on maintient pour rien, et une lueur qui suit la souris sur du
papier crème ne ressemble à rien. Le niveau `complet` a donc beaucoup moins à faire
qu'avant, et le premier rendu ne compile plus de shader.

Le premier rendu est **toujours** `aucun` — c'est aussi ce que produit le pré-rendu, et
les deux doivent concorder pour que l'hydratation reprenne la page au lieu de tout refaire.

Deux règles s'appliquent à toute animation ajoutée ici :

1. **Rien d'important ne doit dépendre d'une animation pour être visible.** Une animation
   confiée à JavaScript laisse son élément dans l'état de départ tant que le script n'a
   pas tourné : onglet d'arrière-plan où les images sont suspendues, scripts coupés,
   erreur en cours de route. C'est pourquoi toute l'entrée du héros — le titre de la
   page — est en CSS, et pourquoi `Revele` rend un élément nu tant que le niveau vaut
   `aucun`.
2. **Seuls `transform` et `opacity`** (et les uniformes du shader). Jamais une hauteur,
   une bordure ou un flou : cela remet la page en page à chaque image.

### Le pré-rendu

`npm run build` enchaîne trois étapes : construction du paquet client, construction d'un
paquet serveur (`src/entree-serveur.ts`), puis `scripts/prerendu.mjs`, qui rend les cinq
langues en HTML complet et écrit `sitemap.xml` et `robots.txt`.

```
dist/index.html                   français (langue de référence, à la racine)
dist/de/index.html                allemand
dist/lb/index.html                luxembourgeois
dist/pt/index.html                portugais
dist/en/index.html                anglais
dist/independance/index.html      la mention d'indépendance, une page par langue
dist/de/independance/index.html   … et ainsi de suite pour lb, pt, en
```

La vitrine parlait trois langues quand l'application en parlait cinq — et sa propre bande
de chiffres annonçait « 5 langues, dont le luxembourgeois ». Une page qui vante cinq
langues en trois langues se contredit à voix haute, et elle se contredit devant les deux
familles qui avaient le plus besoin d'être lues. Un test lie désormais les deux nombres
(`contenu.test.ts`).

L'indépendance a sa page depuis qu'elle a quitté l'accueil, où elle tenait une section
entière juste avant l'appel final. Elle n'est plus au premier plan, mais elle n'a pas
disparu : l'accueil continue de dire « site indépendant » dans son étiquette, son pied de
page et sa vignette de partage, et la page porte la phrase qui n'existe nulle part ailleurs
— celle qui dit que le document de la commune fait foi. On y accède par un lien discret du
pied de page.

Les mentions légales viendront s'ajouter en quatrième page le jour où `ADRESSE_EDITEUR`
sera renseignée (voir plus bas).

Le changement de langue dans la page ne recharge rien : le contenu est déjà dans le
paquet, seule l'adresse est mise à jour. Les cinq URL existent pour les moteurs et pour
le partage.

Attention aux **locales Open Graph** : elles ne sont pas le code de langue suivi de `_LU`.
`fr_LU`, `de_LU` et `lb_LU` existent ; `pt_LU` et `en_LU` non, et les réseaux qui lisent
ces balises les ignorent en silence — le partage retombe alors sur la langue par défaut,
exactement là où cela coûte le plus. Le portugais prend `pt_PT` et l'anglais `en_GB`
(`entree-serveur.ts`, et un test qui le tient).

### Où mènent les liens

`src/config.ts`, et nulle part ailleurs. `URL_APP` pointe vers `app.schoulbus.lu` — le
domaine propre de l'application, qui a remplacé son adresse GitHub Pages sans que rien
d'autre change ici. Un changement d'adresse déplace le QR : `npm run assets:qr`, puis
commiter le fichier engendré.

### Et ils y mènent

`APP_PUBLIEE` vaut `true` dans `src/config.ts`. L'application est publiée : les boutons du
héros et de la section finale, le QR, les entrées de pied de page et le
`SoftwareApplication` du balisage structuré désignent tous `URL_APP`. Tant que cette
constante vaut `false`, la vitrine **décrit** l'application sans y conduire, et une mention
« bientôt disponible » prend la place des appels à l'action.

L'interrupteur a été ouvert un jour, refermé le lendemain, puis rouvert quand l'application
a été prête. C'est son usage prévu, et la démonstration qu'il en est bien un : chaque
bascule n'a demandé qu'une constante et une ligne de HTML statique, les deux états restant
testés (`src/tests/rendu.test.ts`).

Une seule chose n'est pas du code : le `<noscript>` d'`index.html`. Elle n'est pas pour
autant une affaire de mémoire — un test vérifie que ce bloc nomme l'application **si et
seulement si** `APP_PUBLIEE` le dit, et il a effectivement réclamé la correction à chaque
bascule.

Ce que l'interrupteur ne fait pas, dans un sens comme dans l'autre : il commande les chemins
depuis cette page, pas l'existence de l'application. Elle est publiée depuis son dépôt à
elle, et son adresse est de toute façon dans le paquet JavaScript comme donnée de
configuration — `sansApplication()` en a besoin pour filtrer le pied de page.

## Réserves ouvertes

Elles sont classées par ce qu'elles coûtent à refermer, la plus chère d'abord.

**Cinq d'entre elles ont reçu une décision de l'éditeur le 10 septembre 2026**, et c'est
ce qui a changé cette section : le thème sombre et le vrai téléphone sont passés aux
réserves levées, les contrastes et le poids du premier écran restent écrits mais
n'attendent plus d'action, et le cadrage du « 0 » est ratifié. Une réserve dite et non
écrite est une réserve perdue — elle réapparaît en panne trois mois plus tard.

**Une revue systématique du dépôt a eu lieu le 8 septembre 2026**, en quatre passes —
les promesses de la page contre l'application, les cinq langues contre les dictionnaires,
la couche visible mesurée dans Chromium, la chaîne de livraison mesurée sur `dist/` et sur
le site en ligne. Quatre de ses constats ont été corrigés le jour même et sont passés aux
réserves levées ; le reste est ci-dessous. La leçon commune à tous, et elle vaut d'être
écrite en tête : **`npm run verifier` était vert du début à la fin.** Aucun de ces défauts
n'était visible par la porte, parce qu'aucun ne portait sur ce que la porte sait mesurer.

- **Les traductions portugaise et anglaise sont des premières rédactions**, et la
  luxembourgeoise l'est redevenue. Le vocabulaire suit celui de l'application
  (`paragem`/`morada`, `stop`/`on foot`) plutôt qu'un dictionnaire, ce qui écarte le
  contresens mais pas la maladresse. Pour le luxembourgeois, la réserve **s'est aggravée** :
  la refonte a réécrit presque chaque chaîne du fichier, les tuiles et les limites passant
  d'un paragraphe à une ligne — et une phrase courte pardonne moins qu'une longue, faute de
  contexte autour pour rattraper un mot mal choisi. C'est la langue du foyer dans une bonne
  part de la commune, et la vitrine est publiée.

  **L'ÉDITEUR A TRANCHÉ LE 16 SEPTEMBRE 2026 : la relecture des agents vaut relecture.**
  La réserve n'attend donc plus une personne — c'était jusqu'ici la seule du projet dans
  ce cas. Ce qu'elle devient, et c'est ce qui reste à savoir en la lisant : les constats
  des agents sont SOURCÉS (LOD/ZLS, guichet.public.lu, mobiliteit.lu, Ciberdúvidas) et
  vérifiables un par un, mais une source dit ce qui est fautif, pas ce qu'un parent de
  Biekerech écrirait. La réserve change donc de nature plutôt que de se refermer : elle
  cesse d'être une tâche et devient une limite du procédé, comme les contrastes calculés.

  Une relecture systématique a eu lieu depuis, fichier contre fichier et contre les
  dictionnaires de l'application. Ce qu'elle a corrigé : le luxembourgeois disait
  `Haltestell` là où l'application dit `Statioun` — sept fois, dans la seule langue où le
  mot de l'application n'était pas repris ; la règle de l'Eifel était fautive quatre fois
  (`vun Ären Kanner`, `de Moie ausgesinn`, `a Optrag ginn`) ; `ka` en fin de phrase
  reprenait son `nn` ; `Zweifel` est redevenu `Zweiwel` ; les guillemets allemands `„ … "`
  se fermaient sur un pouce ASCII, en allemand comme en luxembourgeois ; les apostrophes
  droites sont passées en apostrophes typographiques dans les cinq langues.

  **Les écarts que la revue du 8 septembre avait trouvés sont corrigés.** Le plus lourd ne
  tenait pas à une langue mais aux cinq : la tuile de la maison relais inventait un mot
  différent du sien dans chacune — `Le périscolaire`, `Die Betreuung`, `O prolongamento`,
  `After-school care` — alors que l'application dit partout *maison relais*, *Maison
  Relais*, *casa de acolhimento*, *after-school centre* ; les cinq tuiles reprennent
  maintenant le mot de l'application. Le reste, vérifié une par une contre
  `bus-scolaire-beckerich/src/i18n/*.json` : `elle-même` est devenu `lui-même` dans la
  langue de référence ; en allemand `Fußwege` a laissé la place à `Gehzeiten` dans le titre
  de la limite, et là seulement — les autres emplois désignent le chemin et sa carte, que
  l'application nomme bien `Fußweg` ; en luxembourgeois `Zyklus` → `Cycle`, `Faart` →
  `Fahrt`, et `Fousswee` — zéro occurrence dans l'application — → `zu Fouss`, cinq fois ;
  en portugais `Apresentação` → `Tema` et `faz fé` → `prevalece` ; en anglais `Appearance`
  → `Theme` et `routes` → `lines`.

  La règle de l'Eifel comptait **six** occurrences fautives et non cinq. La sixième,
  `Et bleiwen sechzéng`, échappe à toute lecture chaîne par chaîne : elle n'existe qu'une
  fois `final.titreAvant` et `final.titreAccent` mis bout à bout par la composante. Les
  six : `De éischte Prinzip` → `Den`, `ausgefallen Faart` → `ausgefalle Fahrt`,
  `D'Grousselteren gesinn` → `Grousseltere`, `anzetippen freet` → `anzetippe`,
  `Erausginn vun` → `Erausgi`, `Et bleiwen sechzéng` → `bleiwe`.

  Deux avertissements pour la passe suivante, parce qu'ils changent la méthode.
  **L'application n'est pas un corpus propre pour cette règle** : un relevé mécanique y
  trouve trente-huit suites `-n` + consonne, dont beaucoup sont fautives
  (`Ären Kanner`, `den Startbildschierm`, `Opmaachen souwisou`) et d'autres légitimes
  (`Hüttingen`, `Elwen` sont des noms propres). Sa limite `marcheTitre` écrit elle-même
  `D'Zäite zu Fouss`, alors que le `z` de `zu` retient le `n` : la vitrine écrit
  `D'Zäiten zu Fouss` et diverge donc sciemment. **Et l'application hésite entre ses
  propres termes** — `Cycle` treize fois contre `Zyklus` trois, `Fahrt` douze contre
  `Faart` deux : les corrections ci-dessus suivent le terme majoritaire, pas une source
  unique.

  **CET AVERTISSEMENT ÉTAIT À MOITIÉ FAUX, et il a été corrigé le 11 septembre 2026.** Il
  disait : « ce que l'application garde et qui n'est donc pas une faute ici : `Statioun`,
  `Applikatioun`, `sinn`, `gesinn` devant consonne ». Les données linguistiques du LOD,
  publiées en accès libre par le ZLS, tranchent mécaniquement : chaque lemme y porte un
  attribut `nRuleForm`, c'est-à-dire la forme imposée par la règle de l'Eifel.

  | lemme | `nRuleForm` au LOD | conséquence |
  | --- | --- | --- |
  | `Statioun` | *aucun* | le `-n` ne tombe jamais — l'avertissement était juste |
  | `Applikatioun` | *aucun* | idem |
  | `sinn` | **`si`** | le `-n` tombe — **trois occurrences étaient fautives** |
  | `gesinn` | **`gesi`** | le `-n` tombe |

  La raison est dans la règle elle-même : le `-n` se maintient dans les substantifs et les
  adjectifs quel que soit le son qui suit, SAUF ceux qui finissent en `-en`, `-een` ou
  `-äin` — d'où `an eng Reunioun goen`, et d'où les substantifs en `-ioun`. Les VERBES,
  eux, suivent la règle générale. La formule du README confondait les deux et aurait fait
  commettre la faute à la passe suivante ; `sinn scho do`, `sinn geschat` et
  `a sinn suergfälteg` sont devenus `si`.

  **Et `Fahrt` est redevenu `Faart` — ce qui renverse une décision du 8 septembre.** Elle
  avait suivi le terme majoritaire de l'application (`Fahrt` douze contre `Faart` deux), au
  titre de la règle « le mot de l'application l'emporte ». Le LOD montre que la règle ne
  s'appliquait pas : `Faart` est le lemme luxembourgeois (féminin, pluriel `Faarten`), et
  `Fahrt` n'y existe pas comme entrée — il n'y figure que comme TRADUCTION allemande de
  `Faart`. Vérifié à la source : `lod.lu/artikel/FAART1` répond, `lod.lu/artikel/FAHRT1`
  rend un 404.

  La règle du dépôt dit que le mot de l'application l'emporte **quand les deux sont
  acceptables**. Ici l'un n'est pas du luxembourgeois, donc elle ne s'applique pas, et
  c'est le terme minoritaire qui était correct : suivre la majorité l'aurait manqué. La
  vitrine se contredisait d'ailleurs déjà toute seule, avec `Offaart` à deux endroits et
  `Fahrt` à un troisième. **L'application, elle, n'a pas été touchée** — c'est un ticket,
  pas un geste unilatéral dans un dépôt qu'on ne relit pas ici.

  **Le 15 septembre a raccourci la page de contact dans les cinq langues**, et c'est à
  compter au même endroit. Le raccourcissement a été fait **par retrait de propositions et
  jamais par réécriture**, précisément pour ne pas composer de phrases neuves en
  luxembourgeois, en portugais et en anglais — mais retirer n'est pas neutre : une phrase
  amputée peut devenir sèche, ou perdre le mot qui la rendait naturelle. Les clés touchées
  sont `contact.intro`, `adresseNote`, `utileCorps`, `limitesCorps` et `formulaireTitre`,
  plus les deux messages d'échec dont la direction a changé. `formulaireNote` n'a pas été
  touchée, par décision.

  **Le 8 septembre a ajouté des chaînes à relire**, et il faut le dire plutôt que de le
  laisser se diluer : `meta.sansScript` (le bloc sans JavaScript) est une phrase nouvelle
  dans chaque langue, et `chiffres.envoi`, `chiffres.envoiNote` ainsi que la limite « trois
  choses sortent quand même » ont été réécrits dans les cinq. Ce sont, en luxembourgeois,
  en portugais et en anglais, des premières rédactions de plus.

  **Les trois arbitrages sont tranchés — le 11 septembre 2026, sources en main.** Ils ne
  demandaient pas une compétence native mais une décision écrite, et ils l'ont.

  1. **`município`, et non `comuna`** — dix-neuf chaînes du portugais. L'application hésite
     entre les deux, seize contre neuf, mais **pas au hasard** : elle dit `município` chaque
     fois qu'elle parle de l'INSTITUTION (l'indépendance, le plan officiel, qui peut le
     changer, qui autorise les accès) et `comuna` pour le territoire et pour l'espace
     réservé aux agents. La vitrine ne parle que de l'institution. Ce qui a été vérifié en
     ligne au passage, et qui explique pourquoi c'est une décision et non une correction :
     le site officiel du gouvernement en portugais emploie **les deux** — `comuna` dans le
     corps de sa foire aux questions, `município` dans ses titres et sur sa page voisine —
     et la presse lusophone du Luxembourg écrit même `câmara`. Aucune source n'impose un
     terme. **Et l'hypothèse du ticket tombe : le dépôt frère n'est pas engagé**, puisque
     c'est SON terme majoritaire que la vitrine adopte.
  2. **Le nom de l'écran de la semaine, repris de l'application.** Les cinq langues avaient
     inventé cinq choses différentes — `La fiche de la semaine`, `Die Wochenübersicht`,
     `D'Wochenopstellung`, `A folha da semana`, `The week at a glance` — pour un écran que
     l'application nomme d'un mot : `La semaine`, `Die Woche`, `D'Woch`, `A semana`,
     `The week`. C'est le défaut de la maison relais, à l'identique, et il se répare pareil.
     Deux emplacements par langue : la bande des captures et la tuile.
  3. **`prevalece`, et non `vale`** — trois chaînes du portugais. C'est le mot de
     l'application dans les phrases équivalentes ; elle ne garde `vale` que pour
     « vale o ciclo indicado na caderneta », qui dit autre chose — laquelle des deux
     informations employer, et non lequel des deux documents l'emporte.

  Le raisonnement des deux décisions portugaises est écrit **dans l'en-tête de
  `src/contenu/pt.ts`**, et non ici seulement : c'est le fichier qu'on ouvre pour les
  rouvrir.

  **Les trois formes laissées ouvertes le 11 septembre sont tranchées — par le
  dictionnaire, pas par un avis.** Deux étaient des fautes, la troisième ne l'était pas :

  - `Moiescher` → **`Moienter`**. Le LOD donne `Moienter` comme forme de pluriel
    (`Méindegmoienter`, « déi lescht Moienter hunn ech am Gaart geschafft ») ; `Moiescher`
    n'y a aucune occurrence, et `-escher` n'est pas un patron de pluriel luxembourgeois.
  - `dat ganzt Produit` → **`de ganze Produit`**. `PRODUIT1` est masculin au LOD.
  - `stiechen an der Säit` — **CORRECT, à garder.** `STIECHEN2` porte bien le sens locatif
    (« looss de Schlëssel net am Schlass stiechen ! », « wie stécht hanner dëser Affär ? »),
    indépendamment de l'allemand `stecken in`. Ce n'était pas un calque. Registre concret
    plutôt qu'abstrait : un choix, et non une faute.

  **Ce qui restait ouvert est parti chez l'application le 17 septembre 2026** — ticket
  `bus-scolaire-beckerich#20` —, et le ticket #11 de ce dépôt est clos avec lui : il n'y
  avait plus rien d'actionnable ici. Les deux points sont en portugais, et **les deux
  dépôts divergent en attendant la réponse**, ce qui est le prix assumé de la décision de
  l'éditeur du 16 septembre. `por um pai` traduit `un parent` par « un père » — le LOD
  traduit lui-même `Elterendeel` par « um dos pais » —, et la vitrine dit `um dos pais`
  quand l'application dit encore `um pai`, trois fois. `casa de acolhimento` est en droit
  portugais un terme de placement d'enfant en danger (Portaria n.º 450/2023) là où le
  registre d'ici garde `maison relais`, dans les cinq langues, et l'application l'emploie
  encore. Si l'application refuse, c'est la vitrine qui se réaligne : ce qui ne peut pas
  durer, c'est deux mots pour une même institution selon la page qu'on lit.

  `Ziichten` → `Zäiten` est `bus-scolaire-beckerich#19`, ouvert le 16 septembre, et ne
  concerne que l'application : zéro occurrence ici.

  Et surtout : **ce que le dictionnaire tranche est ce qui a une règle.** Le LOD dit que
  `stiechen` a le sens locatif ; il ne dit pas qu'un parent de Biekerech écrirait
  `déi 108 Stroosse stiechen an der Säit` plutôt que quatre autres tournures. Il dit que
  `Affichage` est masculin ; il ne dit pas quel mot mettre à la place. **La réserve
  rétrécit, elle ne se referme pas** — et pour le portugais, aucun corpus institutionnel
  publié au Luxembourg n'est assez large pour arbitrer : ni guichet.public.lu ni
  mobiliteit.lu ne publient dans cette langue.

- **L'anti-spam du formulaire arrête le spam automatique, pas quelqu'un qui vise ce
  site-ci.** Six protections, sans le moindre service tiers : leurre, délai minimal de trois
  secondes, plafonds par champ, compte de liens, cinq envois par heure et par empreinte
  d'adresse, et l'origine déclarée quand le navigateur en déclare une. Elles tiennent le
  bruit, qui est l'essentiel. Ce qu'elles ne tiennent pas est écrit ici plutôt que supposé :

  - **le délai est mesuré par le navigateur**, donc falsifiable — deux messages ont été
    envoyés en `curl` avec `duree: 45000` pendant la mise en service ;
  - **le leurre se contourne dès qu'on lit le HTML** ;
  - **le contrôle d'origine n'est pas une porte** : une origine absente est acceptée, parce
    que la refuser casserait `curl` et les tests de fumée sans arrêter personne. Il ferme le
    formulaire recopié sur une autre page, et rien d'autre ;
  - **le plafond de débit est en mémoire d'un seul exemplaire** : un redémarrage le remet à
    zéro, et plusieurs adresses le contournent.

  Ce que le montage garantit en revanche, et qui est la vraie limite du dégât : **le
  destinataire est dans l'environnement, jamais dans la requête.** Le pire qu'on obtienne
  est de remplir une boîte, pas d'expédier vers l'extérieur. La réserve est de NATURE — un
  captcha hébergé ailleurs ferait entrer un tiers dans la seule page qui n'en a aucun, et
  c'est un prix que le projet refuse. Elle reste écrite pour que personne ne prenne ces six
  protections pour davantage qu'elles ne sont.

- **Vingt kilo-octets de JavaScript depuis le départ de React.** Le poste a été divisé par
  cinq en dix jours, et l'historique ci-dessous dit dans quel ordre. Au départ, premier
  écran, cache vide : **96,7 ko de JS comprimé** pour une
  page entièrement pré-rendue dont l'interactivité se réduit à une liste déroulante, deux
  boutons de thème et des révélations au défilement. Deux requêtes seulement bloquent le
  premier rendu (6,4 ko de document, 6,0 ko de style), donc rien ne presse à l'affichage.
  Ce qui manquait — une limite — a été posé le 8 septembre : `npm run poids`, appelé à la
  fin de `npm run build`, mesure ce que `dist/index.html` NOMME (les imports dynamiques de
  `lenis` ne compte pas, il ne part pas avec la page).
  **L'éditeur avait approuvé 103,6 ko le 10 septembre 2026**, et le chiffre a baissé
  depuis : le budget ne fait plus qu'enregistrer un poids que personne n'avait jugé.

  **Les budgets ont bougé le 11 septembre 2026, et dans les deux sens** — c'est le ticket
  #13, et le marché mérite d'être écrit plutôt que constaté six mois plus tard. Les cinq
  dictionnaires ne sont plus dans le paquet : chacun est un morceau que la page va chercher
  (`src/i18n/registre.ts`), et le pré-rendu annonce celui de SA langue en `modulepreload`.

  | | avant | après | budget |
  | --- | --- | --- | --- |
  | premier écran | 106,4 ko | **96,7 ko** | 110 → **102 ko** |
  | tout le site | 115,7 ko | **120,8 ko** | 120 → **128 ko** |

  Le 14 septembre 2026, le formulaire de contact a ajouté dix-sept chaînes dans les cinq
  langues : le premier écran passe à **98,4 ko** (4 % de marge, budget inchangé) et tout le
  site à **125,4 ko**, dont la marge tombait à 2 %. **Le second budget passe donc à
  136 ko**, et le premier ne bouge pas. C'est l'asymétrie annoncée au découpage : une page
  écrite dans les cinq langues coûte cinq fois plus au plafond théorique qu'à la visite
  réelle, puisque celle-ci ne télécharge qu'un dictionnaire.

  Le premier écran perd 9,7 ko parce qu'un lecteur francophone ne télécharge plus les
  quatre langues qu'il ne lira jamais. Le total en gagne 5, parce que gzip partageait la
  structure des cinq dictionnaires tant qu'ils tenaient dans un seul fichier : comprimés
  séparément, ils passent de ≈ 13,9 à ≈ 18,5 ko. **On paie cinq kilo-octets qu'aucune
  visite ne télécharge pour en économiser dix que toute visite téléchargeait.** Le second
  budget est donc devenu un plafond théorique — il faudrait traverser les cinq langues
  d'affilée pour l'atteindre — et le premier est le seul qui décrive une visite réelle :
  c'est lui qu'on resserre, de 3 % de marge à 5 %, assez pour rattraper une régression qui
  remettrait les dictionnaires dans le paquet.

  Ce que le ticket craignait n'est pas arrivé, et cela a été MESURÉ et non raisonné :
  Chromium, `dist/` servi tel quel, réseau ramené à 400 ko/s et 150 ms de latence, le titre
  du héros relevé à chaque image du chargement jusqu'après l'hydratation — **603 relevés,
  aucun vide.** Le document est déjà pré-rendu : attendre le dictionnaire avant
  `hydrateRoot` ne vide rien, puisque React ne touche au DOM qu'au moment où elle s'y
  accroche. Ce qui arrive quelques millisecondes plus tard n'est pas la page, c'est son
  interactivité — le marché déjà passé pour `lenis`.

  **`motion` est parti le 16 septembre 2026, et les deux budgets BAISSENT pour la première
  fois.** Il ne lui restait que trois emplois — la révélation au défilement, le décompte de
  la bande de chiffres et le rideau d'ouverture — et tous trois tiennent en CSS, avec un
  `IntersectionObserver` (`src/mouvement/useEnVue.ts`) pour savoir quand partir. Son noyau,
  lui, partait avec la page : `LazyMotion` ne différait que ses fonctionnalités.

  | | avant | après | budget |
  | --- | --- | --- | --- |
  | premier écran | 98,0 ko | **70,8 ko** | 102 → **76 ko** |
  | tout le site | 124,7 ko | **93,3 ko** | 136 → **100 ko** |

  Les deux marges sont ramenées à 7 % : assez pour une section de plus, pas pour une
  dépendance de plus. Un budget laissé à 102 ko aurait laissé rentrer une bibliothèque
  entière sans rien dire.

  Ce qui a été VÉRIFIÉ dans un navigateur, et non raisonné : la page parcourue de haut en
  bas dans l'image épinglée de Playwright, **zéro élément resté sous l'opacité 1**, et les
  quatre nombres de la bande arrivés à leur valeur. C'est le seul risque du changement — un
  bloc qui ne se révélerait jamais est un bloc invisible.

  **CINQUIÈME DÉPLACEMENT, le 17 septembre 2026, et il ferme la réserve : React est parti.**
  C'était la dernière question qu'aucun budget ne posait — ce que React fait dans une page
  qu'on lit une fois —, et le dernier poste où il restait une marge d'un ordre de grandeur.
  Ticket #58.

  | | avant | après | budget |
  | --- | --- | --- | --- |
  | premier écran | 70,8 ko | **20,6 ko** | 76 → **22 ko** |
  | tout le site | 93,3 ko | **43,1 ko** | 100 → **46 ko** |

  **Cinquante kilo-octets, 71 % du premier écran** — plus que le retrait de `motion` et le
  découpage des dictionnaires réunis. Les composantes n'ont pas bougé : elles importent
  toujours `react`, et un `resolve.alias` de `vite.config.ts` leur donne `preact/compat`,
  avec les chemins correspondants dans `tsconfig.app.json` pour que `tsc` voie la même
  chose.

  **Ce qui a vraiment coûté, et qui n'est pas le poids : `preact/compat` n'a pas de
  `getServerSnapshot`.** `useNiveauMouvement` portait l'invariant central du dépôt — « le
  premier rendu vaut `aucun` des deux côtés » — par le troisième argument de
  `useSyncExternalStore`, qui n'existe que chez React ; le pré-rendu appelait la mesure,
  lisait `window.matchMedia` et cassait net. Le crochet est donc passé à `useState` +
  `useEffect`, deux crochets universels qui tiennent exactement le même contrat : démarrer à
  `aucun`, mesurer après le montage. **L'invariant n'était pas en cause — c'est la façon de
  l'écrire qui dépendait d'une bibliothèque.**

  Ce qui est écarté, et le restera : **React au pré-rendu et preact au navigateur.** Deux
  moteurs sur le même arbre, c'est deux sources de vérité sur le même produit — le défaut
  que les captures reconstruites ont déjà coûté au projet.

  **VÉRIFIÉ DANS UN NAVIGATEUR, parce qu'aucun test ne pouvait le voir.** jsdom ne calcule
  pas de style : un bloc resté sous l'opacité 0 y est parfaitement rendu, et c'était le seul
  défaut que ce changement pouvait introduire. D'où `npm run hydratation`
  (`scripts/verifier-hydratation.mjs`), qui sert `dist/` et relève dans l'image Playwright
  épinglée, **pour les cinq langues** : aucune plainte du navigateur, **zéro élément resté
  sous l'opacité 1** une fois la page parcourue de haut en bas, les quatre nombres de la
  bande arrivés à leur valeur, le bouton de thème qui répond et la liste des langues qui
  navigue. La CI le rejoue dans un travail dédié.

  Deux choses ont bougé ailleurs, et elles disent quelque chose du reste : un test du
  pré-rendu cherchait `value="fr" selected` là où preact écrit `selected value="fr"` —
  **l'ordre des attributs appartient au moteur de rendu, pas au produit**, et l'assertion a
  été réécrite pour chercher l'option choisie plutôt qu'une sous-chaîne ; et
  `Selecteurs.tsx` lit maintenant `evenement.currentTarget.value`, qui est typé, au lieu de
  `evenement.target.value`, qui ne l'était que chez React.

  **Elle a cessé d'être une question le 17 septembre 2026 : elle est MESURÉE** — ticket #58.
  Un alias `resolve.alias` vers `preact/compat`, dix lignes dans `vite.config.ts` et rien
  de touché dans les composantes, construit les cinq langues et passe `npm run poids` :

  | | React | preact/compat | budget actuel |
  | --- | --- | --- | --- |
  | premier écran | 70,8 ko | **20,7 ko** | 76 ko |
  | tout le site | 93,3 ko | **43,2 ko** | 100 ko |

  **Cinquante kilo-octets, 71 % du premier écran** — plus que le retrait de `motion` et le
  découpage des dictionnaires réunis. Ce n'est donc plus l'ampleur du gain qui est en
  suspens, c'est son prix, et il tient en une ligne : **`preact/compat` n'a pas de
  `getServerSnapshot`.** Le pré-rendu appelle directement la mesure, lit `window.matchMedia`
  et casse net — c'est l'invariant central du dépôt, « le premier rendu est toujours
  `aucun`, des deux côtés ». Un garde le fait construire, mais ne dit rien de l'hydratation,
  que preact ferait mesurer aussitôt là où React réemploie `getServerSnapshot`. S'y ajoutent
  vingt-deux tests qui suivent React et non l'alias, et une vérification d'hydratation qui
  se fait dans un navigateur, pas dans un test — même risque que le retrait de `motion` : un
  bloc resté sous l'opacité 0 ne se voit dans aucune assertion.

  La sortie préférable est écrite dans le ticket : rendre `useNiveauMouvement` indépendant
  de `useSyncExternalStore`, un `useState` + `useEffect` démarrant à `aucun` tenant
  exactement le même contrat. **Ce qui est écarté d'avance, c'est React au pré-rendu et
  preact au navigateur** : deux moteurs sur le même arbre, c'est-à-dire deux sources de
  vérité sur le même produit — le défaut que les captures reconstruites ont déjà coûté au
  projet.

- **Les contrastes sont calculés, pas mesurés à la pipette — réserve ACCEPTÉE.**
  `npm run contraste` calcule ce que le navigateur devrait afficher ; il ne lit pas
  l'écran. La refonte a rendu ce calcul plus fiable — les surfaces sont opaques, il n'y a
  plus d'empilement de voiles à simuler — mais pas différent de nature.
  **L'éditeur a regardé le résultat le 10 septembre 2026 et le juge bon.** La réserve ne se
  referme donc pas et n'attend plus rien non plus : elle est de nature, pas d'état. La
  refermer demanderait un colorimètre posé sur un écran, ce qu'aucune commande de ce dépôt
  ne remplacera ; elle reste écrite pour que personne ne prenne le vert de
  `npm run contraste` pour une mesure.

- **Les captures dépendent de l'environnement qui les produit.** Réserve inchangée sur le
  fond : six fichiers sur vingt-quatre différaient entre le conteneur et une machine de
  développement — les `semaine-*`, seul écran qui porte une carte Leaflet. D'où
  `npm run captures:conteneur`, et la règle qu'on ne commite que sa sortie. Avec quarante
  fichiers, l'écart attendu passe mécaniquement à dix.
  **Ce qui était inconnu — le jour où l'étiquette du conteneur changerait — est désormais
  épinglé** : l'image est référencée par son empreinte
  (`imagePlaywright` dans `scripts/captures.source.json`, écrite là et nulle part ailleurs),
  et non plus par `v1.62.1-noble`, que Microsoft republie. Monter d'image devient une
  décision datée, avec sa procédure dans `CLAUDE.md`. Ce que cela NE fait pas : rendre les
  captures reproductibles partout — la carte Leaflet reste sensible au rendu. La réserve se
  reformule donc, elle ne se referme pas.
  **Ce qui a été appris le 17 septembre 2026, et qui change la nature de la réserve :**
  l'irreproductibilité des `semaine-*` n'était pas celle du rendu de la carte. Quand
  l'application est passée à une carte chargée SUR DEMANDE, cinq fichiers sur dix se sont
  mis à changer d'une exécution à l'autre **dans la même image épinglée** — donc sans que
  l'appareil varie. La cause : un clic de Playwright défile jusqu'à sa cible, et Leaflet
  fixe son origine en pixels à l'instant où il s'initialise. Le clic est désormais donné
  dans la page, depuis le haut du document ; trois exécutions locales et l'intégration
  continue rendent les quarante mêmes fichiers. Une capture doit maintenant en outre être
  **stable en image** — deux prises identiques — et non plus seulement posée sur un DOM qui
  s'est tu : Leaflet replace ses tuiles par `transform`, ce qu'aucun `MutationObserver` ne
  voit.

  *Note pratique, reprise le 9 septembre :* le script photographie l'application telle
  qu'elle est dans `DEPOT_APP` et INSCRIT la révision trouvée ; c'est l'intégration continue
  qui, ensuite, extrait cette révision pour comparer. Régénérer ne demande donc pas de
  déplacer le dépôt frère — **et il ne faut pas le faire**, il peut être sur une branche de
  travail. Un clone jetable et `DEPOT_APP` suffisent (recette dans `CLAUDE.md`).

### Réserves levées

- *« L'instant simulé des captures est encore une date à venir. »* — Levée le
  16 septembre 2026, constatée dans le dépôt le 17. `INSTANT_DEMO` vaut
  `2026-09-15T05:25:00.000Z`, `heros.legende` dit « 15 septembre 2026, 07:25 » dans les
  cinq langues et `scripts/captures.source.json` porte le même instant : la date accolée au
  mot « réelle » est passée, comme le veut la décision du 14 septembre (ticket #24).

  **Ce qui reste vrai et ne se périme pas**, parce que c'est ce qu'il faudra relire au
  prochain regel : prendre le MARDI D'ÉCOLE LE PLUS RÉCENT DÉJÀ ÉCOULÉ, et reporter la même
  date dans `heros.legende` des cinq langues — **les deux bougent ensemble ou pas du
  tout**, sans quoi la phrase et l'écran se contredisent sous les yeux du lecteur. Le regel
  coûte en outre quarante fichiers dans le conteneur épinglé. La règle entière est en
  sixième propriété de `INSTANT_DEMO`, dans `src/contenu/captures.ts` — c'est le fichier
  qu'on ouvre pour la changer, et il porte aussi pourquoi reculer n'est pas toujours
  possible : le 14 septembre, aucune date passée ne convenait, l'année 2025/2026 étant
  `partiel: true` dans le `vacances-lu.json` de l'application.

  Ce que cet épisode a appris, et qui vaut plus que la réserve : **rien dans le dépôt ne
  mesure qu'une date écrite en dur est encore à venir.** Celle du 22 septembre avait été
  choisie onze jours en avance, `npm run verifier` était vert, et personne ne l'a vu.

- *« Le formulaire de contact n'a jamais servi en vrai. »* — Levée le 15 septembre 2026,
  **et elle a coûté un message avant de se lever**. La chaîne est aujourd'hui prouvée de
  bout en bout — navigateur, nginx, relais, SMTP authentifié d'OVH, `admin@schoulbus.lu` —
  en-têtes lus par l'éditeur.

  Ce qu'elle a appris, et qui vaut plus que la réserve : **`{"etat":"envoye"}` ne prouvait
  pas la remise.** Le relais répond après que `sendMail` a résolu, c'est-à-dire après
  l'ACCEPTATION par le serveur de soumission. OVH a ensuite rejeté le premier message en
  550 5.7.1 — le `From` était `formulaire@bas.lu` pour un compte authentifié
  `admin@schoulbus.lu`, et **le domaine doit s'aligner** ; un alias ne suffit pas. Le rejet
  est asynchrone : il part en rapport de non-remise, le relais ne le voit jamais, et le
  visiteur a lu « message envoyé ». Corrigé par le ticket #41 — l'expéditeur est passé sur
  le domaine authentifié, et `desalignementExpediteur()` empêche désormais le service de
  démarrer sur ce défaut plutôt que de le découvrir dans trois mois.

  Le raisonnement SPF du dépôt n'était pas faux, il concluait au mauvais endroit : ce n'est
  pas le SPF qui décide de l'expéditeur, c'est la politique de soumission d'OVH, en amont.
  **Le SPF de `schoulbus.lu` était déjà correct et n'a pas été touché.**

- *« Les domaines sont sur un service qui ne construit pas le compose. »* — Levée le
  15 septembre 2026. `schoulbus.lu` et `www.schoulbus.lu` sont passés sur le compose
  `vitrine-relais`, coupure mesurée à **41 secondes** sur `www`. Trois choses apprises, et
  écrites dans `CLAUDE.md` parce qu'elles se retrouveraient difficilement :

  1. **`domain.update` ne déplace pas un domaine d'une application vers un compose** — il
     rend 200 et ignore silencieusement `composeId`. Il faut supprimer puis recréer.
  2. **Le middleware doit porter son fournisseur** : `redirect-to-www-schoulbus@file`. Les
     étiquettes d'un domaine de compose viennent du fournisseur *docker*, où un nom nu est
     cherché sous `…@docker`, introuvable — **et Traefik jette le routeur entier**. L'apex
     a rendu 404 sans que rien n'explique pourquoi.
  3. **`compose.deploy` rend 200 « queued » bien avant que l'enregistrement de déploiement
     n'existe** : sonder juste après lit l'ANCIEN déploiement, `done`, et fait croire que
     c'est fini.

  L'ancienne application a servi de filet, sans domaine attaché, jusqu'au
  **17 septembre 2026** : supprimée ce jour-là, trois jours avant l'échéance prévue, les
  trois conditions tenant (aucun domaine attaché, `www` en 200, `POST /api/contact` en
  400). Il n'y a plus de filet, et il n'y en a plus besoin — la production a été constatée
  saine après coup : apex **301**, `www` **200**, `/pt/` **200**, relais **400**.

- *« La vitrine est plus précise que l'application qu'elle décrit. »* — Levée le
  15 septembre 2026, ticket #15, et **par le dépôt frère** : sa page « Limites » nomme
  désormais le prénom qui part chez Google Agenda, et l'application renvoie vers le
  formulaire unique de la vitrine plutôt que d'en construire un second.

  **Ce que cela crée, et qu'il faut savoir avant de toucher aux adresses** : cinq adresses
  de la vitrine sont maintenant une dépendance de l'application — `/contact/` pour le
  français, `/{langue}/contact/` pour les quatre autres, construites en un seul endroit
  là-bas (`src/lib/contact.ts`). Renommer le segment `contact`, ou changer la règle « le
  français à la racine, les autres sous leur segment », casse cinq liens **dans un dépôt qui
  ne le verra pas passer**. Les cinq répondaient 200 le 15 septembre 2026.


- *« Le texte dormant de l'interrupteur affirme ce qui n'est plus vrai. »* — Levée le
  14 septembre 2026, ticket #24, par une décision et non par une réécriture.
  `final.bientot` et `general.bientot` disent, dans les cinq langues, que l'application est
  « encore en développement ». Elles dorment derrière `APP_PUBLIEE === true`, donc rien de
  faux n'est servi ; la crainte était qu'un jour l'interrupteur se referme pour cause
  d'**indisponibilité**, et serve alors d'un seul geste une affirmation fausse en cinq
  langues. **Décision de l'éditeur : ce cas n'arrivera pas, parce que l'interrupteur ne se
  refermera que pour le motif qu'il annonce.** L'application est publiée mais elle est en
  test, et c'est pour cela — et pour cela seulement — qu'on la retirerait du public ; une
  panne d'hébergement, elle, se répare chez l'hébergeur et non en commitant une constante.
  Le motif est écrit dans `src/config.ts`, à côté de `APP_PUBLIEE`, parce que c'est ce
  fichier qu'on ouvre pour refermer l'interrupteur. **Ce qui rouvrirait la réserve** : que
  l'application sorte du test et soit tenue pour finie. Ce jour-là, les deux clés doivent
  être réécrites dans les cinq langues AVANT que l'interrupteur puisse servir à nouveau.

- *« Le thème sombre est une dérivation, pas une maquette. »* — Levée le 10 septembre 2026.
  Ce qu'elle demandait était un avis humain sur le GOÛT du vert-noir : le calcul était fait
  (pire couple à 6,12:1, plus confortable qu'en clair), la page entière avait été capturée
  dans les deux thèmes, et personne d'autre que la machine n'avait donné son avis.
  L'éditeur a regardé et approuvé. Ce qu'elle couvrait reste vrai et doit rester su : les
  valeurs sombres — crème inversé en vert-noir, sarcelle et corail éclaircis — ont été
  construites ici en tenant les rôles et la sémantique des deux accents, et **la maquette
  approuvée ne définit que le thème clair.** Une reprise de la palette sombre repart donc
  d'une dérivation, pas d'une source.

- *« La page n'a toujours pas été ouverte sur un vrai téléphone. »* — Levée le
  10 septembre 2026 : l'éditeur l'a ouverte. Ce qu'un émulateur ne rend pas, et que la
  réserve nommait depuis le début, a été vu — les polices du système, la barre d'adresse
  qui mange la hauteur, les marges de sécurité d'un écran à encoche, posées dans la feuille
  de style et jamais vues à l'œuvre.
  La barre de commandes était déjà sortie de la réserve avant cela, et par le même chemin :
  c'est un signalement depuis un téléphone qui avait montré les cinq segments de langue
  repliés en deux rangées. La liste déroulante qui les remplace a été mesurée et
  photographiée dans Chromium, au doigt, à 320, 360, 393, 430, 768 et 1 280 px, dans les
  deux thèmes — la rangée d'actions demande 331 px, tient sur une rangée à partir de
  393 px, et n'en demande deux qu'à 320 px, où il ne lui reste que 296 px.

- *« Le conteneur n'a pas encore tourné ailleurs qu'ici. »* — Levée le 9 septembre, sur la
  production. Le point qu'elle demandait de surveiller est vérifié : **`Strict-Transport-Security`
  n'est posé qu'une fois** — Traefik ne le repose pas, `Cache-Control` non plus. Les six
  en-têtes de sécurité arrivent intacts, `/index.html.gz` et `/index.html.br` répondent 404,
  le QR et les vignettes portent leur semaine de cache, `/de` renvoie 301, l'apex redirige
  vers `www`, et `/sitemap.xml` porte le `lastmod` que la production n'avait jamais eu.

  Relevé dans un navigateur sur le site publié, tant qu'à faire : le changement de langue
  emmène `lang`, le `<title>` et la canonique, le bouton Précédent ramène la page, et la
  console ne dit rien.

- *Note du 9 septembre, qui n'était pas une réserve mais qui a coûté du temps :*
  `npm run jetons:verifier` a été rouge toute une session sans qu'aucun jeton n'ait bougé
  ici. Le dépôt frère était sorti sur une branche de travail, et la vérification comparait
  donc la vitrine à des jetons non publiés. `sync-jetons.mjs` honore désormais `DEPOT_APP`,
  comme `build-chiffres.mjs` et `captures.mjs` le faisaient déjà — il était le seul des
  trois à ne pas le permettre, et c'est précisément celui dont on avait besoin pour montrer
  que la dérive n'existait pas. Vérifié contre le `main` de l'application : identiques.
  **La leçon générale, et elle vaut pour les chiffres autant que pour les jetons : ce qui
  est à côté sur le disque n'est pas ce qui est en ligne.**

- *« Les captures dépendent de l'environnement qui les produit. »* — **Une part de cette
  réserve n'était pas de l'environnement, c'était un défaut.** Le cadrage de l'écran `plan`
  — le seul des quatre qui se prenne en défilant jusqu'au premier tableau — se calculait
  AVANT toute attente de stabilité du document, et l'attente venait après. Sur cette
  machine, trois exécutions de suite, dont une en `root` comme l'intégration continue,
  rendaient des fichiers identiques à l'octet ; sur le runner, plus lent, trois
  `plan-*-sombre` sur cinq sortaient différents. C'est l'intégration continue qui cadrait
  juste, et la machine de développement qui cadrait trop tôt.

  Le cadrage se prend désormais sur un document qui s'est tu, et se reprend tant que la
  position calculée change. Les dix fichiers `plan-*` sont régénérés — ils convergent vers
  les tailles exactes que la CI avait calculées, ce qui est la confirmation du diagnostic —
  et deux exécutions consécutives rendent maintenant les mêmes octets.

  **Ce qui reste de la réserve** est ce qu'elle disait d'abord : les `semaine-*` portent une
  carte Leaflet, et rien ne garantit qu'ils traversent un changement d'étiquette du
  conteneur. Mais la leçon du jour est plus utile que la réserve : *un fichier qui se
  reproduit trois fois de suite sur une machine n'est pas pour autant déterministe.*

- *« La vitrine décrit une application plus ancienne que celle qui est en ligne. »* — Levée
  le 9 septembre. Les quarante captures sont reprises à `185ebe1`, le `main` de
  l'application, et « Sept questions » est devenu « **Six** questions » dans les cinq
  langues : l'assistant compte six étapes (`enfant`, `adresse`, `matin`, `midi`, `soir`,
  `recapitulatif`), et la capture affiche maintenant « Étape 1 sur 6 » à côté de la phrase.
  Les deux ont bougé dans le même lot, comme la réserve le demandait.

  **Le script a dû apprendre un écran de plus.** Il échouait sur un clic introuvable, et le
  diagnostic écrit dans l'ancienne réserve — « l'écran d'avertissement a bougé » — était
  faux : le libellé « J'ai compris » n'avait pas changé d'un caractère. Ce qui avait changé,
  c'est qu'un écran le PRÉCÈDE désormais, `ChoixLangueInitial`, ajouté par l'application
  pour une raison qu'on ne peut qu'approuver — « un parent lusophone à qui on sert
  l'avertissement en français ne l'a pas lu, il l'a cliqué ». `captures.mjs` franchit donc
  trois portes au lieu de deux, et clique la langue par son attribut `lang` : les noms de
  langues sont écrits chacun dans le leur et ne vivent pas dans les dictionnaires JSON.

  **Ce qui a été revérifié contre `main` à cette occasion**, puisque quarante-neuf révisions
  avaient passé :

  - les nombres du héros et de l'appel final — 07:25, 07:45, 16 min, Kneppchen, Léa · Noah —
    sont ceux de la nouvelle capture, inchangés ;
  - `npm run chiffres` relancé sur `main` ne change **rien** : 7 lignes, 17 arrêts,
    1 162 adresses, plan valide au 18 décembre 2026 ;
  - la limite « à 4,5 km/h » tient (`VITESSE_MARCHE_KMH = 4.5`) ;
  - les quarante fichiers pèsent 1 700 ko, soit 340 ko par langue, sous le budget de 480.

  Deux observations faites en passant, qui ne sont pas des défauts mais qu'il vaut mieux
  écrire :

  - **« majorés d'un tiers » est un arrondi.** Le facteur de détour de l'application est
    `FACTEUR_DETOUR = 1.35`, soit 35 % et non 33 %. Sur une phrase qui annonce une
    estimation, l'écart est sans conséquence — mais c'est une approximation, pas une
    citation.
  - **L'application a désormais des comptes** (`Espace agents`, `/connexion`, `/comptes`).
    Ils sont « réservés aux personnes autorisées par la commune » : la promesse « hors
    ligne, sans compte » que la vitrine fait AUX PARENTS reste vraie. Elle cesserait de
    l'être le jour où un parent aurait un compte, et c'est une phrase qui figure dans les
    cinq `meta.description`.

- *« Ce que l'application envoie à Google Agenda n'est pas nommé ici. »* — Vérifié le
  8 septembre, et **c'était pire que la réserve ne le disait**. Elle parlait d'un manque ;
  c'était une contradiction. La note écrivait « Ni votre adresse, **ni les prénoms**, ni
  les cycles » — la seule affirmation de la vitrine que l'application ne tenait pas, celle
  que le premier principe du projet existe pour empêcher.

  Les trois faits, vérifiés un par un :

  - `bus-scolaire-beckerich/src/lib/agenda/evenements.ts:127` construit le titre de
    l'événement comme `` `${ctx.enfant.prenom} — ${libelleTrajet}` `` ;
  - `google.ts:378` l'envoie en `summary` et le nom de l'arrêt en `location`, et
    `google.ts:439` nomme l'agenda `Bus scolaire — {prénom}` ;
  - **l'intégration est active en production** : le paquet servi par `app.schoulbus.lu`
    porte un identifiant client Google réel (`…apps.googleusercontent.com`), et
    `googleConfigure()` ne demande rien de plus que ce suffixe.

  Ce qui a changé ici, dans les cinq langues : la note nomme **trois** choses au lieu de
  deux, la limite qui les énumère aussi, et « ni les prénoms » a disparu.

  **Et le cadrage du « 0 » a dû être resserré**, ce qui est la décision de ce lot et mérite
  d'être discutée. Le libellé disait « donnée de famille envoyée à un serveur » : un prénom
  est une donnée de famille et Google est un serveur, le zéro était donc devenu faux sous
  sa propre définition. Il porte désormais sur ce qui part **sans qu'on le demande**, ce
  qui reste vrai, reste la chose qu'un parent veut savoir, et garde au chiffre sa fonction.
  Le raisonnement est écrit à ses trois endroits : `src/contenu/type.ts`,
  `scripts/build-chiffres.mjs` et `CLAUDE.md`.

  **Ratifié le 10 septembre 2026, on garde la formulation resserrée.** La décision avait
  été prise sur délégation explicite de l'éditeur ; il l'a confirmée. Le motif, pour qui la
  rouvrirait : `chiffres.envoi` dit « donnée de famille qui part sans que vous le
  demandiez » et non « envoyée à un serveur », la seconde formulation étant fausse sous sa
  propre définition dès qu'un parent exporte vers Google Agenda. La première est vraie et
  laisse au chiffre sa fonction, la nuance étant portée par `chiffres.envoiNote`, qui nomme
  les trois choses qui sortent. **C'est le couple qui rend le zéro honnête : ne pas rouvrir
  l'un sans rouvrir l'autre** — et c'est le libellé le plus lu de la page. Les trois
  endroits ont été revérifiés d'accord à cette date.

  **Ce que ce lot NE corrige pas, et qui reste ouvert ailleurs** : la page « Limites » de
  l'application ne nomme toujours pas ce flux. La vitrine est maintenant plus précise que
  l'application qu'elle décrit — l'inverse du défaut habituel, mais un écart quand même, et
  il se répare dans `../bus-scolaire-beckerich`, pas ici.

- *« Le titre luxembourgeois du héros fait 24 signes sur 24. »* — Le piège n'est pas
  désamorcé, il est SIGNALÉ, et c'est la bonne réponse : la limite est réelle (76 px dans
  1 024 px utiles), et raccourcir le titre luxembourgeois demanderait précisément la
  relecture native qui manque. Ce qui a changé le 8 septembre :

  - le nombre a un nom et un seul endroit, `SIGNES_MAX_TITRE` dans `src/contenu/type.ts`,
    avec le calcul dont il sort ;
  - le test relève **toutes** les lignes fautives des cinq langues, avec leur longueur et
    leur texte, et dit quoi faire — au lieu d'un « expected 25 to be less than or equal to
    24 » dont rien ne disait d'où venait le 24 ;
  - `npm run assets:partage` **refuse de dessiner** une ligne trop longue. Les deux
    gardiens ne couvrent pas le même moment : le test attrape la retouche, le script
    attrape la régénération lancée sans avoir relancé les tests.

  Vérifié en abaissant la limite à 20 : le script s'arrête sur l'allemand, le test relève
  l'allemand, le luxembourgeois et l'anglais. Les cinq vignettes régénérées sont
  identiques octet pour octet.

- *« Ce que le conteneur produit et que nginx ne sert pas. »* — Levée le 8 septembre, les
  quatre points. Les trois premiers sont **mesurés**, avant et après, sur la vraie
  `nginx.conf` du dépôt : nginx a été installé sans root sur cette machine (comme Chromium
  avant lui) et sert `dist/` sur un port haut, la configuration n'étant réécrite que pour
  son `listen`, sa racine et le chemin de son inclusion.

  - **Brotli ne sert plus à rien, donc il n'est plus produit.** `nginx:alpine` ne sait pas
    servir de `.br` et le bloc `location` que le `Dockerfile` annonçait n'a jamais existé :
    mesuré, `Accept-Encoding: br` recevait **27 472 octets non comprimés** là où
    `gzip_static` en rend 6 594. On payait la compression la plus lente à chaque
    construction pour des fichiers que personne ne recevait. Reste `gzip -9`, qui marche.
  - **`/index.html.gz` répondait 200 en `application/octet-stream`** — une seconde adresse
    pour chaque page, que rien n'annonce et qu'un moteur peut trouver. `.gz` et `.br` sont
    en 404 ; `gzip_static`, qui sert le fichier en interne sans passer par un bloc
    `location`, est vérifié intact sur `/`, `/de/`, `/assets/*.css` et `/sitemap.xml`.
  - **Les images de la racine sont passées de `no-cache` à une semaine**, comme les
    captures et pour la même raison — pas d'empreinte, engendrées par script. Le QR est
    préchargé sur chaque page ; il repartait à chaque visite. L'expression régulière est
    ancrée sur la racine (`^/[^/]+\.`) : sans cela elle aurait repris à `/assets/` son
    cache d'un an, un bloc en expression régulière l'emportant sur un bloc en préfixe.
  - **Le `lastmod` revient**, en supprimant le réglage plutôt qu'en le posant.
    `.dockerignore` n'exclut plus `.git` et l'étape de construction installe `git` : le
    script lit la date du dernier commit de contenu, comme sur une machine de
    développement. `DATE_CONTENU` reste pour une archive sans historique. **Un réglage dont
    l'oubli est silencieux et permanent n'est pas un réglage, c'est un défaut** — et il
    l'était depuis la première mise en ligne.

  **L'image a depuis été construite et interrogée**, Docker ayant été installé le
  9 septembre. Tout ce qui n'était que raisonné est mesuré : `apk add git` s'installe,
  `.git` arrive bien dans le contexte, et `/sitemap.xml` porte enfin un
  `<lastmod>2026-09-09</lastmod>` — la balise que la production n'avait jamais eue.
  `gzip_static` sert 6 641 octets là où l'identité en rend 27 648 ; `/index.html.gz` et
  `/index.html.br` répondent 404 ; le QR et les vignettes portent une semaine de cache, les
  captures la leur, `/de` renvoie 301 ; l'image ne contient plus **aucun** fichier `.br`
  (dix-huit `.gz`) ; les six en-têtes de sécurité sont présents sur la page comme sur une
  image, une adresse inventée tombe en 404, et la sonde de santé passe au vert.

  Ce qui reste inconnu est ce que dit la réserve suivante, et elle seule : le conteneur n'a
  jamais tourné derrière Traefik.

- *« La langue ne va pas jusqu'au bout de la page. »* — Levée le 8 septembre, les trois
  points, et vérifiée dans Chromium sur la page construite.

  Le `<noscript>` est **engendré par langue** (`blocNoscript`), et `index.html` n'en porte
  plus qu'un repère vide que le pré-rendu remplit. Il ne demande qu'**une** chaîne nouvelle
  par langue : ses deux liens réemploient `general.ouvrirApp` et `independance.lien`, déjà
  relus. Conséquence non prévue mais bienvenue : ce bloc n'est plus « le seul endroit que
  l'interrupteur ne couvre pas » — `APP_PUBLIEE` y décide comme ailleurs, et le test qui
  tenait l'invariant à la main le vérifie maintenant dans les cinq langues.

  Le changement de langue **emmène tout l'en-tête** : `<title>`, description, canonique,
  `og:url`, `og:title`, `og:description`, `og:locale` et les vignettes. Le calcul est
  descendu dans `src/i18n/metadonnees.ts`, d'où le pré-rendu et le navigateur le lisent
  tous les deux — deux calculs séparés, c'est une page allemande sous un titre français,
  et c'est précisément ce qui arrivait. Le premier appel, à l'hydratation, repose ce que le
  pré-rendu avait écrit : si les deux divergeaient un jour, cela se verrait ici plutôt que
  dans un résultat de recherche.

  Le **bouton Précédent** ramène la page avec l'adresse : un écouteur `popstate` fait face
  au `pushState`. Relevé dans Chromium : `/` → `/de/` (titre, canonique et `og:locale`
  allemands) → Précédent → `/` et tout revient en français, `<h1>` compris.

  Quatre tests le tiennent (`src/tests/langue.test.ts`), vérifiés rouges sur l'ancien code.
  **La contrepartie est une réserve, pas une victoire** : les cinq chaînes `meta.sansScript`
  sont des premières rédactions de plus en luxembourgeois, en portugais et en anglais —
  elles rejoignent la réserve de relecture native, en tête de cette liste.

- *« "Réduire les animations" ne réduit pas encore tout. »* — Levée le 8 septembre, les
  trois tiers. Tout est mesuré sur la page CONSTRUITE et servie par `npm run preview`,
  avant et après : le serveur de développement injecte sa CSS en JavaScript, si bien que
  rien n'y est peint avant l'hydratation et que les trois défauts y sont invisibles. C'est
  le piège de méthode à retenir de ce lot.

  1. **Les délais.** Le bloc `prefers-reduced-motion` remettait les durées à 0,01 ms et
     laissait les `animation-delay` de l'entrée du héros, qui vont jusqu'à 0,72 s : sous la
     préférence, l'étiquette apparaissait à 71 ms, le titre à 183, la capture à 400, la
     légende à 783 — une apparition instantanée, mais étalée sur près d'une seconde. Les
     quatre arrivent maintenant ensemble, à 85 ms. Deux lignes (`animation-delay` et
     `transition-delay`), comme annoncé.
  2. **`Revele` défaisait le pré-rendu.** Le premier rendu vaut toujours `aucun` — c'est
     ce que rend `getServerSnapshot`, et donc aussi l'hydratation — puis la mesure
     remplaçait la balise nue par une balise `motion`, qui reposait son `initial`.
     Relevé à 1 280 × 1 800 : dix blocs déjà peints (les quatre chiffres, leur note,
     l'en-tête de bande, les quatre cartes d'écran) repassaient sous l'opacité 1 à 86 ms
     pour n'en ressortir qu'entre 575 et 742 ms. Un bloc déjà à l'écran quand le mouvement
     est autorisé garde désormais sa balise nue : il n'a rien à révéler, il est lu. Après :
     zéro.
  3. **Le rideau couvrait tous les téléphones.** Il ne s'abstenait qu'au niveau `aucun` ;
     or un appareil tactile vaut `reduit`. Mesuré à 393 px, pointeur grossier : le rideau
     couvrait la page de 95 à 1 576 ms. Il ne se monte plus qu'au niveau `complet`, comme
     le défilement doux et le curseur, qui s'abstiennent déjà à ce niveau-là. Après :
     jamais sur tactile, inchangé au bureau (82 → 1 556 ms). **Trois tests le tiennent**
     désormais dans `niveau-mouvement.test.ts` — vérifiés en sens inverse, c'est-à-dire
     rouges sur l'ancien code.

- *« Deux cibles tactiles sous 44 px. »* — Levée le 8 septembre. Les deux sont relevées à
  320, 360, 393, 430, 768 et 1 280 px, pointeur grossier : plus aucune cible sous 44 px.
  Chacune a demandé un geste différent, et c'est la seconde qui vaut d'être retenue.

  Le lien « Lire la page "Limites" » n'avait que la hauteur de sa ligne — **174 × 19 px**
  mesurés ici. Il prend la boîte des boutons (`min-block-size: var(--cible)`), et sa marge
  au-dessus se resserre d'un cran pour que le texte reste où la maquette le pose. La flèche
  décorative passe d'une espace dans `content` à un `gap` : dans une boîte flexible, l'espace
  de tête aurait été avalée.

  La marque de l'en-tête, elle, ne pouvait PAS s'élargir. Sous 26 rem, `.marque__nom`
  disparaît et il ne reste que la vignette, 30 px. Lui donner `min-inline-size: var(--cible)`
  refermait bien la réserve — et faisait passer l'en-tête de une rangée à deux à 393 px,
  la largeur de téléphone la plus répandue : la barre y dispose de 369 px et la marque plus
  les actions en demandent **exactement 369**. Quatorze pixels de plus, et la barre se
  replie. La cible est donc posée par-dessus, en `::after` absolu, hors du calcul de la
  rangée : zone cliquable mesurée à 44 × 44, boîte de mise en page inchangée à 30, en-tête
  à une rangée comme avant. **Le premier correctif était vert à `npm run verifier` et
  cassait la mise en page** — la porte ne mesure pas les rangées, seul un relevé avant/après
  pouvait le voir.

- *« Un contexte WebGL par composante qui bouge. »* — Levée le 8 septembre, et la réserve
  se trompait deux fois. Le crochet n'était pas appelé onze fois mais **trente-neuf**, et
  ce n'est pas lui qui faisait tomber le navigateur sans écran : l'onglet tombe aussi avec
  `getContext` neutralisé, c'est l'environnement de cette machine. Mesuré à 1 440 px, avant
  et après, sur la même sonde : trente-neuf contextes `webgl2` dont aucun n'était relâché
  → **un** ; 235 objets `matchMedia` → **quatre** ; 117 écouteurs `change` permanents →
  **trois** ; vingt-trois « Too many active WebGL contexts » → **zéro**. La décision vaut
  pour la page entière : elle vit dans un magasin de module lu par `useSyncExternalStore`,
  dont le `getServerSnapshot` garde l'arbre servi à `aucun`. Le test qui prétendait tenir
  cette règle regardait le rendu client, déjà mesuré, et acceptait donc deux réponses.

- *« Le segment de thème choisi ne se disait pas choisi. »* — `useTheme` lisait
  `data-theme` **pendant le rendu** : `auto` au pré-rendu, où l'attribut n'existe pas, et
  `clair` dans le navigateur, où le script en ligne l'a déjà posé. L'hydratation ne rattrape pas un
  attribut divergent, et son avertissement est retiré du paquet de production : la page
  s'affichait dans le bon thème avec `aria-pressed="false"` sur les deux segments, sans
  aucune erreur en console. **Le défaut ne frappait que les visiteurs ayant choisi** —
  c'est-à-dire les seuls pour qui le script anti-clignotement existe. L'état part
  désormais de `auto` des deux côtés, l'attribut se lit dans un effet, et le premier
  passage de l'effet d'application suit le script au lieu de l'effacer : sans cette garde,
  le correctif ramenait le clignotement qu'il venait d'éviter.

- *« La vitrine tenait un plan sur une parole que la commune n'avait plus donnée. »* —
  `chiffres.ts` annonçait une confirmation orale et une validité jusqu'en juillet 2027 ;
  l'application donnait la confirmation **écrite** depuis la brochure 2026/2027 et arrêtait
  le plan au 18 décembre 2026, à cause du nouveau campus. La limite disait donc le
  contraire de la page vers laquelle elle renvoie. Les chiffres sont repris, la limite est
  réécrite dans les cinq langues autour de la date, un test lie les deux — et
  l'intégration continue régénère désormais `chiffres.ts` à chaque révision. **C'était le
  seul fichier engendré-et-commité que rien ne revérifiait**, ce qui est exactement
  pourquoi c'est celui qui a vieilli. À la différence des captures, la comparaison se fait
  sur la branche par défaut de l'application : une capture est la photographie d'une
  version, un chiffre est une affirmation sur le plan d'aujourd'hui. Le prix est assumé —
  un changement de données là-bas fera rougir la CI d'ici.

- *« L'origine par défaut désignait un hôte qui redirige. »* — `schoulbus.lu` répond 301
  vers `www.schoulbus.lu`. Le `Dockerfile` portait seul la bonne valeur ; `vite.config.ts`,
  `scripts/prerendu.mjs`, `src/config.ts`, le test de fumée de la CI et l'exemple de ce
  README retombaient tous sur l'apex. Une construction lancée hors de Dokploy écrivait donc
  des canoniques, six `hreflang` et dix `<loc>` vers une redirection, sans que rien ne le
  dise — le bon hôte en ligne ne tenait qu'à un défaut d'argument que personne ne
  vérifiait. Deux tests le tiennent désormais.

- *« Le nuage WebGL n'a été vu qu'à l'arrêt. »* — Il n'y a plus de nuage WebGL. `Fond.tsx`,
  `fond.glsl.ts` et le curseur personnalisé ont été retirés avec le dégradé qu'ils
  animaient. La réserve disparaît avec son objet, ce qui est la seule bonne façon d'en
  refermer une.

- *« La construction n'a pas été vérifiée. »* — `npm run verifier` passe : 81 tests sur 81,
  contrastes tenus dans les deux thèmes, jetons conformes à l'application. `npm run build`
  pré-rend les cinq langues et leurs pages d'indépendance.

- *« Il manque seize captures et cinq vignettes de partage. »* — Les quarante captures ont
  été engendrées dans le conteneur épinglé, et les vingt-quatre existantes en sont
  ressorties **octet pour octet identiques** : la reproductibilité est vérifiée, pas
  supposée. Les cinq vignettes et les icônes matricielles ont été régénérées.

- *« La mise en page n'a été vue par aucun navigateur. »* — Elle a été construite, servie et
  mesurée dans Chromium à 390, 600, 768, 900, 1024, 1280 et 1440 px, dans les deux thèmes,
  plus un profil tactile (Pixel 7). Trois défauts s'y trouvaient, tous corrigés :
  1. **15 px de débord de document** à 390 px, dus au halo du héros (`inset: … -10% …`) ;
     la section le coupe désormais à son bord.
  2. **Les liens du pied de page étaient tombés à 23 px de haut.** La règle des 44 px
     existait avant la refonte et je l'avais perdue en réécrivant `sections.css`. Rétablie —
     c'est le seul endroit d'où ces pages sont atteignables.
  3. **Les six limites se posaient en 4 + 2.** Le plancher de 248 px de la maquette laisse
     entrer quatre colonnes dans une bande de 1 240 px ; la deuxième rangée à moitié vide
     est exactement ce que la règle « trois ou six » existe pour empêcher. Plancher porté à
     280 px, ce qui force trois colonnes.
  4. **L'en-tête collant de la section « Fonctions » ne décrochait jamais.** Trouvé plus
     tard, en photographiant la page défiler sur un profil tactile : replié, il restait
     cloué à 6 rem du haut et les neuf tuiles passaient dessous, sans fond entre elles et
     lui — deux textes superposés sur toute la hauteur de la section. La feuille de style
     affirmait le contraire (« le décrochage se fait tout seul »), et le raisonnement était
     faux : le bloc dans lequel un élément collant se déplace n'est pas sa propre rangée
     flexible, c'est la boîte de son conteneur, tuiles comprises. Il ne colle désormais que
     lorsqu'il y a un « à côté », par une requête de conteneur — la largeur dont la rangée
     dispose, et non celle de la fenêtre. **Une capture fixe ne pouvait pas voir ce
     défaut-là** : il ne se produit qu'en défilant.
  Reste, sur pointeur fin uniquement, les sélecteurs de l'en-tête à 34 px : c'est l'exception
  documentée, et elle tient — sur pointeur grossier ils passent à 44 px. La phrase qui
  suivait ici (« le relevé sur Pixel 7 ne trouve aucune cible sous 44 px ») était vraie de
  ce relevé-là ; un relevé plus large en a trouvé deux depuis, corrigées à leur tour
  (réserve levée ci-dessus).

- *« Les pastilles d'icône des tuiles n'ont été vues par aucun navigateur. »* — Elles l'ont
  été. Chromium est installé ici depuis, et la page a été photographiée à 360, 390 et
  1 280 px, dans les deux thèmes. La pastille passe à 46 px et le tracé à 24 px : à 40/20
  les icônes se lisaient comme des vignettes de note de bas de page à côté du titre
  qu'elles coiffent. Ce qui reste vrai de la réserve d'origine, et qui vaut d'être retenu :
  le défaut qu'elle corrigeait — neuf tracés de 24 unités dessinés à 160 px, faute d'une
  règle de taille — a traversé une campagne de mesures dans Chromium, 81 tests et une mise
  en ligne. Le HTML était juste ; seule une page **regardée** pouvait le dire.

- *« Sur téléphone, le pied de page est le seul endroit d'où changer de langue. »* — Il ne
  l'est plus. Les commandes de l'en-tête ne disparaissent plus au pointeur grossier : elles
  passent à 44 px, et les deux gouttières intérieures de la barre se resserrent pour qu'une
  liste, deux cibles et une vignette tiennent sur une rangée. L'étiquette « bientôt
  disponible » quitte la barre au doigt — elle n'y est pas une commande, et le héros la
  redit trois lignes plus bas. Le sélecteur de thème y perd ses mots au passage : un soleil
  et un croissant, qui se comprennent sans être lus et ne coûtent pas cinq traductions. Les
  mots restent le nom accessible du bouton et son infobulle.

  La langue, elle, a cessé d'être un rail de cinq segments : le retour du bouton
  « Ouvrir l'application » dans la barre a fait passer les cinq pastilles à deux rangées,
  le soleil et le croissant à deux étages, et le libellé du bouton à deux lignes. C'est
  une **liste déroulante** depuis, en haut comme en bas de page — un `<select>` natif, qui
  occupe la largeur d'un choix au lieu de cinq et n'a rien à réécrire du clavier ni du
  lecteur d'écran. Le bouton de la barre y perd deux pixels de corps et huit de gouttière,
  et devient insécable.

- *« Le budget de poids des captures. »* — Il était global (1,4 Mio) et calibré sur trois
  langues ; cinq langues le faisaient échouer sans qu'aucune image n'ait grossi. Il est
  désormais **par langue** (480 ko), ce qui conserve la marge d'origine et ne se
  redemandera plus à chaque langue ajoutée.

## Le déploiement

Une image Docker en deux étapes : Node construit, nginx sert. Rien d'autre ne tourne — le
site est statique.

```bash
docker build -t vitrine \
  --build-arg URL_PUBLIQUE=https://www.schoulbus.lu \
  --build-arg DATE_CONTENU=$(git log -1 --format=%cs -- src index.html public) .
docker run --rm -p 8080:80 vitrine
```

`URL_PUBLIQUE` entre dans les métadonnées de partage, qui exigent des adresses absolues :
elle est donc connue à la construction, pas au démarrage. **Elle porte le `www`** : c'est
l'hôte qui répond, `schoulbus.lu` redirigeant vers lui en 301. Une canonique vers un hôte
qui redirige n'est pas une erreur visible — c'est une page qui désigne comme officielle une
adresse qu'elle n'est pas. `DATE_CONTENU` sert au `lastmod`
du plan du site ; le dépôt Git n'étant pas copié dans l'image, sans elle la balise est
omise — jamais remplacée par la date de construction, qui ne dirait rien de vrai.

L'étape de construction lance `npm run verifier` avant `npm run build` : une image ne peut
pas être publiée si les types, le lint, les tests, les contrastes ou les jetons tombent.

### Ce que nginx pose, et ce qu'il ne pose pas

La politique de sécurité du contenu vit dans la balise `<meta>` engendrée par
`vite.config.ts`, parce que c'est là qu'est calculée l'empreinte du script
anti-scintillement de `index.html`. L'en-tête HTTP ne porte donc QUE `frame-ancestors`,
que la spécification demande d'ignorer dans une balise. Deux politiques s'intersectent : en
recopier une deuxième version ici rebloquerait le script au premier oubli.

Les en-têtes communs sont dans `nginx-entetes.conf`, réintroduits par `include` dans chaque
bloc `location` — un `add_header` posé dans un `location` remplace ceux du serveur au lieu
de s'y ajouter, silencieusement.

### Dokploy

Application de type Dockerfile, domaine `schoulbus.lu`, TLS par le Traefik de Dokploy. Le
`HEALTHCHECK` de l'image permet à Dokploy de distinguer un déploiement cassé d'un
déploiement réussi. L'intégration continue (`.github/workflows/verifier.yml`) ne déploie
rien : elle refuse une révision qui ne se vérifie pas, et construit l'image à blanc.

## Source des données

Les chiffres affichés — arrêts, villages, lignes, rues — sont engendrés depuis les données
de l'application (`npm run chiffres`), elles-mêmes tirées du plan officiel de la commune,
année scolaire 2025/2026. Aucun n'est estimé.

Ce site est indépendant, réalisé à titre privé, sans lien avec l'administration communale
de Beckerich ni avec l'école. En cas de doute, le document officiel de la commune fait
foi : <https://kanner.beckerich.lu/infos/horaires-de-bus>.
