# Journal de segmentation : 15 Most Wanted Criminals In America Right Now (4WxzN_tbUSs)

Départ : début de la vidéo (aucun segments.json existant).

## Tranche 1
- Lignes traitées : 1 à 196 sur 196 (0,31 s à 731,56 s, soit environ 12,2 minutes : le speech entier tient en une seule tranche).
- Segments : 16 (id 1 à 16).
- Décisions : un segment par fugitif (le sujet change à chaque « Nom Wanted by: agence »), plus un segment d'introduction (lignes 1 à 3). La phrase de fin (ligne 196, renvoi vers une autre vidéo) est rattachée au dernier segment (Ayala-Martinez) car c'est une transition de quelques secondes.
- Toutes les coupures tombent sur des fins de ligne : aucun temps estimé (temps_estime = false partout).
- Remarques : le speech contient des notes de production laissées telles quelles (« (use photos from », « (no reference image) », « (use top half of poster from »). Les typos d'origine sont conservées mot pour mot (« amored », « $100,00 », « Guayan », « capital »). Les noms d'agences et de personnes sont répétés dans les mots-clés pour la recherche par embedding.
- Point d'arrêt : ligne 196 (fin du speech). Prochaine étape : aucune, "complet" = true.

## Bilan final
- Méthode : lecture complète du speech (196 lignes), découpage manuel par fugitif, génération du JSON par script, vérification par script (JSON valide, id consécutifs, 5 à 10 mots-clés, temps sans trou, textes bout à bout identiques au speech).
- Segments : 16 ; plus court 13,0 s (intro), plus long 66,5 s.
- Passages à temps estimés : aucun. Passages douteux : notes de production entre parenthèses dans le speech (lignes 54, 98, 106).
- Problèmes rencontrés : aucun.
