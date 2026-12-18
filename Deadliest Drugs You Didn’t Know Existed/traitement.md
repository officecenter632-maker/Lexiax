# Traitement : Deadliest Drugs You Didn’t Know Existed (PVSAAImlVM0)

Départ : début de la vidéo (aucun segments.json existant). Speech : 300 lignes, 1453,64 s, langue en, sous-titres manuels.

## Tranches
- Tranche 1 : lignes 1 à 300 (0 à 1453,64 s, soit 24,2 min, tout le speech en une tranche car < 30 min) : 32 segments (id 1 à 32). Aucun temps estimé.

## Méthode
- Lecture du speech par blocs de 100 lignes, découpage par idées (un point par segment : un exemple, une étape, un effet).
- Toutes les coupures tombent en fin de ligne : temps_estime = false partout. Le debut de chaque segment est la fin du précédent.
- Le champ texte est généré par script en collant les lignes du speech mot pour mot (rien corrigé, y compris les fautes d'origine comme « Krodokil »).
- Titres, résumés et mots-clés en anglais (langue de la vidéo).
- Les phrases d'annonce du numéro suivant (teasers) sont rattachées à l'idée qui précède ; les en-têtes de numéro (« 7. The REAL Zombie Drug ») ouvrent l'idée suivante.

## Bilan
- 32 segments, plus court 14,6 s (segment 26, poppers et culture party and play), plus long 91,5 s (segment 12, plaies du tranq).
- Passages douteux : aucun temps estimé. Les temps de sous-titres se chevauchent légèrement vers les lignes 149-151 (726,39 / 726,48 / 727,52) ; sans effet sur la segmentation.
- Vérification par script : JSON valide, id 1 à 32, 5 à 10 mots-clés, temps croissants sans trou, avancement cohérent, textes bout à bout identiques aux lignes 1 à 300.
- État : complet = true, lignes_traitees = 300 / 300.
