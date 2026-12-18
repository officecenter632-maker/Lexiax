# Traitement : What Happens When ICE Deports Someone (LeHLuHC160I)

Départ : début de la vidéo (aucun segments.json existant). Un seul agent, une seule tranche.

## Journal par tranche
- Tranche 1 : lignes 1 à 230 (230 lignes sur 230), 0 à 1074,46 s (environ 17,9 minutes, moins de 30 minutes donc une seule tranche), 30 segments. Speech complet.

## Méthode suivie
- Speech lu par morceaux de 60 lignes (langue : en, source : manuelle, 3 448 mots environ).
- Coupures décidées à la main par idée, fixées par couples (ligne, rang du mot). Un script les applique : il reconstitue les textes mot pour mot à partir de speech.json, sans rien corriger.
- Temps : coupure en début de ligne = début de cette ligne. Coupure au milieu d'une ligne = temps estimé proportionnellement au nombre de mots de la ligne ; le segment concerné a temps_estime à true. Premier segment : début de la ligne 1 ; dernier : fin de la ligne 230.
- Titres, résumés et mots-clés en anglais (langue du speech).

## Décisions
- Les coupures tombent de préférence à des fins de phrase. Quand une idée commence au milieu d'une ligne, la coupure est estimée (segments 2, 3, 10 à 13, 16 à 19, 22 à 29).
- Les transitions de quelques secondes sont rattachées à l'idée voisine : « So, here we are on the doorstep… » ouvre le segment 11 ; « And now, standing in front of the agents… » ouvre le segment 22.
- Style des titres : phrase nominale courte, en anglais. Taille des idées : de 16 à 69 secondes.

## Bilan
- Nombre de segments : 30 (id 1 à 30, sans trou).
- Plus court : segment 30 (16,3 s, conclusion et recommandation de vidéo). Plus long : segment 17 (68,6 s, examen du mandat).
- Segments à temps estimés : 2, 3, 10, 11, 12, 13, 16, 17, 18, 19, 22, 23, 24, 25, 26, 27, 28, 29.
- Passages douteux : la ligne 104 du speech contient des guillemets décalés (« ICE" on their gear.” »), recopiée telle quelle. Les temps des sous-titres sont approximatifs, donc les temps estimés peuvent être décalés de quelques secondes.
- Vérification : JSON valide, nb_segments exact, id continus, 5 à 10 mots-clés par segment, temps croissants et sans trou, avancement cohérent, textes bout à bout identiques aux lignes 1 à 230 : OK.
- Problèmes rencontrés : aucun. Le premier appel git clone a été retardé par une vérification de sécurité, puis relancé à l'identique et réussi.

## Point d'arrêt
Lignes 1 à 230 traitées, complet = true. Rien à reprendre.
