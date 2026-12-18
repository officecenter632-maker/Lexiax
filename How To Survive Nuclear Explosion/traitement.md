# Journal de traitement : UMryoM03Nec (How To Survive Nuclear Explosion)

## Départ
Début de la vidéo : segments.json n'existait pas. Speech de 180 lignes (0,32 s à 642,67 s, soit environ 10,7 minutes, langue « en », source manuelle). Le speech tient en une seule tranche (moins de 30 minutes).

## Tranche 1
- Lignes traitées : 1 à 180 (sur 180), minutes couvertes : 0 à 10,7.
- Segments : 21 (id 1 à 21).
- Remarques : toutes les coupures tombent à des fins de ligne, donc aucun temps estimé (temps_estime = false partout). Les blagues d'intro (archéologue, Skynet) forment des segments à part, les zones de destruction (fireball, 7,5 mi, 15,5 mi, 21,5 mi) un segment chacune.

## Bilan final
- Méthode : lecture du speech par blocs de 60 lignes, découpage en idées aux fins de ligne, puis génération de segments.json par script (textes repris mot pour mot, concaténation des lignes). Titres, résumés et mots-clés écrits en anglais.
- Nombre de segments : 21. Plus court : 12,83 s (id 21, outro). Plus long : 55,31 s (id 4, airburst vs groundburst).
- Temps estimés : aucun. Speech douteux : aucun (source manuelle, texte propre).
- Vérification par script : JSON valide, ids 1 à 21, temps croissants sans trou, 5 à 10 mots-clés par segment, textes bout à bout identiques aux lignes 1 à 180, avancement cohérent : OK.
- Statut : complet (lignes_traitees = nb_lignes_total = 180).
- Problèmes rencontrés : le premier appel de clonage n'a pas été exécuté par le système de contrôle des commandes et a été relancé à l'identique, sans autre incident.
