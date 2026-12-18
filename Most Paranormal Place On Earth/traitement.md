# Traitement : Most Paranormal Place On Earth (ISmIJQHgito)

## Départ
Début de la vidéo : aucun segments.json préexistant, aucun travail d'un autre agent.

## Journal des tranches
- Tranche 1 : lignes 1 à 139 (sur 139), 0,64 s à 599,36 s (~10 min), 18 segments. Le speech entier tient dans une seule tranche (< 30 min). Dernière tranche, donc "complet": true.

## Méthode
- Speech lu par blocs (lignes 1-70, puis 71-139), segmentation par idées, coupures uniquement aux frontières de lignes (aucun temps estimé, temps_estime = false partout).
- Le fichier segments.json est généré par script à partir de speech.json : le champ "texte" de chaque segment est la concaténation (séparée par une espace) des lignes couvertes, donc mot pour mot.
- debut d'un segment = fin du précédent (pas de trou) ; le premier commence au debut de la ligne 1 (0,64 s).
- Titres, résumés et mots-clés en anglais (langue = "en").

## Décisions
- Transition lignes 26-28 (la famille s'inquiète, essais d'enregistrement) rattachée au segment sur les cercles et trous (seg 4).
- Lignes 138-139 (renvoi vers deux autres vidéos) rattachées au dernier segment (seg 18) : transition de quelques secondes, mentionnée dans son résumé.
- Lignes 87-93 : l'hypothèse skinwalker et la légende navajo forment un seul segment (seg 11).
- Lignes 105-108 (pas de preuve) et 109-117 (histoire de la région) scindées en deux idées.

## Résultat
- 18 segments ; le plus court 17,36 s (seg 14), le plus long 59,52 s (seg 5).
- Passages aux temps estimés : aucun.
- Passages douteux : le speech est de source "manuelle" ; noms propres écrits « Bigelowit » (lignes 118 et 122, pour Bigelow) et « Vélez de Escalante » conservés tels quels dans "texte". Les résumés utilisent « Bigelow ».
- Vérification (script) : JSON valide, ids 1 à 18, 5 à 10 mots-clés par segment, temps croissants sans trou, avancement cohérent, textes bout à bout = lignes 1 à 139 : OK.
- Point d'arrêt : lignes 1 à 139 traitées (complet). Prochaine étape : aucune.
