# Référentiel du catalogue de codage – Pau FC

Version : 1.0  
Statut : validé comme référentiel fonctionnel de départ  
Périmètre : outil indépendant de codage et d'analyse de match. Ce document ne concerne pas la gestion des équipes, calendriers, classements ou actualités.

## 1. Principes généraux

Le codage comporte deux niveaux :

- **Niveau 1 – Action :** boutons rapides regroupés par famille.
- **Niveau 2 – Contexte :** champs adaptés à l'action sélectionnée. Seuls les champs pertinents sont affichés.

Le codage Pau FC est complet. Le codage adverse est volontairement simplifié.

Chaque événement comporte un identifiant unique, l'équipe, la période, le temps de match, la famille, l'action, le résultat, le joueur concerné si identifiable, la ou les zones, et un commentaire facultatif.

Le temps et la période sont alimentés automatiquement par le chronomètre. Le terrain est découpé en 18 zones (3 couloirs × 6 bandes de profondeur). L'orientation est normalisée dans le sens d'attaque du Pau FC et inversée automatiquement au changement de côté.

## 2. Niveau 1 – Boutons d'action Pau FC

### A. Conservation
- Passe : réussie / ratée
- Contrôle : réussi / raté
- Conduite : conservée / perte
- Protection : conservée / perdue
- Remise : réussie / ratée

### B. Progression
- Passe progressive : réussie / ratée
- Passe clé : réussie / ratée
- Renversement : réussi / raté
- Dribble / élimination : réussi / raté
- Débordement : réussi / raté
- Centre : réussi / raté
- Entrée dans le dernier tiers
- Entrée dans la surface

### C. Finition
- Tir : but / cadré / non cadré / contré
- Occasion : créée / non concrétisée
- Dernière passe : réussie / ratée
- Face-à-face : but / arrêté / manqué

### D. Duels
- Duel offensif : gagné / perdu
- Duel défensif : gagné / perdu
- Duel aérien : gagné / perdu
- Deuxième ballon : récupéré / perdu

### E. Défense
- Interception
- Récupération
- Tacle : réussi / manqué
- Dégagement : maîtrisé / non maîtrisé
- Blocage
- Faute commise : avec / sans carton
- Faute subie

### F. Pressing
- Pressing individuel : efficace / inefficace
- Pressing collectif : efficace / inefficace
- Contre-pressing : récupération / échec
- Récupération haute

### G. Transitions
- Transition offensive : favorable / défavorable
- Transition défensive : réussie / subie
- Contre-attaque : aboutie / non aboutie
- Récupération après perte : réussie / échouée

### H. Phases arrêtées
- Corner offensif : occasion / sans danger
- Coup franc offensif : occasion / sans danger
- Touche offensive : conservation / perte
- Corner défensif : ballon récupéré / danger subi
- Coup franc défensif : ballon récupéré / danger subi
- Penalty : but / arrêté / manqué

### I. Gardien
- Arrêt : réussi / but encaissé
- Sortie aérienne : réussie / manquée
- Sortie au sol : réussie / manquée
- Relance à la main : réussie / ratée
- Relance au pied : réussie / ratée
- Jeu long : réussi / raté
- Duel 1 contre 1 : gagné / perdu

## 3. Niveau 1 – Codage simplifié de l'adversaire

Boutons proposés :
- Attaque / progression
- Tir / occasion
- Récupération
- Perte de balle
- Centre
- Corner / coup franc

Le codage adverse collecte en priorité le type d'action, la zone, le résultat lorsqu'il est pertinent, le joueur adverse facultatif et la conséquence sur l'organisation du Pau FC.

## 4. Niveau 2 – Socle commun

Champs communs à chaque événement :
- Équipe : Pau FC ou adversaire.
- Joueur responsable, si identifiable.
- Période et temps de match : automatiques.
- Résultat : selon le type d'action.
- Zone de départ et/ou zone d'arrivée : selon la nature de l'action.
- Commentaire : facultatif.

Les champs non applicables ne sont pas affichés. Les champs nécessaires aux calculs statistiques sont structurés et contrôlés.

