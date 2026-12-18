# Journal de segmentation : E7biyMskUZE

Départ : début de la vidéo (pas de segments.json existant).

## Tranches
- Tranche 1 (unique, la vidéo dure ~21,7 min) : lignes 1 à 1175 sur 1175, 0 à 1299,5 s (~21,7 min), 27 segments (id 1 à 27). Remarques : coupures faites uniquement à des fins de ligne, donc temps_estime = false partout ; le début de certains segments reprend quelques mots de la phrase qui précède, car les lignes de sous-titres sont très courtes.

## Méthode
- Lecture du speech par blocs d'environ 250 lignes, segmentation par idées (un point précis par segment), textes recopiés mot pour mot en joignant les lignes avec un espace.
- Le debut d'un segment est le debut de sa première ligne ; sa fin est le debut du segment suivant (pas de trou). Le dernier finit à la fin de la dernière ligne.
- Titres, résumés et mots-clés en anglais (langue de la vidéo).
- Vérification par script : JSON valide, id continus, 5 à 10 mots-clés, temps croissants sans trou, textes bout à bout identiques aux lignes 1 à 1175 (aux espaces près), avancement cohérent.

## Bilan
- 27 segments, complet = true.
- Plus court : 20,8 s ; plus long : 102,0 s.
- Passages douteux : sous-titres automatiques (erreurs de transcription : « Les Espin » pour Les Aspin, « Zumvolt », « Spy 4 / Spy 3 », « Audit Chamber » pour GAO, « Ministry of Defense » pour Pentagon) laissés tels quels, mot pour mot.
- Problèmes rencontrés : aucun.
