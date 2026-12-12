# Rapport · Projet TP dirigé LocaPro

**Étudiant :** antony

Pour chaque étape : la mesure obtenue (reprise de `results/mesures.json`), la limite constatée, et pourquoi passer à la base suivante. Deux ou trois phrases suffisent ; c'est le raisonnement qui est évalué.

## Les sept étapes

| Étape | Base | Mesure obtenue | Limite constatée | Pourquoi passer à la suivante |
| --- | --- | --- | --- | --- |
| 1 | PostgreSQL | 82.1 % de cases vides sur 18 colonnes en table large ; médiane de 4.266 ms en EAV à 3 critères (3 jointures) contre 2.568 ms en table large. | Le modèle relationnel gère mal les table avec des attributs très variés, soit il crée 82.1 % de valeurs nulles et des changements de schéma, soit il exige une jointure par critère en EAV. | On passe à MongoDB parce que c'est la base de donnée la plus adéquate pour ce type de base de donné. C'est parce qu'un document JSON/BSON peut porter librement les attributs propres à chaque catégorie d'équipement et se lire d'un bloc. |
| 2 | MongoDB | Location naïve : 31 locations confirmées pour 10 unités ; location atomique (`update_one` avec filtre `parc > 0` + `$inc`) : 10. Lecture d'une fiche : p95 0.601 ms avec 1 client, 5.075 ms avec 16 clients (débit 5727/s). | Le document résout le problème du modèle (attributs variés, fiche lue en une requête), mais sous forte charge le p95 explose alors que chaque lecture renvoie une fiche qui n'a pas changé : MongoDB refait à chaque fois le même travail (index, lecture, conversion, réseau). Le débit ne suit plus le nombre de clients. Les paniers, données éphémères, n'ont rien à faire sur disque. | Il faut un cache en mémoire qui serve les fiches populaires sans solliciter MongoDB, et une base faite pour les données éphémères avec durée de vie par clé (paniers, compteurs) : Redis. |
| 3 | Redis | Fiche lue par 16 clients : p95 6.573 ms et 5008 lectures/s depuis MongoDB, contre 1.814 ms et 18504 lectures/s depuis le cache Redis. Avec un cache de 10 s, un tarif modifié reste périmé 10 s. Historique de navigation : 38 octets par événement, soit 413 Go pour un an. | Le cache est rapide parce que la fiche est déjà prête en mémoire, mais on paie deux choses : une copie qui peut être périmée pendant toute la durée du cache, et surtout le volume. Tout doit tenir en RAM sur une seule machine : un an d'historique (413 Go) dépasse de loin la mémoire d'un serveur (7,5 Go ici). Si ce nœud tombe, le service s'arrête et les données non sauvegardées sont perdues. | Il faut une base qui écrive sur disque, répartisse les données sur plusieurs machines et les copie : le volume grandit en ajoutant des nœuds, et la panne d'un nœud ne bloque ni les écritures ni les lectures. C'est Cassandra. |
| 4 | Cassandra | Écriture du flux de 100 000 pages vues : 3762 événements/s. Les 20 dernières pages d'un client : 1.875 ms (une seule partition lue). Requête « qui a consulté l'équipement 7 » refusée, puis 48.362 ms avec ALLOW FILTERING. Panne d'un nœud (2 nœuds en service) : ONE répond (1.818 ms), QUORUM répond (2.313 ms), ALL échoue (Unavailable). | Cassandra absorbe un flux massif sur disque, réparti et copié sur 3 nœuds, et continue de répondre en QUORUM malgré la panne d'un nœud. Mais chaque table est conçue pour une seule requête : la clé de partition décide où vivent les lignes, et toute question qui ne suit pas cette clé est refusée, ou oblige à lire toute la table avec ALLOW FILTERING. Il n'y a aucune jointure. | Les clients qui ont loué cet équipement ont aussi loué, demande de suivre des liens client, équipement, client, équipement. Sans jointure, il faudrait une requête par client dans le code de l'application, ou une table pré-calculée par question, à mettre à jour à chaque location. Dans un graphe, chaque saut suit directement un lien : Neo4j. |
| 5 | Neo4j | Recommandation à 2 sauts : 3.943 ms en Cypher contre 71.56 ms en SQL ; à 3 sauts : 36.876 ms contre 1404.007 ms. « Ponceuse pour la terrasse » cherché par le nom : seulement 21 équipements pour la terrasse parmi les 50 trouvés, et 337 équipements pour la terrasse introuvables. Expérience : SQL coûte le même temps pour un équipement très loué (27 clients, 42.39 ms) et peu loué (2 clients, 42.903 ms), alors que Cypher suit la popularité (4.432 ms contre 2.918 ms) : SQL paie la jointure sur toute la table quel que soit l'équipement, le graphe ne parcourt que les liens réellement atteints. | Chaque saut ajoute une jointure en SQL, et l'écart se creuse : la requête passe de 71.56 ms à 1404.007 ms. Le graphe reste rapide car il suit les liens depuis les seuls nœuds atteints. Mais il ne connaît que les liens et les noms : un équipement qui ne contient pas le mot cherché et n'est relié à rien de ce que le client a loué est invisible (337 équipements pour la terrasse ratés). | Il faut comparer le sens des descriptions, pas les mots ni les liens : chaque fiche devient un vecteur et on cherche les plus proches, même sans mot commun. C'est la base vectorielle (pgvector). |
| 6 | pgvector | Rappel@10 maximal de 0.833 (ef_search = 320, jamais 0,95). MRR sur l'intention : 0.62 (mots), 0.77 (sens), 0.88 (fusion) ; sur la référence : 1 (mots), 0 (sens), 0.88 (fusion). Testée sur nos propres requêtes, la référence « JX-671 » est retrouvée par les mots et la fusion, mais jamais par le sens. | Le sens comprend l'intention, mais perd en précision, une référence n'a pas de sens à comparer, et l'index approché manque des voisins. | Aucune base ne fait tout, la fusion combine mots et sens. Il faut donc faire travailler les bases ensemble. |
| 7 | Assemblage | | | |

