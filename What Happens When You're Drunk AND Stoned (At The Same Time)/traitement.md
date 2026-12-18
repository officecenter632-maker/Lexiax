# Traitement : GotjWqe1PUM

Départ : début de la vidéo (aucun segments.json existant).

## Tranches
- Tranche 1 : lignes 1 à 129 (sur 129), 0,28 s à 668,00 s (environ 11 min), 26 segments. Le speech entier tient en une seule tranche (moins de 30 min). Aucune remarque particulière.

## Méthode
- Lecture des 129 lignes de speech.json (jamais modifié), segmentation par idées avec des coupures uniquement en fin de ligne (aucun temps estimé, temps_estime à false partout).
- Le scénario narratif (club, bong, vomi, ami) est découpé en segments distincts des passages à études et statistiques ; les transitions de quelques secondes sont rattachées à l'idée voisine (ex. ligne 31 « Ok, so what about booze? » reste dans le segment sur le cannabis ; ligne 90 reste avec le segment sur la prise de risque).
- Titres, résumés et mots-clés en anglais (langue = en).
- segments.json généré par script à partir de plages de lignes, puis vérifié.

## Bilan
- 26 segments ; le plus court 3,9 s (outro), le plus long 47,4 s.
- Temps estimés : aucun.
- Trou dans les sous-titres entre la ligne 60 (fin 309,88) et la ligne 61 (début 310,68) : le segment 12 commence à 309,88 pour respecter la règle « sans trou ».
- Passages douteux : texte des sous-titres conservé tel quel (ex. « *BLEEP* », « Jägerbombs », « 12.05 am »).
- Vérification : JSON valide, nb_segments exact, id 1 à 26, temps croissants sans trou, 5 à 10 mots-clés par segment, textes bout à bout identiques aux lignes 1 à 129 (aux espaces près) : OK.
- Avancement : lignes_traitees = 129 = nb_lignes_total, complet = true.
