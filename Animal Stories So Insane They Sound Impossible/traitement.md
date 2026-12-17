# Journal de segmentation : n8XaPSJmJZA

Départ : début de la vidéo (aucun segments.json existant). speech.json : 6895 lignes, 13518 s (langue en, source automatique).

## Décisions / style
- Coupures toujours en fin de ligne du speech (aucune coupure au milieu d'une ligne, donc temps_estime = false partout). Quand une transition (« Number N, ... ») tombe en fin de ligne, elle reste avec le segment qui précède.
- Titres courts en anglais ; une idée = un point (une attaque, un animal du classement, une étape de l'histoire). Taille visée : 15 s à 2 min par segment.
- La vidéo est une compilation : Gustave (crocodile du Burundi), top 10 des attaques les plus douloureuses, top 10 des animaux les plus forts, puis tigres mangeurs d'hommes (Champawat, Jim Corbett).
- Segments construits par script (texte = lignes jointes par un espace, sans correction).

## Tranches
- Tranche 1 : lignes 1 à 926 (0 à 32,8 min, 1969,44 s), 46 segments (id 1 à 46). Fin de tranche sur la mort de la tigresse de Champawat. Suite attendue : ligne 927 (bilan de 436 victimes, théorie de Corbett sur le stress de la tigresse).
- Tranche 2 : lignes 927 à 1828 (32,8 à 63,6 min, fin 3818,64 s), 33 segments (id 47 à 79). Contenu : fin de l'histoire du tigre de Champawat et de Corbett, masques d'Halloween du delta du Gange, top 10 des animaux les plus venimeux, histoire d'Antoine Yates et du tigre Ming (Harlem, 2003), intro du top 10 des espèces éteintes par l'homme et quagga (n°10). Suite attendue : ligne 1829 (n°9, crapaud doré).
- Tranche 3 : lignes 1829 à 2722 (63,6 à 94,5 min, fin 5672,40 s), 38 segments (id 80 à 117). Contenu : suite du top 10 des espèces éteintes (crapaud doré à chien Russian tracker) et conclusion, mégalodon (taille, extinction, survie, témoignages), top 14 des plus grands animaux de tous les temps (Titanoboa à baleine bleue), mécanismes de défense des animaux (myxine, concombre de mer, fourmi explosive de Malaisie). Suite attendue : ligne 2723 (termites explosifs de Guyane française).
- Tranche 4 : lignes 2723 à 3689 (94,5 à 125,3 min, fin 7515,84 s), 35 segments (id 118 à 152). Contenu : fin des mécanismes de défense des animaux (termites explosifs, mille-pattes, loris lent, grenouille velue, triton, doryphore, fulmar, cône, cuboméduse, poulpe, cobra royal, scorpion, crabe boxeur, grenouille des bois), affaire du « bras du requin » (Sydney, 1935 : Jim Smith, Reginald Holmes, Patrick Brady, théories) et début de l'histoire de Steven Callahan (naufragé en 1982). Suite attendue : ligne 3690 (Callahan, la raft devient un écosystème, requins).
- Tranche 5 : lignes 3690 à 4685 (125,3 à 156,8 min, fin 9410,48 s), 36 segments (id 153 à 188). Contenu : fin de l'histoire de Steven Callahan, top 13 des animaux les plus dangereux de l'évolution humaine (léopard à humains), récit de la Première Guerre mondiale (loups sur le front de l'Est, trêve germano-russe) et début de l'histoire de Hugh Glass (1823, attaque d'ours, abandon). Suite attendue : ligne 4686 (Hugh Glass seul, sans armes ni nourriture).
- Tranche 6 : lignes 4686 à 5612 (156,8 à 187,4 min, fin 11242,80 s), 32 segments (id 189 à 220). Contenu : fin de l'histoire de Hugh Glass et sa légende, témoignage d'un surfeur attaqué par des requins blancs à Esperance (2014) devenu snowboardeur paralympique, naufrage du Trashman (1982, requins-tigres, Soviétiques), début du cours sur la biologie des requins (cartilage, nageoires, denticules, ventilation). Suite attendue : ligne 5613 (sens du requin : odorat, ouïe, vue).
- Reprise à la ligne 5613 (autre agent arrêté à la ligne 5612, 220 segments vérifiés OK avant reprise).
- Tranche 7 (finale) : lignes 5613 à 6895 (187,4 à 225,3 min, fin 13518,0 s), 55 segments (id 221 à 275). Contenu : fin du cours sur les requins (odorat, électroréception, frénésies, naufrages, conservation), puis top 10 des animaux les plus intelligents : fourmis, pigeons, chiens, chats, éléphants, cochons, corbeaux, rats, dauphins, primates (chimpanzés, orangutans) et conclusion. Coupures toujours en fin de ligne, temps_estime = false. Même convention que les tranches précédentes (debut = fin du segment précédent, fin = fin de la dernière ligne).

## Bilan final
- Méthode : lecture par tranches d'environ 30 min, découpage par idées en fins de lignes, segments construits par script (texte = lignes jointes par un espace, sans correction), vérification automatique avant chaque push.
- 275 segments pour 6895 lignes (13518 s). Plus court : segment 275 (7,9 s, conclusion/outro) ; plus long : segment 200 (134,1 s).
- Temps estimés : aucun. Passages douteux : transcription automatique (noms mal orthographiés : « Monae », « Ka » pour Kamba, « Ben Verki », « Ferufic Zoo » pour Furuvik) laissés tels quels dans « texte ». Quelques coupures tombent sur une fin de ligne qui coupe une phrase (ex. segments 226, 237) faute de coupure en milieu de ligne.
- Problèmes rencontrés : aucun. Tâche complète.
