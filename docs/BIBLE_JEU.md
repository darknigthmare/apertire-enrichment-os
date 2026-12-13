# Aperture Enrichment Operating System — Bible du jeu de gestion

Révision du 13 décembre 2026. Dépôt : `darknigthmare/apertire-enrichment-os`. Nom de l'expérience : **AEOS**.

## 1. Origine et statut

Les échanges des 7 et 8 juillet 2026 placent le joueur dans une console Aperture/Portal, à la tête d'un noyau central administrateur. L'utilisateur demande des fonctions cohérentes avec le lore et un écran PotatOS dédié. Le [README](../README.md) décrit l'éditeur de chambres, les sujets, la simulation, les annonces et les diagnostics.

Cette bible formalise l'expérience de gestion déjà définie par ces sources. Les éléments détaillés de chambre sont une adaptation de jeu. Une fonction décrite dans le dépôt n'est pas considérée comme nouvellement testée par cette rédaction.

## 2. Promesse et piliers

**Concevoir, superviser et évaluer des chambres de test depuis le noyau central.** Le joueur administre l'installation et ses protocoles ; son rôle principal n'est pas celui d'un sujet incarné dans un parcours Portal.

- **Causalité des tests :** un dispositif placé doit influer sur le parcours et le résultat.
- **Console incarnée :** l'interface donne l'impression de commander une installation.
- **Itération :** chaque rapport aide à corriger la chambre et à relancer un essai.
- **Personnalité du noyau :** sarcasme, annonces et diagnostics expriment un point de vue cohérent.
- **Mémoire de l'installation :** chambres, sujets, résultats et réglages peuvent être sauvegardés.

## 3. Boucle principale

Créer ou sélectionner une chambre → choisir son ambiance et sa géométrie → disposer les composants → relier les déclencheurs → vérifier les anomalies → affecter un sujet et des directives → lancer la simulation → observer les événements et les indicateurs → modifier la chambre à partir du rapport.

La simulation doit montrer ce qui s'est produit et pourquoi. Un résultat graphique flatteur ne remplace pas un enchaînement cohérent des composants. Les diagnostics distinguent erreur de configuration, limite du simulateur et échec du sujet.

## 4. Éditeur de chambres

La grille 2D porte dimensions, composants, rotations et liens de déclenchement. Entrée et sortie doivent avoir une fonction lisible. Le joueur peut sélectionner une cellule, orienter son élément et lier un bouton à un dispositif.

| Famille | Rôle de conception |
| --- | --- |
| Sas, portes et ascenseurs | Structurer l'entrée, les étapes et la sortie |
| Surfaces et portails | Organiser les connexions spatiales de la chambre |
| Cubes, boutons et récepteurs | Créer des conditions compréhensibles d'activation |
| Lasers, tourelles et dangers | Définir exposition, obstacles et possibilités de test |
| Gels, plaques de foi, ponts et funnels | Modifier les déplacements et les trajectoires |
| Panneaux et géométrie mobile | Transformer l'état de la salle pendant le test |

Les fonctions réellement supportées doivent être distinguées des composants encore catalogués pour conception. Une validation de présence d'entrée/sortie ne prouve pas automatiquement la solvabilité de tous les assemblages possibles.

## 5. Sujets, directives et résultats

Le registre regroupe sujets humains et androïdes de coopération. L'affectation d'un sujet précise la chambre, les équipements ou règles activés et le profil d'annonce. Les rapports chronologiques et courbes de rendement rendent les événements consultables après l'essai.

La cible de conception est de pouvoir relier une modification à son effet : changement de déclencheur, danger déplacé ou équipement activé. Les résultats doivent permettre de comparer deux configurations sans écraser implicitement leur identité. Les valeurs et comportements détaillés restent ceux des données et du moteur de simulation.

## 6. Univers et présentation des périodes

Clinical, Decayed et Old Aperture font partie des styles décrits par le README. Les échanges évoquent aussi reconstruction, coopération et chaos comme directions de chambres. Une période et un style doivent être associés clairement au scénario plutôt que combinés au hasard.

Le noyau, les systèmes de sécurité, les annonces, le registre et les diagnostics de réacteur composent l'univers de l'administrateur. L'écran PotatOS demandé doit avoir une fonction et une personnalité reconnaissables dans la console ; son état de réalisation doit être suivi séparément du simple fait qu'il figure dans cette bible.

## 7. Progression et objectifs

Le projet met l'accent sur une progression de conception et d'évaluation : améliorer les chambres, gérer le registre et maîtriser de nouvelles combinaisons. La bible ne crée pas une campagne chiffrée, une monnaie ou un système de déblocage absent des sources.

Pour une extension future, un objectif doit être formulé à travers les systèmes existants : corriger une anomalie, réussir un test sous contrainte, comparer des protocoles ou remettre une salle en fonctionnement. Sa récompense et sa persistance devront être précisées avant d'être annoncées comme jouables.

## 8. Annonces, art et son

La console possède un habillage CRT, des lueurs bleues/oranges et un vocabulaire de terminal scientifique. Les illustrations propres au projet représentent sujets, noyaux, tourelles, chambres et infrastructures. Elles servent la reconnaissance d'un état et d'une fonction.

La console d'annonces combine variables et phrases de la persona du noyau. Sons de démarrage, carillons, alarmes et bips accompagnent la navigation. Une annonce doit correspondre au test ou à l'événement concerné ; les informations indispensables restent également lisibles dans les rapports.

## 9. Interface et continuité

Les parcours principaux sont tableau de bord, registre, éditeur, simulateur et annonces. Ils doivent permettre de revenir à une chambre sans perdre son travail. Une erreur de validation doit localiser son composant et expliquer son effet.

Le dépôt décrit une base locale synchronisée avec `localStorage` et un export/restauration JSON. Les identifiants des chambres, composants, sujets et liens doivent être conservés. Une restauration doit vérifier la structure avant de remplacer l'installation courante. Sur écran étroit, le registre et les propriétés de cellule doivent rester utilisables sans rendre la grille illisible.

## 10. Production et recette

Parcours de référence : créer une salle → placer entrée, sortie, déclencheur et danger → relier le mécanisme → lancer un test → retrouver le rapport → modifier le lien → relancer → exporter et réimporter. Vérifier que les deux configurations produisent des événements cohérents et que les liens survivent à la sauvegarde.

Priorités proposées : vérifier les diagnostics et leurs limites ; rendre les liens de déclenchement plus lisibles ; compléter les comportements des dispositifs catalogués ; préciser la place de PotatOS ; améliorer la comparaison des essais et le parcours tactile. Ces critères décrivent le travail de validation, pas une nouvelle livraison de gameplay.

## 11. Sources

- Conversations AEOS des 7–8 juillet 2026 : noyau administrateur, fonctions de lore et PotatOS.
- [README, fonctionnement de l'éditeur et du simulateur](../README.md).
- Structure du projet : `src/data`, `src/simulation`, `src/pages`, `src/db` et `src/types`, décrite par le README.

Chaque ajout doit préciser sa place dans l'éditeur, sa règle de simulation, son retour de diagnostic et sa persistance.
