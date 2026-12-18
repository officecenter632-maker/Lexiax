# Traitement : Insane Way Man Survived 438 Days Lost At Sea (anHkEBRtJL4)

Départ : début de la vidéo (aucun segments.json existant). Langue du speech : en (source manuelle), 324 lignes, 1481,52 s (~24,7 min).

## Journal par tranche
- Tranche 1 (seule, le speech faisant moins de 30 min) : lignes 1 à 324, 0 à 1481,52 s (~24,7 min), 24 segments. Remarques : voir ci-dessous.

## Méthode
- Lecture du speech par blocs de ~110 lignes, puis découpage par idées en plages de lignes ENTIÈRES (aucune coupure au milieu d'une ligne, donc temps_estime = false partout).
- Le champ "texte" est généré par script depuis speech.json (lignes jointes par un espace), donc mot pour mot.
- debut = fin du segment précédent ; fin = fin de la dernière ligne du segment (max des fins en cas de chevauchement).
- Titres, résumés et mots-clés en anglais (langue du speech).

## Bilan
- Segments : 24 ; plus court ~24 s, plus long ~124 s.
- Vérification (JSON valide, ids, mots-clés 5 à 10, temps sans trou, avancement, textes = lignes 1 à 324) : OK.
- Passages douteux : lignes 160 à 163 ont des temps de début légèrement désordonnés dans les sous-titres (717.71, 717.8, 719.36) ; sans conséquence sur les segments. La ligne 14 mêle la fin du hook et le début de la présentation d'Alvarenga ; elle reste dans le segment 1. Les lignes 323-324 (appel à regarder une autre vidéo) sont dans le dernier segment.
- Problèmes rencontrés : aucun.
- Point d'arrêt : lignes 1 à 324 (complet). Prochaine étape : aucune.
