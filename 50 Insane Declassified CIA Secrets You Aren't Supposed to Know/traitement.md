# Traitement : QOhgW0b8T5w

Départ : début de la vidéo (aucun segments.json existant).

## Tranches
| Tranche | Lignes | Minutes | Segments | Remarques |
|---|---|---|---|---|
| 1 (unique) | 1 à 453 | 0,0 à 31,3 | 50 (id 1 à 50) | speech entier, terminé |

La vidéo dure environ 31 minutes : une seule tranche, pour ne pas laisser un reste d'une minute.

## Méthode et décisions
- Une idée = un « Fact » numéroté (50 faits, 50 segments). Titres, résumés et mots-clés en anglais.
- L'introduction (lignes 1 à 3) est rattachée au segment 1, la phrase de fin (ligne 453) au segment 50.
- Les transitions de fin de fait restent avec le fait qui précède.
- Toutes les coupures tombent sur une annonce « Fact ... » en début de ligne : temps_estime = false partout.
- La fin d'un segment est le début de la ligne qui ouvre le suivant.
- Les résumés rapportent ce que dit la vidéo ; les affirmations n'ont pas été vérifiées.

## Bilan
- 50 segments ; le plus court : 17,96 s (id 2) ; le plus long : 57,64 s (id 41).
- Vérification : OK (JSON, id, champs, continuité des temps, avancement, texte identique aux lignes 1 à 453).
- Passages douteux du speech (conservés tels quels) : « Osama Bin Lade » (ligne 95), « trial patriarch » pour « tribal » (ligne 110).
- Orthographe : le speech écrit « Santos Trafficant » ; le résumé et les mots-clés utilisent « Trafficante ».
- Affirmations à prendre avec prudence : Operation Northwoods (ligne 231) émanait de l'état-major militaire américain, et Operation Popeye (ligne 251) était une opération militaire, alors que la vidéo les attribue à la CIA.
- Temps issus des sous-titres, donc approximatifs.
- Problèmes rencontrés : aucun pendant la segmentation.
- Prochaine étape : aucune.
