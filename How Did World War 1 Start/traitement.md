# Traitement : How Did World War 1 Start? (BYmj1HXvU44)

Départ : début de la vidéo (aucun segments.json préexistant).

## Journal par tranche
- Tranche 1 : lignes 1 à 214 sur 214 (0,25 s à 724,16 s, soit environ 12 min), 18 segments. Une seule tranche car le speech dure moins de 30 min. Aucun temps estimé : toutes les coupures tombent à des fins de ligne.

## Méthode
- Lecture intégrale du speech (214 lignes, langue « en », sous-titres manuels), découpage par idées en lignes entières, puis génération de segments.json par script : texte = lignes concaténées avec un espace, temps = debut de la première ligne et fin de la dernière.
- Titres, résumés et mots-clés écrits en anglais (langue du speech).
- Vérification par script : JSON valide, nb_segments exact, id 1 à 18 sans trou, 5 à 10 mots-clés par segment, temps croissants et contigus, avancement cohérent, textes bout à bout identiques aux lignes 1 à 214.

## Bilan
- 18 segments, "complet": true, lignes_traitees = nb_lignes_total = 214.
- Segment le plus court : 12,4 s (id 18, outro). Le plus long : 87,0 s (id 10, rôle de la Grande-Bretagne).
- Passages douteux : le speech contient des fautes de transcription conservées telles quelles (« assissnation », « Astro-Hungarian », « meditate » pour « mediate », « gode » pour « goad », « Austrian-Hungry »). Les lignes d'introduction 18 à 20 (transition) sont rattachées au segment 3 ; les lignes 129 à 137 (transition vers la Triple Alliance) forment le segment 11.
- Problèmes rencontrés : le premier appel git clone n'a pas été exécuté par la couche de sécurité ; relancé à l'identique, il a réussi.
