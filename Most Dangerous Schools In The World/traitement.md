# Traitement : Most Dangerous Schools In The World (wlsjC2-4CNY)

Départ : début de la vidéo (aucun segments.json existant).

## Journal
- Tranche 1 : lignes 1 à 162 (sur 162), 0,32 s à 711,6 s (≈ 11,9 min, une seule tranche car la vidéo est courte), 17 segments. Sauvegarde : un seul commit, « (terminé) ».

## Méthode
- Speech lu en entier (162 lignes, ≈ 2355 mots, source manuelle, langue « en »).
- Une idée = une section de la vidéo : introduction, un segment par pays (South Sudan, Sudan, Iraq, Colombia, Central African Republic, Mali, Nigeria, DR Congo, Pakistan, Myanmar, Palestine, Yemen, Ukraine, Syria, Afghanistan), conclusion.
- Les phrases de transition (« And in Asia… », « What makes the situation even worse? Close quarters. ») sont rattachées au pays qu'elles introduisent.
- Toutes les coupures tombent sur des fins de ligne : aucun temps estimé (temps_estime = false partout).
- Textes = lignes du speech jointes par un espace, sans modification. Titres, résumés et mots-clés en anglais (langue de la vidéo).
- segments.json généré par script depuis une spécification (bornes de lignes + métadonnées), puis contrôlé par script.

## Bilan
- 17 segments ; plus court 9,6 s (introduction) ; plus long 50,6 s.
- Vérification : JSON valide, id 1..17, 5 à 10 mots-clés par segment, temps croissants sans trou, avancement cohérent (complet = true), textes bout à bout identiques aux lignes 1 à 162.
- Passages douteux : aucun temps estimé. Les temps des sous-titres sont approximatifs (petit trou de 0,64 s entre les lignes 93 et 94, à l'intérieur du segment Pakistan : sans effet). Les chiffres cités dans le speech (ex. « sixteen students killed ») sont repris tels quels.
- Problèmes rencontrés : aucun.
