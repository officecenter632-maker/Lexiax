# Journal de segmentation : PngGVt0ZKoc

Vidéo : « How Long Would We Have to Live if the Sun Went Out? » (langue du speech : en, source : manuelle).

## Tranche 1 (départ du début de la vidéo, aucun travail antérieur)
- Lignes traitées : 1 à 172 sur 172 (speech entier, 0,30 s à 565,03 s, soit environ 9,4 minutes : une seule tranche).
- Minutes couvertes : 0 à 9,4.
- Segments : 21 (id 1 à 21).
- Remarques : toutes les coupures tombent en fin de ligne, donc temps_estime vaut false partout.

## Décisions prises
- Une idée = un point précis. Les transitions courtes sont rattachées à l'idée voisine : par exemple les lignes 88 à 90 (retour au scénario du début) sont jointes à la panique des 24 premières heures (segment 10).
- Le segment 13 (risque de guerre nucléaire, lignes 120 à 122, 10,47 s) reste seul : c'est un point distinct, non développé ailleurs.
- Les segments 10, 11, 13 à 17 suivent le scénario du survivant ; les segments 2 à 9 et 12 traitent la science (1816, lumière, refroidissement, plantes, orbites, atmosphère) ; les segments 18 et 19 traitent des habitats souterrains.
- Titres, résumés et mots-clés en anglais, langue du speech.
- texte : lignes du speech jointes par un espace, mot pour mot, sans correction (fautes d'origine conservées).

## Bilan final
- Méthode : lecture des 172 lignes, découpage par lignes entières, génération de segments.json par script, puis vérification par script.
- Nombre de segments : 21 ; plus court : 10,47 s (segment 13) ; plus long : 76,83 s (segment 2).
- Temps estimés : aucun.
- Vérification : JSON valide, nb_segments exact, id 1 à 21 sans trou, 5 à 10 mots-clés par segment, temps croissants et sans trou, textes bout à bout identiques aux lignes 1 à 172, avancement cohérent (complet = true).
- Passages douteux : le speech contient quelques fautes ou coquilles d'origine (« 107,826 km/ph », « with be the old », « live.The best bet »), conservées telles quelles.
- Problèmes rencontrés : le premier appel de clonage a été refusé par une vérification de sécurité de la session, puis relancé à l'identique et réussi.
- Point d'arrêt : ligne 172 (fin du speech). Prochaine étape : aucune.
