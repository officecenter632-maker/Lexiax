# Journal de segmentation : dKTtIQoT3EQ

Vidéo : « Insanely Lucky People Who Had Unlucky Deaths » (langue du speech : en, source : manuelle).
Speech : 152 lignes, 757,2 s (environ 12,6 min).

## Reprise / point de départ
- Départ du début de la vidéo : aucun segments.json n'existait dans le dossier.

## Tranches
- Tranche 1 : lignes 1 à 152 (0,2 s à 757,2 s, soit environ 12,6 min), 16 segments. Le speech entier tient dans une seule tranche (moins de 30 minutes), donc un seul push.

## Méthode suivie
- Lecture du speech par blocs de 50 lignes, puis découpage par idées : une idée = un point précis (un cas du classement, ou un volet d'un cas).
- Les cas à double événement sont scindés en deux idées : survie puis mort (Ridings, Ghawi, Rohl, Leach). Les autres cas restent en un seul segment.
- Les transitions courtes (« Let's stick with the aviation theme… », « Let's round out this quadrilogy… », « This next entry has less in common with Final Destination… », « That's not the only Jessic… ») sont rattachées au segment précédent. L'introduction (lignes 1 à 6) et la conclusion (lignes 150 à 152) ont chacune un segment propre.
- Les segments sont construits par un script à partir de coupures (ligne de fin, éventuellement un nombre de mots dans la ligne). Les textes sont les mots exacts du speech.
- Titres, résumés et mots-clés rédigés en anglais, comme la langue du speech.
- Vérification par script : JSON valide, nb_segments exact, id continus de 1 à 16, 5 à 10 mots-clés par segment, temps croissants sans trou, avancement cohérent, textes bout à bout identiques aux lignes 1 à 152 (aux espaces près). Résultat : OK.

## Bilan final
- Nombre de segments : 16.
- Plus court : 13,8 s (conclusion). Plus long : 72,2 s.
- Temps estimés (temps_estime = true), coupures au milieu d'une ligne, instant estimé proportionnellement au nombre de mots de la ligne :
  - segments 10 et 11 : coupure dans la ligne 114, après « shooting. » (Eaton Centre / Aurora) ;
  - segments 14 et 15 : coupure dans la ligne 145, après « defying stunt. » (cascade de Bobby Leach / mort de Leach).
- Passages douteux du speech (conservés mot pour mot, rien n'est corrigé) :
  - ligne 50 : « t31st May » (faute de frappe dans le speech) ;
  - ligne 59 : « Johnanna » (orthographe) ;
  - ligne 114 : « The Dark Knight Rise » (titre du film sans le « s » final) ;
  - ligne 119 : « Jessic » (faute de frappe) ;
  - ligne 17 : « Mayol.. » (double point).
- Problèmes rencontrés : le premier appel de clonage n'a pas été exécuté (contrôle de sécurité de la session), il a été relancé à l'identique et a réussi. Aucun autre problème.
- État : complet (152 lignes sur 152). Prochaine étape : aucune.
