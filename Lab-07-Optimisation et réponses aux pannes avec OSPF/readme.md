# LAB 07 - Optimisation et tolérance aux pannes avec OSPF

📅 Date de réalisation : 16 décembre 2026
## 🎯 Objectif

Dans ce TP mon objectif est de continuer à étudier le protocole OSPF étudié dans mon TP précèdent.
Après avoir appris à configurer OSPF et à permettre aux routeurs d'échanger automatiquement leurs routes, je souhaite maintenant comprendre comment 
ce protocole choisit les meilleurs chemins et comment il réagit lorsqu'une liaison réseau ne devient plus disponible.
Pour cela, je vais mettre en place une topologie en triangle composée de trois routeurs et proposé par une IA. Cette architecture permettra de disposer de plusieurs chemins pour atteindre certains réseaux distants.

L'objectif sera notamment de modifier le coût OSPF pour influencer le choix des routes, puis de simuler une panne afin d'observer la capacité du protocole à trouver un autre chemin.


## 🏗️ Topologie proposée

Le réseau sera composé de :

- 3 routeurs Cisco 2911 (ce modèle afin de disposer de trois interfaces GigabitEthernet)
- 3 switchs Cisco 2960
- 3 ordinateurs fixes

Les trois routeurs seront reliés entre eux en triangle. Chaque routeur sera également connecté à un réseau local contenant un ordinateur.
Cette architecture permettra à chaque routeur de disposer de deux chemins possibles pour communiquer avec les autres routeurs.


## Plan d'adressage IP

### Liaisons entre les routeurs

| Équipement | Interface | Adresse IP | Masque |
|---|---|---|---|
| R1 | G0/1 | 10.0.0.1 | 255.255.255.252 |
| R2 | G0/1 | 10.0.0.2 | 255.255.255.252 |
| R2 | G0/2 | 10.0.0.5 | 255.255.255.252 |
| R3 | G0/1 | 10.0.0.6 | 255.255.255.252 |
| R1 | G0/2 | 10.0.0.9 | 255.255.255.252 |
| R3 | G0/2 | 10.0.0.10 | 255.255.255.252 |

### Réseaux locaux

| Équipement | Interface | Adresse IP | Masque |
|---|---|---|---|
| R1 | G0/0 | 192.168.1.1 | 255.255.255.0 |
| R2 | G0/0 | 192.168.2.1 | 255.255.255.0 |
| R3 | G0/0 | 192.168.3.1 | 255.255.255.0 |

### Configuration des PC

| Machine | Adresse IP | Passerelle par défaut |
|---|---|---|
| PC0 | 192.168.1.10 | 192.168.1.1 |
| PC1 | 192.168.2.10 | 192.168.2.1 |
| PC2 | 192.168.3.10 | 192.168.3.1 |

## 📖 Quelques notions théoriques

### 1. Le coût OSPF
*(Selon Chatgpt)*
OSPF utilise une valeur appelée coût pour déterminer le meilleur chemin vers une destination.