**Conditions de mesure** (machine, mémoire donnée à Docker, nombre de clients simultanés, autres programmes ouverts) :

## Questions de l'étape 4

- Avec N = 3, quels couples (R, W) garantissent de relire la dernière écriture ?
 Il faut R + W > N, soit R + W ≥ 4 : les copies lues et les copies écrites ont alors au moins un nœud en commun, donc la lecture voit forcément la dernière écriture. Cela donne (1, 3), (2, 2), (3, 1), (2, 3), (3, 2) et (3, 3). Le couple (2, 2), QUORUM en lecture et en écriture, est le meilleur compromis : c'est le seul qui garantit la dernière écriture tout en supportant la panne d'un nœud, puisque tous les autres exigent ALL d'un côté.

- Pourquoi `QUORUM` survit-il à la panne d'un nœud, et pas `ALL` ?
Avec un facteur de copie de 3, QUORUM attend la majorité des copies, soit 2. Quand un nœud tombe, il en reste 2 : la lecture répond (2.313 ms mesurées avec 2 nœuds en service). ALL attend les 3 copies ; l'une étant injoignable, Cassandra refuse de répondre plutôt que de répondre sans la garantie demandée. ONE continue aussi de répondre (1.818 ms), mais sans garantir la dernière écriture.

## Questions de l'étape 7

- Pourquoi PostgreSQL passe-t-il en premier, et pourquoi l'événement est-il écrit dans la même transaction que la réservation ?
- Pendant la panne du graphe, que voit le client avec la location directe, et avec la location fiable ? Combien de désaccords restent dans chaque cas ?
- Qu'est-ce qui rend chaque effet de `propager()` rejouable ? Que se passerait-il sans cela ?
- Que garantit la boîte d'envoi, et que ne garantit-elle pas ? Pourquoi ne pas faire une seule transaction sur les quatre bases ?

## Architecture finale

Une ligne par donnée de LocaPro.

| Donnée | Base | Copies | Niveau de garantie | Mesure qui justifie ce choix |
| --- | --- | --- | --- | --- |
| Réservations et parc | | | | |
| Catalogue des équipements | | | | |
| Panier | | | | |
| Cache des fiches, équipements les plus loués | | | | |
| Historique de navigation | | | | |
| Recommandations | | | | |
| Recherche (mots et sens) | | | | |

**Ce qui casserait d'abord avec cent fois plus d'utilisateurs, et pourquoi :**
