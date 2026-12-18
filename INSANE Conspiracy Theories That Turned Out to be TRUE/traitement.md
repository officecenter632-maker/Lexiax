# Traitement : INSANE Conspiracy Theories That Turned Out to be TRUE (SsDoIBqtmr8)

## Journal
- Départ : début de la vidéo (pas de segments.json existant).
- Tranche 1 (unique) : lignes 1 à 1225 sur 1225, 0 à 25,5 min (1530,03 s), 26 segments. Le speech dure moins de 30 minutes : une seule tranche couvre tout. Segmentation terminée : complet = true.

## Méthode
- Lecture du speech par blocs de ~200 lignes, découpe par idées (un point par segment, transitions rattachées au segment voisin).
- Toutes les coupures tombent sur des fins de ligne du speech : aucun temps estimé (temps_estime = false partout).
- Le debut d'un segment = debut de sa première ligne ; fin = debut du segment suivant (pas de trou) ; le dernier finit à la fin de la dernière ligne.
- texte = lignes jointes par un espace, mot pour mot (sous-titres automatiques non corrigés).
- titre, resume, mots_cles en anglais (langue de la vidéo), mots_cles limités à 10.

## Bilan
- 26 segments. Plus court : 22,0 s (outro, segment 26). Plus long : 95,8 s (segment 10, MLK/FBI).
- Vérification par script : JSON valide, id 1 à 26, 5 à 10 mots-clés, temps croissants sans trou, textes bout à bout = lignes 1 à 1225 (aux espaces près), avancement cohérent : OK.
- Passages douteux : sous-titres automatiques avec noms propres déformés (« Atrod » = Atzerodt, « David Harold » = Herold, « Louis Powell » = Lewis Powell, « O'Loughlin » = O'Laughlen, « Prescott Bush »/« Wall Street Push » = Putsch). Textes laissés tels quels ; titres et résumés utilisent l'orthographe correcte. Ligne 906 contient « [ __ ] » (censure des sous-titres).
- Le titre « No. 5 Popeye » et d'autres numéros suivent le décompte de la vidéo (16 à 1).
- Point d'arrêt : ligne 1225 (fin). Prochaine étape : aucune.