Ce coût est principalement calculé à partir de la bande passante (capacité maximale de transfert de données d'une connexion réseau sur un temps donné) des interfaces réseau. 
*Plus le coût d'une liaison est faible, plus celle-ci est intéressante pour le protocole.*

Il est également possible de modifier manuellement le coût d'une interface avec la commande suivante :

```bash
ip ospf cost 10
```

Cela permet d'influencer le choix du chemin sans modifier la topologie.

### 2. La redondance réseau
*(Selon CHATGPT)*
La redondance consiste à prévoir plusieurs chemins possibles pour assurer la continuité des communications.
Dans cette topologie, les routeurs sont reliés en triangle. Si une liaison entre deux routeurs devient indisponible, les données peuvent potentiellement emprunter le troisième routeur pour atteindre leur destination.
Cette architecture permet donc d'éviter qu'une seule liaison défaillante entraîne nécessairement une interruption totale des communications.


### 3. La convergence OSPF

La convergence correspond a un processus par lequel les routeurs mettent à jour leurs informations de routage après une modification de la topologie.
Lorsqu'une liaison tombe, OSPF détecte le changement, actualise sa base de données topologique et recalcule les meilleurs chemins grâce à l'algorithme SPF (*Shortest Path First*).
Les routeurs peuvent ainsi adapter leurs tables de routage pour utiliser un chemin alternatif lorsqu'il existe.


## ⚙️ Étapes de réalisation

### 1. Création de la topologie

Après avoir ajouté les équipements nécessaires dans Cisco Packet Tracer, je vais construire une architecture en triangle.

Chaque routeur sera connecté à son réseau local ainsi qu'aux deux autres routeurs.

![architecture projet](architecture.png)

### 2. Configuration des interfaces réseau

Après avoir réalisé le câblage, je réalise l'attribution des adresses IP aux interfaces des routeurs en fonction du plan d'adressage présenté ci-dessus.

Exemple de configuration pour R1 :

```bash
enable
configure terminal

interface gigabitEthernet 0/0
ip address 192.168.1.1 255.255.255.0
no shutdown
exit

interface gigabitEthernet 0/1
ip address 10.0.0.1 255.255.255.252
no shutdown
exit

interface gigabitEthernet 0/2
ip address 10.0.0.9 255.255.255.252
no shutdown
exit
```
Je fais de meme avec les valeurs correspondantes pour les autres routeurs.

### 3. Configuration des PC

Je configure par la suite manuellement les adresses IP, les masques de sous-réseau et les passerelles par défaut des trois ordinateurs fixes.

Avant d'activer OSPF, je me suis assurer que chaque ordinateur pouvais communiquer avec son routeur local grâce à des tests de ping.
Les résultats étaient tous positifs.

### 4. Activation du protocole OSPF

Sur chaque routeur, j'activer le processus OSPF et déclare les réseaux directement connectés.

Voici les commandes tapés pour R1 :

```bash
router ospf 1
network 192.168.1.0 0.0.0.255 area 0
network 10.0.0.0 0.0.0.3 area 0
network 10.0.0.8 0.0.0.3 area 0
```

Sur R2 :

```bash
router ospf 1
network 192.168.2.0 0.0.0.255 area 0
network 10.0.0.0 0.0.0.3 area 0
network 10.0.0.4 0.0.0.3 area 0
```

Sur R3 :

```bash
router ospf 1
network 192.168.3.0 0.0.0.255 area 0
network 10.0.0.4 0.0.0.3 area 0
network 10.0.0.8 0.0.0.3 area 0
```

Les trois routeurs utilisent la zone OSPF 0 (*Area 0*).
Une fois la configuration terminée, je vérifie que les voisins OSPF sont tous correctement établis.


### 5. Vérification des voisins et des tables de routage

Par la suite je vérifie les relations de voisinage entre les routeurs avec la commande :

```bash
show ip ospf neighbor
```
Voici une capture d'écran plsu précise sur l'architecture obtenu jusqu'a maintenant:

![architecture projet](architecture2.png)


### 6. Modification du coût OSPF

Grace a une lecture de documentation j'ai appris qu'il était possible de modifier le coût des liaison directe entre les routeurs. Pour tester cela je décide donc de modifier le coût de la liaison directe entre R1 et R3 afin d'influencer le choix du meilleur chemin.

Sur R1, voici l'enchainement de commandes:

![modification cout ospf_R1](config_ospf_cost_r1.png)


Sur R3 :

![modification cout ospf_R3](config_ospf_cost_r3.png)

En augmentant le coût de cette liaison, je souhaite forcer OSPF à privilégier le chemin passant par R2 pour atteindre le réseau distant.

Je vérifie le changement de route avec :

![modification cout ospf](cout_ospf.png)

Ici sur cette Screenshot représentant les résultats obtenu on peut voir que la route emprunté pour accéder à l'ordinateur (192.168.3.10) à partir de R1 ne passe plus directement
par la liaisaon R1-R3 mais plutôt par la liasion R1-R2-R3 car cette dernière à un cout OSPF plus faible que la première.


### 7. Simulation d'une panne réseau

Pour terminer, je vais simuler une panne en désactivant la liaison directe entre R1 et R3.

Sur R1 :

```bash
configure terminal
interface gigabitEthernet 0/2
shutdown
exit
```

Je pourrai alors observer le comportement d'OSPF et vérifier si les routeurs utilisent automatiquement le chemin alternatif passant par R2.

Pour cela, je vais consulter à nouveau les voisins OSPF et les tables de routage :

```bash
show ip ospf neighbor
show ip route
```

Je vais également effectuer de nouveaux tests de connectivité depuis PC0 vers PC2 :

```bash
ping 192.168.3.10
```

La configuration fonctionne correctement car la communication entre les deux machines est rétablie après la convergence d'OSPF, en passant par R2.

Pour terminer, je pourrai réactiver la liaison avec la commande `no shutdown` et observer le retour à la topologie initiale.

## 📚 Remarque

Ce TP me permettra d'approfondir mes connaissances sur le protocole OSPF et de mieux comprendre la manière dont il sélectionne les meilleurs chemins.

J'ai également eu l'occasion de découvrir les notions de coût, de redondance et de convergence.

Enfin, la simulation d'une panne ma permis de mieux comprendre l'intérêt du routage dynamique par rapport à une configuration reposant uniquement sur des routes statiques.

⭐ Niveau de difficulté : ⭐⭐⭐☆☆
