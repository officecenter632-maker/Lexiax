# Journal de traitement : xHnBZng0wHA

## Point de départ
Aucun segments.json : traitement depuis la ligne 1.

## Tranches
| Tranche | Lignes | Temps couvert | Segments | Remarques |
|---|---|---|---|---|
| 1 (unique) | 1 à 143 (sur 143) | 0,28 à 728,32 s (environ 12 min) | 21 (id 1 à 21) | speech entier, plus court que 30 min |

Point d'arrêt : ligne 143, traitement terminé. Prochaine étape : aucune.

## Méthode
- Une idée par segment ; titres, résumés et mots-clés en anglais (langue du speech).
- Coupures placées entre deux phrases. Au milieu d'une ligne, l'instant est estimé au prorata du nombre de mots et temps_estime vaut true.
- Texte repris mot pour mot, les retours à la ligne et espaces multiples étant ramenés à une espace.
- Transitions courtes rattachées à une idée voisine : annonce de l'émission (segment 1), réserve sur le scénario spéculatif (segment 4), promotion finale d'une autre vidéo (segment 21).

## Chiffres
- 21 segments ; le plus court dure 20,56 s, le plus long 61,76 s.
- 16 segments ont temps_estime = true (au moins une de leurs bornes est estimée).

## Passages douteux (texte non corrigé)
- Segments 2 à 4 : reconstitution de l'implosion, que la narration qualifie elle-même de spéculative ; détails sur les corps non sourcés.
- Segment 10 : Mike Reiss est présenté comme « showrunner » des Simpsons ; il en a été scénariste et showrunner par le passé.
- Segment 18 : « this is ph » attribué à « Paul Henri » ; les deux explications proposées sont données comme spéculatives.
- Segment 21 : le terme « murder » est un jugement du narrateur.
- Le titre de la vidéo annonce des révélations de la Coast Guard, mais le speech ne cite aucune conclusion détaillée de son rapport.

## Vérification et problèmes
- Script de vérification (JSON, id, champs, temps sans trou, avancement, texte identique au speech) : OK.
- Problèmes rencontrés : aucun sur le speech (source manuelle).
