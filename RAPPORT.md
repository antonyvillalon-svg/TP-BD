# Rapport · Projet TP dirigé LocaPro

**Étudiant :** antony

Pour chaque étape : la mesure obtenue (reprise de `results/mesures.json`), la limite constatée, et pourquoi passer à la base suivante. Deux ou trois phrases suffisent ; c'est le raisonnement qui est évalué.

## Les sept étapes

| Étape | Base | Mesure obtenue | Limite constatée | Pourquoi passer à la suivante |
| --- | --- | --- | --- | --- |
| 1 | PostgreSQL | 82.1 % de cases vides sur 18 colonnes en table large ; médiane de 4.266 ms en EAV à 3 critères (3 jointures) contre 2.568 ms en table large. | Le modèle relationnel gère mal les table avec des attributs très variés, soit il crée 82.1 % de valeurs nulles et des changements de schéma, soit il exige une jointure par critère en EAV. | On passe à MongoDB parce que c'est la base de donnée la plus adéquate pour ce type de base de donné. C'est parce qu'un document JSON/BSON peut porter librement les attributs propres à chaque catégorie d'équipement et se lire d'un bloc. |
| 2 | MongoDB | Location naïve : 31 locations confirmées pour 10 unités ; location atomique (`update_one` avec filtre `parc > 0` + `$inc`) : 10. Lecture d'une fiche : p95 0.601 ms avec 1 client, 5.075 ms avec 16 clients (débit 5727/s). | Le document résout le problème du modèle (attributs variés, fiche lue en une requête), mais sous forte charge le p95 explose alors que chaque lecture renvoie une fiche qui n'a pas changé : MongoDB refait à chaque fois le même travail (index, lecture, conversion, réseau). Le débit ne suit plus le nombre de clients. Les paniers, données éphémères, n'ont rien à faire sur disque. | Il faut un cache en mémoire qui serve les fiches populaires sans solliciter MongoDB, et une base faite pour les données éphémères avec durée de vie par clé (paniers, compteurs) : Redis. |
| 3 | Redis | Fiche lue par 16 clients : p95 6.573 ms et 5008 lectures/s depuis MongoDB, contre 1.814 ms et 18504 lectures/s depuis le cache Redis. Avec un cache de 10 s, un tarif modifié reste périmé 10 s. Historique de navigation : 38 octets par événement, soit 413 Go pour un an. | Le cache est rapide parce que la fiche est déjà prête en mémoire, mais on paie deux choses : une copie qui peut être périmée pendant toute la durée du cache, et surtout le volume. Tout doit tenir en RAM sur une seule machine : un an d'historique (413 Go) dépasse de loin la mémoire d'un serveur (7,5 Go ici). Si ce nœud tombe, le service s'arrête et les données non sauvegardées sont perdues. | Il faut une base qui écrive sur disque, répartisse les données sur plusieurs machines et les copie : le volume grandit en ajoutant des nœuds, et la panne d'un nœud ne bloque ni les écritures ni les lectures. C'est Cassandra. |
| 4 | Cassandra | | | |
| 5 | Neo4j | | | |
| 6 | pgvector | | | |
| 7 | Assemblage | | | |

**Conditions de mesure** (machine, mémoire donnée à Docker, nombre de clients simultanés, autres programmes ouverts) :

## Questions de l'étape 4

- Avec N = 3, quels couples (R, W) garantissent de relire la dernière écriture ?
- Pourquoi `QUORUM` survit-il à la panne d'un nœud, et pas `ALL` ?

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
