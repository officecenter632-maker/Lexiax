# Traitement : IejpU9fpX5s

## Journal par tranche

| Tranche | Lignes | Temps couverts | Segments | Remarques |
|---|---|---|---|---|
| 1 (unique) | 1 à 198 sur 198 | 10,91 s à 737,22 s (environ 12 min) | 27 (id 1 à 27) | Départ au début de la vidéo ; speech plus court qu'une tranche de 30 min |

## Décisions

- Titres, résumés et mots-clés en anglais (langue du speech).
- Un animal donne en général deux segments : description, puis causes de l'extinction.
- Les numéros du classement (« 10. », « 9. »...) sont rattachés à l'animal qu'ils annoncent.
- La courte présentation de l'émission (lignes 13 et 14) est rattachée à l'idée précédente.
- Toutes les coupures tombent en début de ligne : aucun temps interpolé (temps_estime = false partout). La fin d'un segment est le début de la ligne suivante.

## Méthode

Lecture des lignes du speech, découpage par idées, génération de segments.json par script, puis vérification par un second script (JSON, nb_segments, id, champs, continuité des temps, avancement, texte complet).

## Bilan

- Segments : 27. Le plus court : 14,09 s. Le plus long : 44,91 s. Vérification : OK.
- Point d'arrêt : ligne 198 (terminé). Prochaine étape : aucune.

## Passages douteux (texte laissé tel quel)

- Coquilles : « try then ration » (ligne 5), « 18thand 19thcenturies » (ligne 106), « chaos that ensured » (ligne 107), « Weighing it at » (ligne 111).
- Lignes 188 à 191 (environ 682 à 721 s) : quelques mots étalés sur près de 39 s, temps peu fiables (probable musique de fin).

## Problèmes rencontrés

Aucun pendant la segmentation.
