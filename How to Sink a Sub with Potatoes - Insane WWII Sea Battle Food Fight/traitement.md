# Traitement : 4pvssrg5XbQ

Départ : début de la vidéo (pas de segments.json existant).

## Tranches
- Tranche 1 (unique, dernière) : lignes 1 à 103 sur 103, 0 à 363,26 s (≈ 6 min 3 s), 13 segments. Le speech est plus court que 30 minutes : une seule tranche. Remarques : toutes les coupures tombent sur des fins de ligne, donc temps_estime est false partout.

## Méthode
Lecture du speech par blocs de ~50 lignes, découpage par idées (un point par segment), texte = lignes concaténées mot pour mot (séparées par un espace). Titres, résumés et mots-clés en anglais (langue de speech.json). Les transitions courtes (lignes 28-29, 88) sont rattachées à l'idée voisine.

## Bilan
- Segments : 13 ; plus court : 7,4 s (outro) ; plus long : 44,4 s (contexte du Pacifique).
- Vérification par script : JSON valide, id continus, 5 à 10 mots-clés, temps croissants sans trou, avancement cohérent, textes bout à bout identiques aux lignes 1 à 103 (aux espaces près). Aucune erreur.
- Passages douteux : la ligne 87 contient une note de production du sous-titre « (use plaque photo from www.historybyzim.com/...) », conservée telle quelle dans le texte du segment 10 ; le texte de la plaque (ligne 90) contient un terme injurieux d'époque, conservé mot pour mot. Les sous-titres sont manuels, donc fiables.
- Problèmes rencontrés : aucun.

## Point d'arrêt
Complet (lignes 103/103). Rien à reprendre.
