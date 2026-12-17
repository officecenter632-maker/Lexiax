# Traitement : mmSP-NGNWwE (EU vs Russia 2021)

Départ : début de la vidéo (aucun segments.json existant).

## Tranches
- Tranche 1 : lignes 1 à 196 (0,28 s à 675,43 s, soit environ 11,3 min), 22 segments. La vidéo dure moins de 30 minutes : une seule tranche. Aucune coupure en milieu de ligne, donc temps_estime = false partout.

## Méthode
- Lecture complète du speech (196 lignes, langue en, sous-titres manuels).
- Coupes aux fins de ligne, une idée par segment : budget, efficacité, personnel, chars russes, chars UE, aviation, marines, sous-marins, nucléaire, espace, cyber, OTAN, alliés russes, conclusion, outro.
- Le champ texte est extrait par script, mot pour mot, des lignes concernées, jointes par un espace. Titres, résumés et mots-clés écrits en anglais.
- Vérification par script : JSON valide, nb_segments, id continus, 5 à 10 mots-clés, temps croissants sans trou, avancement cohérent, textes bout à bout identiques aux lignes 1 à 196.

## Bilan
- 22 segments, du plus court (10,9 s) au plus long (59,1 s).
- Passages douteux : le speech écrit « Sukhoi Su-3 » (probablement Su-35) et « Ukranian » ; conservés tels quels dans texte. Les titres et mots-clés parlent de « Su-3x » / « Sukhoi ».
- Point d'arrêt : ligne 196 sur 196, complet = true.
- Problèmes rencontrés : aucun.
