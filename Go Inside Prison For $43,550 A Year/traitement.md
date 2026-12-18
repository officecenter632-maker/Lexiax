# Journal de segmentation : vkV8Q-_2ahA

Départ : début de la vidéo (aucun segments.json existant).

## Tranches
- Tranche 1 : lignes 1 à 178 (0,78 s à 656,45 s, soit environ 10,9 minutes), 19 segments. Le speech entier tient en moins de 30 minutes, donc une seule tranche, la dernière.

## Méthode
- Lecture complète du speech (178 lignes, source manuelle, langue en).
- Coupures placées uniquement sur des fins de ligne : aucun temps estimé (temps_estime = false partout).
- Un segment = un point précis. Les intitulés de section du countdown ("3.", "2.", "1.") sont rattachés au segment qui suit.
- Le debut d'un segment est la fin du précédent (pas de trou) ; le texte est la concaténation exacte des lignes du segment.
- Titres, résumés et mots-clés en anglais (champ langue = en).
- Segments générés par un script (build.py) puis contrôlés par un second script (check.py), tous deux hors du dépôt.

## Résultat
- 19 segments, durée du plus court : 9,1 s (outro), du plus long : 60,1 s (contrebande par le personnel et influence).
- Temps estimés : aucun. Passages douteux : aucun ; le speech est propre (source manuelle).
- Vérification : JSON valide, id 1 à 19, 5 à 10 mots-clés par segment, temps croissants sans trou, textes bout à bout identiques aux lignes 1 à 178.
- Point d'arrêt : lignes 1 à 178 traitées sur 178, complet = true.
