# Journal de segmentation : vUYR5zv6gqU

Départ : début de la vidéo (aucun segments.json existant). Speech manuel, langue « en », 210 lignes, 900,8 s (≈ 15 min).

## Tranches
- Tranche 1 : lignes 1 à 210 (toute la vidéo, 0 à 900,8 s, ≈ 15 min, une seule tranche car < 30 min) : 23 segments. Dernière ligne traitée : 210. Prochaine étape : aucune (complet).

## Méthode
- Lecture intégrale du speech, découpage par idées (un point par segment), titres, résumés et mots-clés en anglais.
- Toutes les coupures tombent à une fin de ligne du speech : aucun temps estimé (temps_estime = false partout).
- debut d'un segment = fin du précédent (= debut de sa première ligne) ; textes copiés mot pour mot depuis les lignes.

## Bilan
- 23 segments ; plus court : 9,2 s (n° 23, conclusion/renvoi vers une autre vidéo) ; plus long : 68,6 s.
- Vérification par script : JSON valide, ids 1 à 23, 5 à 10 mots-clés, temps croissants sans trou, textes bout à bout identiques aux lignes 1 à 210 : OK.

## Passages douteux
- Lignes 164 à 168 (≈ 714,9 à 715,2 s) : les horodatages des sous-titres sont quasi identiques (décalage de sous-titres), donc les temps internes de ce passage sont peu fiables. Le segment 17 les contient en entier.
- Le speech évoque des événements de 2026 (guerre en Iran, inflation de mai 2026) : repris tels quels, non vérifiés.
