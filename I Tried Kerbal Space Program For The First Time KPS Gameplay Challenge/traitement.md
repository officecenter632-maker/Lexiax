# Traitement de la segmentation : _a5kAltzAZ8

Vidéo : « I Tried Kerbal Space Program For The First Time || KPS Gameplay Challenge » (langue : en, sous-titres manuels, 166 lignes, 695,04 s).

## Départ
Début de la vidéo : aucun segments.json préexistant.

## Journal par tranche
- Tranche 1 (unique) : lignes 1 à 166 (sur 166), 0 à 695,04 s (environ 11,6 min), 20 segments. Le speech dure moins de 30 minutes, donc une seule tranche. Poussée en un seul commit.

## Méthode
- Lecture du speech par blocs d'environ 55 lignes.
- Découpage par idées, toujours à une fin de ligne : aucune coupure au milieu d'une ligne, donc temps_estime est false partout.
- Chaque tentative de mission (vol de reconnaissance de la Mun, atterrissage) est un segment, avec des réflexions plus longues (orbite et chute libre, émerveillement devant le vol spatial) isolées.
- Textes assemblés par script à partir des lignes du speech, mot pour mot, lignes jointes par un espace. Les mentions « (use video N) » du speech sont conservées telles quelles.
- Titres, résumés et mots-clés en anglais (langue de la vidéo).

## Bilan
- 20 segments ; plus court : 12,48 s ; plus long : 84,32 s.
- Temps estimés : aucun. Passages douteux : aucun notable (sous-titres manuels).
- Vérification par script : OK (JSON valide, id 1 à 20, mots-clés 5 à 10, temps sans trou, avancement cohérent, textes bout à bout identiques aux lignes 1 à 166).
- Problèmes rencontrés : aucun. "complet" = true.
