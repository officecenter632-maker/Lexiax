# Traitement : Hitler’s Booby Traps (QS4gWgDwbJ8)

Départ : début de la vidéo (pas de segments.json existant).

## Tranches
- Tranche 1 : lignes 1 à 258 (sur 258), 0 à 1062,8 s (~17,7 min), 23 segments. Le speech entier tient en moins de 30 minutes : une seule tranche, qui est aussi la dernière.

## Méthode
- Segmentation par idées, lue ligne par ligne. Toutes les coupures tombent en fin de ligne : aucun temps estimé (temps_estime = false partout).
- Le texte de chaque segment est la concaténation exacte des lignes couvertes. Le debut d'un segment est le debut de sa première ligne (0,16 pour le premier) ; sa fin est le debut de la première ligne du segment suivant, ce qui garantit des temps croissants et sans trou malgré le chevauchement des sous-titres. Le dernier segment finit à la fin de la dernière ligne (1062,8 s).
- Titres, résumés et mots-clés en anglais (langue = en). Style : titre court descriptif, résumé factuel de 2 à 3 phrases, 5 à 9 mots-clés.
- Les scènes narratives (soldat dans la maison, dans la ville) sont coupées par événement (fouille, explosion, piège de porte, salle de bains).

## Bilan
- 23 segments ; plus court 26,8 s, plus long 79,5 s.
- Passages douteux : le speech est une transcription manuelle, avec quelques fautes d'origine conservées mot pour mot (« warry », « Palance », « sewing seeds »). Aucun temps estimé.
- Vérification par script : JSON valide, id continus, 5 à 10 mots-clés, temps croissants sans trou, textes bout à bout = lignes 1 à 258. Aucun problème.
- Point d'arrêt : complet (lignes_traitees = nb_lignes_total = 258).
