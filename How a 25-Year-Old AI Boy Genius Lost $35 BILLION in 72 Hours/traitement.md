# Traitement : Tms3kCQiwQo (How a 25-Year-Old AI Boy Genius Lost $35 BILLION in 72 Hours)

Départ : début de la vidéo (aucun travail préexistant).

## Journal
- Tranche 1 (unique, la vidéo dure 17,8 min) : lignes 1 à 255 sur 255, 0 à 1069,76 s (17,8 min), 31 segments. Aucune coupure en milieu de ligne, donc temps_estime = false partout. Statut : complet.

## Méthode
- Speech lu par morceaux de ~90 lignes. Segmentation par idées, toujours à une fin de ligne.
- Les bornes (lignes de début et de fin de chaque idée) et les titres, résumés et mots-clés (en anglais, langue du speech) sont écrits à la main ; un script construit segments.json : le texte de chaque segment est la concaténation exacte des lignes, debut = fin du segment précédent.
- Vérification par script : JSON valide, nb_segments, id continus, 5 à 10 mots-clés, temps croissants sans trou, avancement cohérent, textes bout à bout identiques aux lignes 1 à 255.

## Bilan
- 31 segments ; plus court 6,1 s (outro, segment 31) ; plus long 72,1 s.
- Temps estimés : aucun. Speech douteux : la ligne 252 contient la coquille « mid-t20 » (gardée mot pour mot) ; la ligne 38 / 39 orthographie « Ashchenbrenner » (gardé).
- Problèmes : aucun.
