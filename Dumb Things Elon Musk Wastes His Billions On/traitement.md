# Traitement : Dumb Things Elon Musk Wastes His Billions On (SEGHymePxFw)

## Journal
- Départ : début de la vidéo (aucun segments.json existant).
- Tranche 1 (unique) : lignes 1 à 166 sur 166, 0 à 620,58 s (environ 10,3 minutes), 20 segments. Speech court (< 30 min), donc une seule tranche. Remarques : aucune coupure au milieu d'une ligne, donc temps_estime = false partout.

## Méthode
- Lecture du speech par blocs de ~55 lignes.
- Une idée = un point précis (une maison, une voiture, un projet, un type de don). Coupes à des fins de ligne, transitions rattachées à l'idée voisine.
- Titres, résumés et mots-clés en anglais (langue = en), 5 à 10 mots-clés par segment.
- Segments construits par script depuis les plages de lignes : texte = lignes concaténées mot pour mot, debut = fin du segment précédent.

## Bilan
- Segments : 20. Plus court : 5,2 s (id 20, outro). Plus long : 59,7 s (id 6, Lotus Esprit).
- Temps estimés : aucun.
- Vérification (JSON valide, ids, 5 à 10 mots-clés, temps sans trou, textes bout à bout = lignes 1 à 166) : OK.
- Passages douteux : ligne 65 contient une note de montage du sous-titre manuel ("use photo https://twitter.com/...") conservée telle quelle dans le texte du segment 7. Ligne 56 à 57 : liste de voitures. Ligne 54 : "it serve" (faute du speech d'origine, non corrigée).
- Problèmes rencontrés : aucun.
- Point d'arrêt : speech entièrement traité ("complet": true).
