# Journal de segmentation : AGqUCKin4X0

Départ : début de la vidéo (pas de segments.json existant).

## Tranche 1 (unique, speech de ~15 min)
- Lignes traitées : 1 à 228 sur 228, soit 0,2 s à 894,01 s (~14,9 min).
- 19 segments ; titres courts en anglais, titre = l'idée développée.
- Remarques : coupures toutes faites à des fins de ligne, donc aucun temps estimé (temps_estime = false partout). Fin d'un segment = début du premier mot de la ligne suivante, pour garantir l'absence de trou.

## Bilan final
- Méthode : lecture complète du speech (court), découpage par idées sur des bornes de lignes, texte = lignes jointes par un espace, mot pour mot.
- 19 segments ; plus court 22,88 s, plus long 71,80 s.
- Passages douteux : le speech est « manuel » (fiable) ; aucune zone douteuse. Le segment 1 et le dernier (appel à s'abonner) sont des intro/outro.
- Vérification par script : OK (JSON valide, id, mots-clés 5 à 10, temps sans trou, texte identique aux lignes 1 à 228).
- Point d'arrêt : complet. Prochaine étape : aucune.
