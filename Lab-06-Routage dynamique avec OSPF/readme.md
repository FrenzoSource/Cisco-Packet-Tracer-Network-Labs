# LAB 06 - Mise en place du routage dynamique avec OSPF

📅 Date de réalisation : Samedi 12 décembre 2026

## 🎯 Objectif

Dans ce TP, mon objectif est de découvrir le routage dynamique avec le protocole OSPF (*Open Shortest Path First*).
Lors du TP précédent, j'ai appris à configurer manuellement des routes statiques pour permettre à deux réseaux différents de communiquer.
Cette fois, je vais utiliser OSPF plutot que le routage statique afin de permettre aux routeurs d'échanger automatiquement.

L'objectif est de connecter trois petits réseaux locaux à l'aide de trois routeurs et de vérifier que les machines peuvent communiquer entre elles.

## 🏗️ Topologie proposée

Le réseau sera composé de :

- 3 routeurs Cisco 2911 (cette version en particulier car elle dispose de 3 ports gigabitEthernet).
- 3 switchs Cisco 2960.
- 3 Ordinateurs fixe.


## Plan d'adressage IP

| Équipement | Interface | Adresse IP | Masque |
|---|---|---|---|
| R1 | G0/0 | 192.168.1.1 | 255.255.255.0 |
| R1 | G0/1 | 10.0.0.1 | 255.255.255.252 |
| R2 | G0/0 | 192.168.2.1 | 255.255.255.0 |
| R2 | G0/1 | 10.0.0.2 | 255.255.255.252 |
| R2 | G0/2 | 10.0.0.5 | 255.255.255.252 |
| R3 | G0/0 | 192.168.3.1 | 255.255.255.0 |
| R3 | G0/1 | 10.0.0.6 | 255.255.255.252 |

### Configuration des PC

| Machine | Adresse IP | Passerelle par défaut |
|---|---|---|
| PC0 | 192.168.1.10 | 192.168.1.1 |
| PC1 | 192.168.2.10 | 192.168.2.1 |
| PC2 | 192.168.3.10 | 192.168.3.1 |

## ⚙️ Étapes de réalisation

### 1. Création de la topologie

Après avoir ajouter les élèments nécessaire dans Cisco Packet Tracer nous obtenons l'architecture suivante:
![architecture projet](architecture_avantospf.png)

### 2. Configuration des interfaces réseau

Graces aux commandes apprises lors de mes activités récentes j'ai attribuer les adresses IP aux interfaces des routeurs en fonction du
plan d'adressage que je me suis donné (voir le tableau plus haut).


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
```


### 3. Configuration des PC

Après cela, j'ai configurer manuellement les adresses IP, masques de sous-réseau et passerelles par défaut (Default Gateway) des trois ordinateurs.
J'ai par ailleurs vérifier que chaque ordi pouvait communiquer avec son routeur local grâce a des envoies de ping.


### 4. Activation du protocole OSPF

Sur chaque routeur, nous pouvons donc commencer a activer le processus OSPF en tapant :

```bash
router ospf 1
```

Nous déclarons ensuite les réseaux directement connectés afin qu'ils soient annoncés aux autres routeurs.

Voici les commandes pour le premier routeur (R1) :

```bash
router ospf 1
network 192.168.1.0 0.0.0.255 area 0
network 10.0.0.0 0.0.0.3 area 0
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
```

![activation_ospf_r1](activation_ospf_r1.png)

Les trois routeurs utilisent ici la zone OSPF 0 (*Area 0*).

### 5. Vérification des voisins OSPF

La commande suivante m'a permis de vérifier que les routeurs communiquent correctement entre eux :

```bash
show ip ospf neighbor
```
Ainsi j'ai pu obtenir le résultat suivant concernant R1:

![voisins_ospf_r1](r1_voisins_ospf.png)


### 6. Vérification des tables de routage

Afficher les routes connues par chaque routeur :

```bash
show ip route
```
![table_routage_r1_ospf](table_routage_r1.png)

Les routes apprises grâce à OSPF sont identifiées par la lettre `O`.
Cela permet de vérifier que les réseaux distants ont bien été découverts automatiquement.

### 7. Tests de connectivité

Depuis PC0, effectuer des tests vers PC1 et PC2 avec la commande :

```bash
ping 192.168.2.10
ping 192.168.3.10
```



## 📚 Remarque

Ce TP m'a permis de découvrir le fonctionnement du routage dynamique et de comprendre les différences avec le routage statique vu dans le TP précédent.

J'ai également découvert comment les routeurs peuvent échanger automatiquement leurs informations de routage grâce à OSPF.

⭐ Niveau de difficulté : ⭐⭐⭐☆☆
