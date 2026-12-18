# Traitement : Meet the Man Responsible for the Most Deaths in History (dW_ekZRGalk)

## Journal
- Départ : début de la vidéo (pas de segments.json existant).
- Tranche 1 : lignes 1 à 437 (sur 437), 0 à 1784.33 s (environ 29,7 min), 50 segments. Le speech tient en une seule tranche.

## Méthode
- Lecture du speech par blocs d'environ 110 lignes.
- Chaque idée est définie par une plage de lignes entières (début et fin de ligne), avec titre, résumé et mots-clés en anglais (langue du speech). Le champ texte est recomposé par script, mot pour mot, en joignant les lignes du speech : rien n'est retapé à la main.
- Aucune coupure au milieu d'une ligne : temps_estime vaut false partout. Le début d'un segment est la fin du précédent.
- Style des titres : courts, descriptifs, en anglais. Idées de 15 à 75 secondes.

## Bilan
- 50 segments ; plus court 14,6 s, plus long 74,2 s.
- Vérification par script : OK (JSON valide, id 1 à 50, 5 à 10 mots-clés, temps croissants sans trou, texte bout à bout identique au speech).
- Passages douteux : le speech est un sous-titrage manuel avec quelques fautes d'origine, conservées telles quelles (par exemple « Mai had hoped » ligne 124, « Moa was clever » ligne 299). Les lignes 314 à 317 contiennent des paroles d'une chanson, conservées dans le texte du segment 35. La ligne 436 est une fin de vidéo promotionnelle, rattachée au dernier segment.
- Aucun problème rencontré.
