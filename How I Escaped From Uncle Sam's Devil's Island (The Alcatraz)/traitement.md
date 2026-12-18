# Traitement : wZbQr84IMgg

## Tranche 1 (début de la vidéo, seule tranche : le speech dure 942 s, soit ~15,7 min)
- Départ : début de la vidéo (pas de segments.json existant).
- Lignes traitées : 1 à 856 sur 856 ; minutes couvertes : 0 à 15,7 ; segments : 30 ; complet = true.

## Méthode
- Speech lu en entier par morceaux, segmentation par idées (une idée = un point précis), coupures aux frontières de lignes du speech.
- Aucune coupure au milieu d'une ligne : temps_estime = false partout. Le debut d'un segment est le debut de sa première ligne ; la fin est le debut de la ligne suivante (le dernier segment finit à la fin de la dernière ligne).
- texte = lignes du speech jointes par une espace ; vérifié par script (JSON valide, ids 1..30, mots_cles 5 à 10, temps sans trou, textes bout à bout = lignes 1 à 856 aux espaces près).
- Plus court segment : 14,7 s ; plus long : 51,1 s.

## Remarques / passages douteux
- Les coupures aux frontières de lignes laissent parfois un mot en bout de segment (ex. segment 6 finit par « They built this », segment 1 par « This is the »).
- Le speech est une transcription automatique (probablement traduite) très bruitée : « England brothers » = frères Anglin, « Alan West » = Allen West, « juicer » (segment 20) = sans doute un accordéon, « Rufford Prison », « Arizona Prisoner 1441 », « hide in your mouth », « Hush, stay away », « cliff » pour Alcatraz (segment 12). Les textes sont gardés mot pour mot ; les resumes corrigent le sens quand il est clair.
- Les mots_cles incluent les noms réels (Anglin, Allen West) pour la recherche, même si le speech dit « England ».

## Point d'arrêt
Complet : lignes 1 à 856. Rien à reprendre.
