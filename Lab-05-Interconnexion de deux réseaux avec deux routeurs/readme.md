# Lab 05 - Interconnexion de deux réseaux avec deux routeurs

📅 Date de réalisation : vendredi 17 décembre 2026

## 🎯 Objectif

Pour cette nouvelle activité, je souhaite aller un peu plus loin dans la configuration réseau en essayant de faire communiquer deux réseaux locaux différents.

Jusqu'à présent, j'ai notamment découvert la création d'un réseau simple ainsi que la mise en place de VLAN sur switch. Cependant, deux appareils appartenant à des réseaux différents ne peuvent pas communiquer directement sans équipement capable d'assurer le routage.

L'objectif de ce TP proposé est donc de comprendre comment deux routeurs peuvent permettre à deux réseaux distincts de communiquer entre eux, notamment grâce à la configuration de routes statiques..

---

## 🏗️ Topologie proposée

Pour cette activité, j'ai choisi de construire une architecture réseau composée des appareils suivants :

- 2 ordinateurs fixes.
- 2 Switchs Cisco 2960.
- 2 routeurs Cisco.
- Des câbles Ethernet pour relier les différents équipements.

Le principe est de créer deux réseaux locaux indépendants, chacun composé d'un ordinateur, d'un switch et d'un routeur.

Les deux routeurs seront ensuite reliés entre eux afin de permettre la communication entre les deux réseaux.

### Plan d'adressage IPv4

Pour organiser mon architecture, j'ai choisi de travailler avec trois réseaux IPv4 différents :

| Équipement | Interface | Adresse IPv4 | Masque |
|---|---|---|---|
| PC0 | FastEthernet0 | 192.168.1.10 | 255.255.255.0 |
| Routeur R1 | GigabitEthernet0/0 | 192.168.1.1 | 255.255.255.0 |
| Routeur R1 | GigabitEthernet0/1 | 10.0.0.1 | 255.255.255.252 |
| Routeur R2 | GigabitEthernet0/1 | 10.0.0.2 | 255.255.255.252 |
| Routeur R2 | GigabitEthernet0/0 | 192.168.2.1 | 255.255.255.0 |
| PC1 | FastEthernet0 | 192.168.2.10 | 255.255.255.0 |

Les passerelles par défaut seront les suivantes :

- PC0 : 192.168.1.1
- PC1 : 192.168.2.1

Le réseau 10.0.0.0/30 sera utilisé uniquement pour assurer la liaison entre les deux routeurs.

Voici le schéma que je souhaite obtenir à la fin de l'activité :

![Architecture projet](architecture_reseaux.png)

---

## ⚙️ Étapes de réalisation

### 1. Mise en place des appareils et connexions

La première étape consiste à placer les différents appareils dans Cisco Packet Tracer et à les relier entre eux.

Je commence par la construction des deux réseaux locaux :

- PC0 est relié au Switch 0.
- Switch 0 est relié au routeur R1 sur l'interface GigabitEthernet0/0.
- PC1 est relié au Switch 1.
- Switch 1 est relié au routeur R2 sur l'interface GigabitEthernet0/0.

Je relie ensuite les deux routeurs entre eux en utilisant leurs interfaces GigabitEthernet 0/0/1.

L'architecture est donc séparée en deux réseaux locaux, mais les routeurs disposent d'une liaison commune permettant potentiellement de faire circuler des informations entre eux.

### 2. Configuration des adresses IPv4

Avant de pouvoir tester la communication, il est nécessaire de configurer les adresses IPv4 de chaque équipement.
Je commence par configurer les ordinateurs depuis l'onglet :

`PC > Desktop > IP Configuration`

Pour PC0, je renseigne les informations suivantes :

- Adresse IP : 192.168.1.10
- Masque : 255.255.255.0
- Passerelle par défaut : 192.168.1.1

Pour PC1 :

- Adresse IP : 192.168.2.10
- Masque : 255.255.255.0
- Passerelle par défaut : 192.168.2.1

La passerelle par défaut correspond ici à l'adresse du routeur présent sur le réseau local. C'est par cet équipement que l'ordinateur pourra envoyer des informations vers un autre réseau.

### 3. Configuration du premier routeur (R1)

Je me rends dans le CLI du premier routeur afin de configurer ses deux interfaces réseau (in et out).

Je commence par passer en mode privilégié puis en mode configuration :

```bash
enable
configure terminal
hostname R1
```

Je configure ensuite l'interface reliée au Switch 0 :

```bash
interface gigabitEthernet 0/0
ip address 192.168.1.1 255.255.255.0
no shutdown
exit
```

Cette interface permet au routeur de communiquer avec les appareils du réseau 192.168.1.0/24.



