# Traitement : Crazy Ideas That Made Their Inventors Millionaires (rXsS8Ub16DE)

Départ : début de la vidéo (aucun segments.json existant).

## Méthode
- Speech de 186 lignes, 9,45 s à 710,3 s (environ 12 min) : une seule tranche.
- Segmentation par idées en s'appuyant sur la structure du top 10 (un item = 1 à 2 segments). Toutes les coupures tombent en fin de ligne du speech : aucun temps estimé (temps_estime = false partout).
- Items longs scindés en deux idées : Alex Tew (Million-Dollar Homepage puis Calm), iFart (succès puis Clooney), Big Mouth Billy Bass (origine puis ventes), Fidget Spinners (engouement puis Hettinger), Slinky (invention puis lancement et ventes).
- Textes = lignes du speech jointes par un espace, sans correction. Titres, résumés et mots-clés en anglais (langue = en).

## Tranches
| Tranche | Lignes traitées | Minutes couvertes | Segments | Remarques |
|---|---|---|---|---|
| 1 | 1 à 186 (186/186) | 0,16 à 11,84 min (9,45 s à 710,3 s) | 17 | Terminé |

## Bilan
- 17 segments, ids 1 à 17, sans trou. Plus court : 19,2 s (iFart et Clooney). Plus long : 68,5 s (Doggles).
- Vérification par script : JSON valide, nb_segments exact, ids consécutifs, 5 à 10 mots-clés, temps continus, textes bout à bout identiques aux lignes 1 à 186 : OK.
- Passages douteux : les lignes 180 (662,24 à 680,6) et 181 (680,6 à 696,65) ont des durées anormalement longues par rapport à leur texte (probablement musique ou silence de fin dans les sous-titres) ; les temps du dernier segment sont donc approximatifs.
- Aucun problème rencontré. Clone et push avec le jeton fournis par l'utilisateur.
