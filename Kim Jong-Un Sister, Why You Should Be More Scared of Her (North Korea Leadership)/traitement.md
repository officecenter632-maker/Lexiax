# Traitement : DFudpak80Cs

Départ : début de la vidéo (aucun segments.json existant).

## Tranche 1 (unique)
- Lignes 1 à 164 sur 164, 0,24 s à 602,74 s (environ 10 min), 15 segments. Le speech dure moins de 30 minutes : une seule tranche.
- Remarques : coupures uniquement aux fins de ligne, donc aucun temps estimé (temps_estime false partout). Speech manuel (sous-titres propres), aucun passage douteux.

## Méthode
- Lecture du speech par blocs de ~55 lignes, découpage par idées (une idée par point : rumeurs, réactions, restrictions, biographie, PAD, Politburo, tante, limogeage 2019, assassinat de Kim Jong Nam, avis des experts, conclusion, outro).
- Le texte de chaque segment est généré par script en concaténant les lignes du speech (mot pour mot). Titres, résumés et mots-clés en anglais (langue = en).
- Vérification par script : JSON valide, ids continus, champs présents, 5 à 10 mots-clés, temps sans trou, avancement cohérent, textes bout à bout identiques aux lignes 1 à 164.

## Bilan
- 15 segments ; plus court 10,6 s, plus long 80,5 s.
- Complet : true (164/164). Aucun problème rencontré.
