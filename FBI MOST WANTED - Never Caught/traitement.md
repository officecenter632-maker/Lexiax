# Traitement : FBI MOST WANTED - Never Caught (KbUG8ayOFDk)

Départ : début de la vidéo (aucun segments.json existant).

## Journal par tranche
- Tranche 1 (finale) : lignes 1 à 230 sur 230, 0 à 1016,56 s (~16,9 min), 24 segments. Le speech entier tient en moins de 30 minutes : une seule tranche.

## Décisions
- Segmentation par idées, toutes les coupures tombent sur des fins de ligne du speech : aucun temps estimé (temps_estime = false partout).
- Le champ « texte » est la concaténation exacte des lignes couvertes (séparées par un espace), sans correction.
- Titres, résumés et mots-clés en anglais (langue = en). Titres courts, résumés de 2 à 3 phrases, 5 à 10 mots-clés.
- Les histoires sont découpées par épisode : Corona (segments 1-4), Fisher (4-9), Ignatova (10-12), Zodiac (13-16), Bishop (17-23), outro (24).

## Bilan
- Méthode : lecture complète du speech par blocs de ~60 lignes, plages de lignes choisies à la main, assemblage par script, vérification par script (JSON valide, ids, 5 à 10 mots-clés, temps sans trou, textes bout à bout = lignes 1 à 230).
- 24 segments ; plus court : 4,72 s (outro, ligne 230) ; plus long : 75,92 s (segment 1, scène de la découverte du corps).
- Passages douteux : aucun temps estimé. Le speech est une transcription manuelle ; les noms propres (par ex. « Auston » pour Austin, « Columbia, North Carolina ») sont conservés tels quels dans « texte ».
- Problèmes rencontrés : aucun. État final : complet (lignes_traitees = nb_lignes_total = 230).
