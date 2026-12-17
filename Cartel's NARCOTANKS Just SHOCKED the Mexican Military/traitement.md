# Traitement : hRrcdpiuQxw

## Point de départ
Aucun segments.json existant : départ à la ligne 1.

## Tranches
| Tranche | Lignes | Minutes | Segments | Remarques |
|---|---|---|---|---|
| 1 (unique) | 1 à 252 sur 252 | 0:00 à 20:44 | 28 (id 1 à 28) | Speech de moins de 30 min, traité en une fois. Terminé. |

## Méthode et décisions
- Une idée = un point précis. Titres, résumés et mots-clés en anglais (langue « en », source « manuelle »).
- L'accroche (duel de snipers) et l'annonce du scénario forment un seul segment d'introduction.
- L'appel aux commentaires et le renvoi vers une autre vidéo sont rattachés au dernier segment.
- Coupures en milieu de ligne : instant estimé au prorata du nombre de mots de la ligne ; temps_estime = true si le début ou la fin du segment est estimé.
- Retours à la ligne internes aux sous-titres remplacés par des espaces ; aucun mot corrigé.

## Bilan
- 28 segments ; le plus court 23,47 s, le plus long 73,10 s.
- 16 segments avec temps_estime = true.
- Vérification (JSON, id, champs, continuité des temps, avancement, texte identique au speech) : OK.

## Passages douteux (recopiés tels quels, non vérifiés à l'extérieur)
- La bataille de 800 Sicarios est un scénario fictif ; les événements cités (Culiacán, Los Zetas 2010, narcotanks 2011) sont mêlés à ce scénario.
- « insurgents, and terrorists » : « terrorists » répété dans la phrase sur les drones.
- « The sicarios switch the cartel's own shadow network » : il manque sans doute « to ».
- AMX-13 présenté comme transport de troupes à canon de 20 mm (l'AMX-13 est à l'origine un char léger).
- Radar à ondes millimétriques attribué au Rivet Joint (avion surtout connu pour le renseignement électronique).

## Prochaine étape
Rien : speech entièrement traité.