Je configure maintenant l'interface qui sera reliée au second routeur :

```bash
interface gigabitEthernet 0/1
ip address 10.0.0.1 255.255.255.252
no shutdown
exit
```

Cette seconde interface appartient au réseau 10.0.0.0/30.

Je termine la configuration :

```bash
end
```
![Architecture projet](config_R1.png)


### 4. Configuration du second routeur (R2)

Je réalise maintenant la même opération sur le deuxième routeur.

Je commence par accéder au mode de configuration :

```bash
enable
configure terminal
hostname R2
```

Je configure l'interface reliée au Switch 1 :

```bash
interface gigabitEthernet 0/0
ip address 192.168.2.1 255.255.255.0
no shutdown
exit
```

Puis je configure l'interface reliée au premier routeur :

```bash
interface gigabitEthernet 0/1
ip address 10.0.0.2 255.255.255.252
no shutdown
exit
```

Je termine également avec :

```bash
end
```

***Les deux routeurs possèdent maintenant une adresse IPv4 sur leur liaison commune.***

### 5. Vérification de la connexion entre les deux routeurs

Avant de chercher à faire communiquer les deux ordinateurs, je souhaite vérifier que les deux routeurs arrivent bien à communiquer entre eux.

Pour cela, je me rends dans le CLI de R1 et j'utilise la commande suivante :

```bash
ping 10.0.0.2
```

Je constate que tout est bien config comme R1 reçoit des réponses de R2.


La commande suivante peut notamment être utile pour vérifier l'état des interfaces :

```bash
show ip interface brief
```


### 6. Mise en place du routage statique

C'est la partie principale de cette activité.

Même si les deux routeurs sont maintenant reliés entre eux, ils ne connaissent pas automatiquement l'ensemble des réseaux présents dans l'architecture.

En effet, R1 connaît directement le réseau 192.168.1.0/24 ainsi que le réseau 10.0.0.0/30, mais il ne connaît pas encore le réseau 192.168.2.0/24.

Pour résoudre ce problème, je vais devoir ajouter une route statique.

Une route statique est une information que l'on ajoute manuellement dans la table de routage d'un équipement afin de lui indiquer par où envoyer les paquets destinés à un réseau distant.

Sur R1, je saisis donc :

```bash
enable
configure terminal
ip route 192.168.2.0 255.255.255.0 10.0.0.2
end
```

Cette commande indique à R1 que pour atteindre le réseau 192.168.2.0/24, il doit transmettre les paquets au routeur R2, dont l'adresse est 10.0.0.2.


Il faut maintenant effectuer la même opération sur R2 afin qu'il puisse renvoyer les réponses vers le réseau de PC0.

Sur R2 :

```bash
enable
configure terminal
ip route 192.168.1.0 255.255.255.0 10.0.0.1
end
```

Je peux maintenant vérifier les routes présentes dans chaque routeur avec :

```bash
show ip route
```
![Architecture projet](ip_route_r1.png)

Les routes statiques doivent apparaître avec la lettre `S`. 
Ici, la commande a été taper à partir du routeur R1.

### 7. Test de communication entre les deux réseaux

Maintenant que les interfaces sont configurées et que les routes statiques sont présentes sur les deux routeurs, je peux enfin essayer de faire communiquer mes deux ordinateurs.

Je me rends dans le terminal de PC0 et je saisis :

```bash
ping 192.168.2.10
```

Si les configurations sont correctes, PC0 devrait recevoir des réponses provenant de PC1.

Je peux également utiliser :

```bash
tracert 192.168.2.10
```

Cette commande permet d'observer les différents équipements traversés pour atteindre la destination.


---

## 📚 Remarque

Cette activité m'a permis d'aller un peu plus loin dans ma compréhension du fonctionnement des réseaux informatiques.

J'ai notamment pu découvrir que deux ordinateurs appartenant à des réseaux différents ne peuvent pas simplement communiquer parce qu'ils sont physiquement reliés à des équipements réseau.

Il est nécessaire de disposer d'un équipement capable d'assurer le routage et de connaître le chemin à emprunter pour atteindre le réseau distant.

J'ai également pu comprendre plusieurs notions importantes :

- Le rôle d'une passerelle par défaut.
- Le fonctionnement d'une table de routage.
- L'utilité des routes statiques.
- La communication entre plusieurs réseaux IPv4.

Ce TP constitue donc une première approche du routage entre plusieurs réseaux. Par la suite, il serait intéressant de découvrir des méthodes de routage plus avancées, comme notamment le routage dynamique avec des protocoles comme OSPF.

---

## ⭐ Niveau de difficulté : ⭐⭐⭐☆☆
