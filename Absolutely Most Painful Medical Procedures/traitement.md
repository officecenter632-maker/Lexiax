# Traitement : Absolutely Most Painful Medical Procedures (wCya0fAL_MY)

Départ : début de la vidéo (aucun segments.json existant).

## Tranches
- Tranche 1 (dernière) : lignes 1 à 360 sur 360, 0 à 1089.00 s (environ 18,1 minutes), 25 segments. Speech plus court que 30 minutes : une seule tranche. Aucun temps estimé.

## Méthode
- Speech lu par morceaux. Une idée = un point précis (par exemple présentation d'une procédure, déroulé, récupération/complications).
- Chaque procédure du classement (15 à 1) fait 1 à 3 segments selon sa longueur. Les phrases de transition (« Number N », « Our next procedure... ») sont rattachées à l'idée qui suit.
- Coupures toujours en fin de ligne du speech, donc temps_estime = false partout. Le debut d'un segment est le debut de sa première ligne, et la fin du segment précédent.
- Les textes sont assemblés par script à partir de speech.json (mot pour mot). Titres, résumés et mots-clés en anglais (langue = en).

## Bilan
- 25 segments ; plus court 6.8 s (outro), plus long 71.1 s (lumbar puncture).
- Vérification par script : OK (JSON, ids, mots-clés, temps sans trou, avancement, textes bout à bout identiques aux lignes 1 à 360).
- Passages douteux : aucun. Sous-titres manuels, propres. La ligne 83 commence par « . You probably... » et la ligne 324 contient « together . People » (conservés tels quels).
- Point d'arrêt : ligne 360 (fin). Statut : complet.
