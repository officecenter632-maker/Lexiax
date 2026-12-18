# Traitement : Deadliest Day in Special Forces History (jjE0pFUM6FU)

## Journal
- Départ : début de la vidéo (pas de segments.json existant).
- Tranche 1 : lignes 1 à 225 (tout le speech), 0 à 1118 s (environ 18,6 min), 21 segments. Le speech dure moins de 30 minutes, donc une seule tranche.

## Méthode
- Lecture du speech par blocs de 75 lignes, découpage par idées (sujet qui change = coupure), titres, résumés et mots-clés en anglais (langue = en).
- Toutes les coupures tombent sur des fins de ligne : aucun temps estimé (temps_estime = false partout).
- debut d'un segment = fin du précédent ; le premier commence à 0,2 s, le dernier finit à 1118,0 s.
- texte = lignes du speech jointes par une espace, mot pour mot (fautes d'origine conservées, par exemple « Segreant », « Willams », « 2,000 bomb pounds »).
- Vérification par script : JSON valide, ids 1 à 21, 5 à 10 mots-clés, temps sans trou, textes bout à bout identiques aux lignes 1 à 225.

## Bilan
- 21 segments ; plus court 24,4 s, plus long 89,0 s.
- Passages douteux : sous-titres avec quelques coquilles (noms propres, « 2,000 bomb pounds » pour « 2,000-pound bombs »), non corrigées.
- Les dernières lignes (224-225) contiennent un renvoi vers une autre vidéo, rattaché au segment de conclusion.
- Problèmes rencontrés : aucun.

## Point d'arrêt
- Complet : lignes_traitees = nb_lignes_total = 225. Rien à reprendre.