## 5. Niveau 2 – Critères spécifiques par action

| Action | Critères complémentaires |
|---|---|
| Passe | Type (courte, longue, verticale, diagonale, renversement, clé, centre), destinataire, intention (conserver, progresser, déséquilibrer), pression |
| Contrôle | Orientation, pression, résultat |
| Conduite | Progression, élimination, perte, pression |
| Protection | Résultat, pression, zone |
| Remise | Type, destinataire, résultat |
| Duel | Type, gagné/perdu, zone |
| Deuxième ballon | Récupéré/perdu, équipe qui reprend la possession, zone |
| Tir | Zone, cadré/non cadré/contré/but, origine de l'action, partie du terrain |
| Occasion | Origine, joueur impliqué, issue |
| Face-à-face | But/arrêt/manqué, joueur impliqué |
| Interception | Zone, récupération effective, orientation de la possession |
| Récupération | Zone, hauteur, contexte |
| Tacle | Réussi/manqué, faute éventuelle |
| Dégagement | Résultat, zone de départ et d'arrivée si connue |
| Blocage | Type de tentative bloquée, zone |
| Faute | Équipe, joueur, zone, carton éventuel |
| Pressing | Individuel/collectif, zone, efficacité, récupération provoquée |
| Contre-pressing | Récupération/échec, délai ou séquence liée si mesurable |
| Transition | Origine, destination, issue, durée, séquence associée |
| Centre | Couloir, hauteur/type, zone d'arrivée, destinataire éventuel, issue |
| Corner | Côté, organisation, premier contact, issue |
| Coup franc | Zone, type, issue |
| Touche | Zone, conservation/perte |
| Penalty | Tireur, but/arrêt/manqué |
| Gardien | Type d'intervention, résultat, type et destination de relance |

### Pression – règle validée
La pression est renseignée sur toutes les actions où elle a du sens, en particulier les actions techniques. Échelle :
- Aucune
- Faible
- Forte

### Détail des passes – règle validée
Le niveau de détail est complet : type, résultat, destinataire, intention, pression et zones pertinentes.

## 6. Règles anti-doubles comptages

- Une passe verticale réussie compte comme **une passe**, avec l'attribut « verticale ».
- Une passe clé compte comme **une passe**, avec l'attribut « clé ».
- Une passe peut cumuler plusieurs attributs (par exemple progressive et clé) mais ne compte qu'une fois dans le volume total des passes.
- Un centre est une passe avec l'attribut « centre » ; il ne crée pas une deuxième passe distincte.
- Un tir qui devient un but compte comme un tir, un tir cadré et un but.
- Une interception suivie d'une récupération constitue un seul événement de récupération, avec l'attribut « interception », si elle correspond à la même action.
- Un duel aérien et un deuxième ballon sont deux événements distincts lorsqu'ils représentent deux actions successives.
- Une récupération haute est une récupération avec l'attribut « zone haute », pas une récupération supplémentaire.
- Un pressing qui provoque une perte peut générer un événement pressing et une perte adverse, reliés entre eux, sans compter deux récupérations.
- Les statistiques sont calculées à partir des événements structurés et de leurs attributs, jamais à partir du nombre de clics ou du seul libellé d'un bouton.

## 7. Séquences collectives

### Gestion validée
Les séquences sont générées automatiquement à partir des changements de possession et peuvent être corrigées manuellement par l'éducateur.

### Règles de base
- Début : récupération ou prise de possession clairement identifiée.
- Déroulement : événements techniques et collectifs associés à la possession.
- Fin : perte, tir, but, arrêt de jeu ou changement de possession.
- Une séquence est reliée aux événements qui la composent.
- Attributs de séquence : durée, nombre d'actions, nombre de passes, zones de départ et d'arrivée, issue, tir ou occasion obtenue.
- Les rebonds, deuxièmes ballons et situations ambiguës de possession doivent pouvoir être corrigés sans dupliquer les événements.

## 8. Statistiques alimentées par le catalogue

