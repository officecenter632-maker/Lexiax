# Traitement : Gamers Just Forced the EU to STOP THIS (44JXLX7wRDQ)

## Départ
Début de la vidéo (aucun segments.json préexistant). Speech : 233 lignes, 1049,27 s (~17,5 min), langue en, sous-titres manuels.

## Tranches
- Tranche 1 : lignes 1 à 233 (0 à 1049,27 s, ~17,5 min), 26 segments (ids 1 à 26). Le speech entier tient dans moins de 30 minutes : une seule tranche, dernière incluse. Aucune coupure en milieu de ligne, donc temps_estime = false partout.

## Méthode
Lecture du speech par blocs de 80 lignes. Segmentation par idées en s'appuyant sur les chapitres de la vidéo (One à Eight), avec scission des chapitres qui mélangent plusieurs points (ex. Chapter One en 5 idées, middleware en 2, Final Patch en 5). Les bornes de segments sont des numéros de lignes ; un script (build.py) reconstitue le texte mot pour mot en joignant les lignes, ce qui garantit l'absence d'oubli ou de répétition. Titres, résumés et mots-clés en anglais (langue du speech).

## Bilan final
- 26 segments, durée du plus court 15,4 s, du plus long 65,8 s.
- Vérification (JSON valide, nb_segments, ids, champs, 5 à 10 mots-clés, temps croissants sans trou, avancement cohérent, textes bout à bout = lignes 1 à 233) : aucun problème.
- Passages douteux : aucun temps estimé. Les sous-titres contiennent quelques coquilles d'origine conservées telles quelles (ex. « pay pigs », « The Cube Save Us »).
- Point d'arrêt : lignes_traitees = 233 = nb_lignes_total, complet = true.
