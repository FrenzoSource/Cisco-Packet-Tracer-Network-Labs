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
