# Traitement : Craziest Political Assassinations in History (jlwRdRsVqkQ)

Départ : début de la vidéo (aucun segments.json existant). Speech : 274 lignes, 0,28 s à 1299,36 s (~21,7 min), langue « en », source manuelle.

## Tranches
- Tranche 1 (unique, car < 30 min) : lignes 1 à 274 (0 à 1299,36 s, ~21,7 min), 27 segments. Termine le speech : "complet" = true.

## Méthode
- Lecture du speech par blocs de ~70 lignes.
- Segmentation par idées (un point précis par segment). Toutes les coupures tombent sur des fins de ligne du speech : aucun temps estimé (temps_estime = false partout).
- Chaque segment : debut = fin du précédent ; texte = lignes concaténées mot pour mot ; titre, resume (2-3 phrases) et mots_cles (5-10) en anglais.
- Transitions courtes rattachées à l'idée voisine (lignes 45-46 avec Indira Gandhi ; 140-142 avec l'attentat de Brighton).
- Segments scindés quand une section mélange deux points (Lumumba : assassinat / motifs / toilettes du dentifrice ; Thatcher : attentat / sort de Magee ; Abe : meurtre / motif de Yamagami ; Rasputin : fond, version de Yussupov, légende, version de Maria, suite).

## Bilan
- 27 segments, durée du plus court ~12,6 s, du plus long ~82,5 s.
- Vérification par script : JSON valide, id 1 à 27 sans trou, temps croissants sans trou, mots_cles 5-10, avancement cohérent, textes bout à bout = lignes 1 à 274 : OK.
- Passages douteux : aucun temps estimé. Les temps viennent de sous-titres manuels, donc plutôt fiables. Note : le titre de la vidéo dans le speech parle de « Most Insane Political Assassinations », mais titre_video reprend le titre donné dans la consigne.
- Point d'arrêt : ligne 274/274. Rien à reprendre.