### Collectif
- Conservation : passes tentées/réussies/ratées, précision, contrôles, pertes.
- Progression : passes progressives, passes clés, renversements, dribbles, centres, entrées dans le dernier tiers et la surface.
- Finition : tirs, tirs cadrés, buts, tirs contrés, occasions.
- Duels : disputés, gagnés, perdus et taux de réussite.
- Défense : récupérations, interceptions, tacles, dégagements, pertes et pertes dangereuses.
- Pressing : récupérations hautes, pertes provoquées et contre-pressing.
- Transitions : nombre, durée, issue et tirs obtenus.
- Phases arrêtées : volumes et issues offensives/défensives.
- Zones : pertes, récupérations, tirs, centres et progressions par secteur.

### Individuel
- Temps de jeu.
- Ballons joués et actions par catégorie.
- Passes tentées/réussies, progressives et clés.
- Pertes et récupérations.
- Duels, dribbles, tirs, buts et actions défensives.
- Contributions aux séquences.
- Ratios normalisés par 90 minutes lorsque le temps de jeu est connu.

### Règles de calcul
- Précision des passes = passes réussies / passes tentées.
- Réussite des duels = duels gagnés / duels disputés.
- Réussite des dribbles = dribbles réussis / dribbles tentés.
- Précision des tirs = tirs cadrés / tirs.
- Efficacité = buts / tirs.
- Toujours afficher le volume avec le pourcentage.
- Si le dénominateur est nul, afficher N/A.
- Ne pas produire de xG, PPDA ou vitesse de circulation sans données et méthodologie adaptées.
- La possession en pourcentage n'est affichée que si le chronométrage ou le suivi des séquences permet un calcul fiable ; sinon afficher les volumes et durées de séquences.

## 9. Exigences d'interface et de fonctionnement

- Utilisation ordinateur et tablette, avec grandes zones tactiles.
- Codage rapide, nombre de clics limité et champs conditionnels.
- Chronomètre et périodes intégrés.
- Joueurs et temps de jeu associés aux événements.
- Modification et suppression d'événements avec recalcul des statistiques.
- Annulation/rétablissement.
- Sauvegarde automatique après chaque action.
- Export des données du match en JSON et Excel.
- Rapport PDF à la mi-temps et à la fin du match.
- Historique des matchs codés.
- Aucune gestion de calendrier, classement, actualités ou administration générale d'équipes dans le périmètre de cet outil.
- Prévoir une architecture qui pourra accueillir une synchronisation serveur multi-éducateurs ultérieurement.

## 10. Rapports

### PDF mi-temps
- Données de première période uniquement.
- Contexte et score.
- Statistiques principales.
- Analyse offensive/défensive et zones.
- Joueurs à suivre.
- Comparaison aux objectifs pré-match.
- 3 à 5 messages prioritaires pour la deuxième période.
- Commentaires manuels possibles.

### PDF fin de match
- Résultat et contexte.
- Synthèse générale et comparaison des périodes.
- Statistiques collectives et individuelles.
- Analyse des zones, transitions et phases arrêtées.
- Bilan des objectifs et axes de travail.
- Texte automatique factuel, sans interprétation subjective inventée.

## 11. Ordre de développement recommandé

1. Interface responsive et périmètre codage uniquement.
2. Moteur d'événements, catalogue et terrain 18 zones.
3. Gestion des possessions et séquences.
4. Calcul des statistiques collectives et individuelles.
5. Rapports PDF mi-temps et fin de match.
6. Historique, sauvegarde et exports.
7. Tests en situation réelle avec les éducateurs.

## 12. Tests d'acceptation

- Passe réussie et ratée correctement comptabilisées.
- Attributs multiples d'une passe sans double comptage.
- Joueurs entrants/sortants et temps de jeu cohérents.
- Correction d'un événement avec recalcul de toutes les statistiques.
- Rapport de mi-temps limité à la première période.
- Orientation des zones cohérente au changement de côté.
- Séquences automatiques corrigibles.
- PDF conforme aux données réellement codées.
- Données conservées après fermeture accidentelle.
- Utilisation fluide sur tablette.
- Sauvegarde et consultation de l'historique.
