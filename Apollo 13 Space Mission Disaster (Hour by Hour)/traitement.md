# Traitement : Apollo 13 Space Mission Disaster (Hour by Hour) (5sjaZdr4cEQ)

## Journal

- Départ : début de la vidéo (pas de segments.json existant).
- Tranche 1 (seule tranche) : lignes 1 à 393 sur 393, 0.68 s à 1183.03 s (environ 19,7 min), 30 segments (id 1 à 30). Speech court (< 30 min), donc une seule tranche, terminée.

## Décisions

- Toutes les coupures tombent sur des fins de ligne du speech : aucun temps estimé (temps_estime = false partout).
- Le debut d'un segment est la fin du précédent ; le premier commence au debut de la ligne 1 (0.68 s), le dernier finit à la fin de la ligne 393 (1183.03 s).
- Titres en anglais (langue = en), souvent préfixés par l'heure de la mission (« Hour 56: ... ») car la vidéo est structurée heure par heure.
- Idées de 16 à 87 s environ. Les petites transitions (Hour 68, outro final) sont rattachées au segment voisin.
- Les textes sont copiés mot pour mot des lignes du speech, joints par un espace (un en-tête comme « Hour Zero » reste à l'intérieur de la ligne d'origine).

## Bilan final

- Méthode : lecture du speech par blocs de 100 lignes, découpage manuel par idées, génération de segments.json par script à partir de lignes de coupure, puis vérification par script (JSON valide, id continus, 5 à 10 mots-clés, temps sans trou, avancement cohérent, textes bout à bout identiques aux lignes 1 à 393).
- Nombre de segments : 30. Plus court : 16,5 s. Plus long : 86,7 s.
- Passages à temps estimés : aucun.
- Passages douteux du speech : sous-titres manuels, pas de problème notable. Le speech date l'accident de 1986 (Challenger) tel quel, sans correction.
- Problèmes rencontrés : aucun.
- Point d'arrêt : ligne 393 (dernière). complet = true.
