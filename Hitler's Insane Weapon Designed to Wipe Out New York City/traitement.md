# Traitement : qAHNghDyStM (Hitler's Insane Weapon Designed to Wipe Out New York City)

Départ : début de la vidéo (aucun segments.json préexistant).

## Journal par tranche
- Tranche 1 : lignes 1 à 282 (sur 282), 0,27 s à 973,30 s soit environ 16,2 minutes, 24 segments. Speech entier couvert en une seule tranche (< 30 min). Aucune remarque particulière.

## Décisions prises
- Langue du speech : anglais, donc titres, résumés et mots-clés en anglais.
- Toutes les coupures tombent en fin de ligne du speech : aucun temps estimé (temps_estime = false partout).
- Idées d'environ 5 à 80 secondes ; les sections longues (Projekt A, Horten XVIIIA, scénarios nucléaires) ont été scindées quand un sous-point changeait (ex. hypothèse kamikaze, dispute sur la dérive du Ho 229, raisons de l'échec nucléaire nazi).
- Le texte de chaque segment est la concaténation (séparée par un espace) des lignes du speech, sans aucune correction.

## Bilan final
- Méthode : lecture du speech par blocs de ~95 lignes, découpage par idées, génération de segments.json par script à partir de plages de lignes, puis vérification automatique.
- Nombre de segments : 24.
- Plus court : 4,6 s (outro, lignes 281-282). Plus long : 79,1 s.
- Temps estimés : aucun.
- Passages douteux : coquilles du speech conservées telles quelles (« Ameirkabomber », « Amerikabomers », « Wunderwffe », « whic h »).
- Vérification : OK (JSON valide, id continus, 5 à 10 mots-clés, temps croissants sans trou, texte bout à bout identique aux lignes 1 à 282).
- État : complet = true, lignes_traitees = 282 = nb_lignes_total.
