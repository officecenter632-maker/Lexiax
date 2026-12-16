# Traitement : 45TATv-ciH4 (11 Most Disturbing Mysteries Solved Using Google Maps)

Départ : début de la vidéo (segments.json absent au départ).

## Journal
- Tranche 1 : lignes 1 à 339 (sur 339), 0 à 27,7 min (1662,04 s), 23 segments. Le speech dure moins de 30 minutes : une seule tranche. Vérification : OK.

## Décisions
- Toutes les coupures tombent en fin de ligne du speech : aucun temps estimé (temps_estime = false partout).
- debut d'un segment = fin du précédent = debut de la première ligne du segment suivant (pas de trou, lignes qui se chevauchent légèrement ignorées).
- Textes = lignes jointes par un espace, mot pour mot.
- Titres, résumés et mots-clés en anglais (langue = en). Une idée = un cas ou une étape d'un cas (ex. Madsen : faits puis procès).

## Bilan
- Méthode : lecture du speech par blocs de ~85 lignes, découpage par idées aux frontières de lignes, génération par script (build.py), contrôle par script (verif.py).
- Nombre de segments : 23. Plus court : 5,5 s (outro). Plus long : 138,4 s.
- Temps estimés : aucun.
- Passages à noter : des transitions sont rattachées au segment précédent (lignes 67, 190, 280, 306) car elles partagent une ligne avec la fin de l'idée précédente ; le speech est une transcription manuelle, aucun passage douteux.
- Point d'arrêt : ligne 339 sur 339 (complet).
