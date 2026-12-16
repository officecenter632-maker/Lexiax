# Traitement : B3VHd2D-SLM « "Bloody Mary" Mary I of England »

Départ : début de la vidéo (aucun segments.json existant).

## Tranches

| Tranche | Lignes | Minutes couvertes | Segments | Remarques |
|---|---|---|---|---|
| 1 (unique) | 1 à 280 sur 280 | 0:00 à 15:00 | 24 (id 1 à 24) | Vidéo plus courte qu'une tranche de 30 min |

Point d'arrêt : ligne 280 (fin du speech). Aucune étape restante.

## Méthode

- Speech anglais, sous-titres « manuels » : titres, résumés et mots-clés en anglais.
- Une idée par segment ; toutes les coupures tombent sur des débuts de ligne, qui sont aussi des débuts de phrase. Chaque `fin` reprend le `debut` de la ligne suivante.
- Aucune coupure au milieu d'une ligne : `temps_estime` est false partout.
- La conclusion et l'appel à s'abonner forment le dernier segment (id 24).
- Les résumés rapportent les affirmations de la vidéo, sans les corriger.

## Bilan

- 24 segments, le plus court 17,02 s, le plus long 69,13 s.
- Vérification (JSON, id, champs, temps sans trou, avancement, texte identique aux lignes 1 à 280) : OK.

## Passages douteux (texte laissé tel quel)

- Id 5 : « None of these betrothals fell through » ; le sens attendu est l'inverse (aucune n'a abouti).
- Id 7 : « exasperate » employé pour « exacerbate ».
- Id 20 : la vidéo parle de deux grossesses nerveuses mais n'en raconte qu'une.
- Id 22 : la cause de la mort (cancer des ovaires lié à l'endométriose) est une hypothèse de la vidéo.

## Problèmes rencontrés

Premier push refusé par le proxy git (droits) ; résolu avec add_repo puis une adresse de dépôt sans jeton (commit ee6f280).
