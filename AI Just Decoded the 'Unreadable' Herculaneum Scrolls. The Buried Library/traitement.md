# Journal de segmentation : BxnQXhyF1-8

Vidéo : « AI Just Decoded the 'Unreadable' Herculaneum Scrolls. The Buried Library » (langue du speech : en, source manuelle).
Speech : 186 lignes, 0,16 s à 882,64 s (environ 14,7 min).

## Départ
Départ du début de la vidéo (segments.json n'existait pas).

## Tranches
- Tranche 1 : lignes 1 à 186 (de 0,16 s à 882,64 s, soit 14,7 min), 26 segments. Le speech est plus court que 30 minutes : une seule tranche. Segmentation complète.

## Méthode suivie
- Lecture du speech par blocs de lignes, découpage par idées, un segment = un point développé.
- Titres, résumés et mots-clés rédigés en anglais (langue du speech).
- Le texte de chaque segment est extrait par script du speech.json, mot pour mot, à partir de points de coupe (ligne, rang du mot). Aucun texte n'est retapé à la main.
- Quand une phrase de transition chevauche deux lignes ou deux idées, la coupe tombe au milieu d'une ligne : l'instant est estimé proportionnellement au nombre de mots de la ligne, et temps_estime est mis à true pour les deux segments voisins.
- Les phrases de transition courtes (annonce de la chaîne, « This is where the tragedy begins », outro avec vidéos recommandées) sont rattachées à l'idée voisine.

## Bilan
- Nombre de segments : 26.
- Plus court : 16,4 s ; plus long : 63,5 s.
- Segments avec temps estimés (coupes au milieu d'une ligne) : 8, 9, 13, 14, 15, 16, 17, 18, 19, 20, 24, 25.
- Passages douteux : la ligne 7 a une durée de 0,08 s dans les sous-titres (26,11 à 26,19), ce qui est un décalage évident des sous-titres ; le texte est conservé tel quel.
- Vérification (JSON valide, ids, champs, 5 à 10 mots-clés, temps croissants sans trou, avancement, textes bout à bout identiques aux lignes 1 à 186) : OK.
- Problèmes rencontrés : aucun.

## Point d'arrêt
Dernière ligne traitée : 186 sur 186. « complet » est à true. Rien à reprendre.
