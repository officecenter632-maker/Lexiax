# Traitement : How Are Americans Buying $80,000 Trucks on a $70,000 Salary? (yv-xKJVXrLE)

Départ : début de la vidéo (aucun segments.json préexistant). Speech de 200 lignes, 0,16 s à 1050,56 s (environ 17,5 min), source manuelle, langue « en ». Une seule tranche suffit (moins de 30 min).

## Journal par tranche

- Tranche 1 : lignes 1 à 200 (0,16 s à 1050,56 s, soit environ 17,5 min), 29 segments. Remarques : 4 segments avec temps estimés (16, 17, 25, 26) car coupés au milieu des lignes 121 et 180.

## Décisions et méthode

- Segmentation par idées : une affirmation ou un exemple par segment (chiffres de repossession, prix, prêts de 84 mois, fonds propres négatifs, ABS, Tricolor, retards de paiement, retraites, conclusion).
- Les coupures tombent en fin de ligne, sauf deux : ligne 121 (avant « A huge chunk », fin de la phrase précédente) et ligne 180 (avant « The bigger problem »). Dans ces cas l'instant est estimé proportionnellement au nombre de mots de la ligne et temps_estime vaut true.
- Les textes sont les lignes du speech concaténées avec un espace, sans aucune correction (y compris « 222,000repos » et les fautes éventuelles du sous-titre).
- Titres, résumés et mots-clés rédigés en anglais (langue de la vidéo).
- Le debut d'un segment est la fin du précédent, donc l'éventuel petit trou entre deux lignes (par ex. 752,88 à 753,6) est absorbé.

## Bilan final

- Méthode : lecture du speech par blocs de 70 lignes, découpage manuel en idées, génération du JSON par script à partir des lignes du speech (textes et temps repris tels quels).
- Nombre de segments : 29.
- Plus court : segment 29 (12,7 s, outro avec renvoi vers la vidéo sur Ford). Plus long : segment 16 (60,3 s, risque des ABS liés à la dépréciation et au recouvrement).
- Temps estimés : segments 16, 17, 25 et 26.
- Passages douteux du speech : ligne 13 (« 222,000repos » sans espace), ligne 172 (« 0.06 percentage points of defaults during the peak of the 2010 Great Recession » : formulation et chiffre douteux dans le sous-titre, conservés tels quels), ligne 153 (« Daniel Chu. as well as » : ponctuation fautive).
- Problèmes rencontrés : aucun (le clonage a réussi dès l'essai).
