# LAB 08 - Filtrage du réseau avec les ACL

## 🎯 Objectif du TP

L'objectif de ce TP est de découvrir et de mettre en pratique les **Access Control Lists (ACL)**.
Pour ce TP dont les exercices ont été inspiré par certains présents sur Internet, je me suis aidé de deux ressources que je trouve très intéressantes.
La première est un un pdf proposé par Cisco qui nous indique le format attendu pour chaque commandes.
La seconde ressource est un diaporama de l'université de Reims (Champagne-Ardennes) dans lequel les commandes sont décortiquées et détaillées.

Avant de commencer: Les ACL, c'est quoi ?

Les ACL permettent de contrôler le trafic réseau en autorisant ou en bloquant certaines communications selon différents critères : adresses IP source, IP destination, protocoles utilisés ou encore numéros de ports.

Afin de ne pas perdre de temps et de me lancer directement sur le sujet j'ai décidais que ce laboratoire reprendrai intégralement la topologie et la configuration du LAB07. Pour ce faire, le fichier en .pkt est disponible dans le repertoire du lab-007 et il n'est donc pas nécessaire de reconstruire le réseau ni de reconfigurer le routage OSPF.

L'objectif est de sécuriser progressivement les communications entre les différents réseaux locaux en mettant en place des règles de filtrage.

## 🖥️ Topologie réseau

Le laboratoire reprend l'infrastructure déjà réalisé :

- 3 routeurs Cisco 2911 (R1, R2 et R3).
- 3 switches Cisco 2960.
- 3 ordinateurs fixes(PC0, PC1 et PC2).
- 3 réseaux locaux distincts.
- 3 liaisons inter-routeurs formant une topologie triangulaire.

Le routage dynamique OSPF (Area 0) est conservé, ainsi que les coûts configurés lors du précédent laboratoire.

**Aucune modification de la topologie physique n'est nécessaire pour commencer ce TP.**

## 📋 Plan d'adressage IP

### Réseaux locaux

| Équipement | Interface | Adresse IP | Masque |
|---|---|---|---|
| R1 | G0/0 | 192.168.1.1 | 255.255.255.0 |
| PC0 | FastEthernet0 | 192.168.1.10 | 255.255.255.0 |
| R2 | G0/0 | 192.168.2.1 | 255.255.255.0 |
| PC1 | FastEthernet0 | 192.168.2.10 | 255.255.255.0 |
| R3 | G0/0 | 192.168.3.1 | 255.255.255.0 |
| PC2 | FastEthernet0 | 192.168.3.10 | 255.255.255.0 |

### Liaisons inter-routeurs

| Liaison | Interface | Adresse IP | Masque |
|---|---|---|---|
| R1 - R2 | R1 G0/1 | 10.0.0.1 | 255.255.255.252 |
| R1 - R2 | R2 G0/1 | 10.0.0.2 | 255.255.255.252 |
| R2 - R3 | R2 G0/2 | 10.0.0.5 | 255.255.255.252 |
| R2 - R3 | R3 G0/1 | 10.0.0.6 | 255.255.255.252 |
| R1 - R3 | R1 G0/2 | 10.0.0.9 | 255.255.255.252 |
| R1 - R3 | R3 G0/2 | 10.0.0.10 | 255.255.255.252 |

### Passerelles par défaut

| PC | Passerelle |
|---|---|
| PC0 | 192.168.1.1 |
| PC1 | 192.168.2.1 |
| PC2 | 192.168.3.1 |


## 📚 Rappels théoriques (d'après le site [fortinet](https://www.fortinet.com/fr/resources/cyberglossary/network-access-control-list))

### 1. Qu'est-ce qu'une ACL ?

Une Access Control List (ACL) est une liste de règles permettant de filtrer les paquets qui traversent un équipement réseau.

Chaque règle définit une action :

- **Permit** : autoriser le trafic correspondant à la règle.
- **Deny** : bloquer le trafic correspondant à la règle.

Les ACL sont notamment utilisées pour :
- Restreindre les communications entre différents réseaux.
- Limiter l'accès à certains équipements.
- Autoriser ou bloquer certains protocoles.
- Filtrer les communications selon les ports utilisés.
- Renforcer la sécurité d'une infrastructure réseau.

### 2. Les ACL standard

Les ACL standard filtrent les paquets uniquement selon leur adresse IP source.

Elles permettent notamment de bloquer ou d'autoriser les communications provenant d'un réseau ou d'un équipement particulier.

Elles utilisent généralement les numéros compris entre 1 et 99.

Exemple :

```cisco
access-list 10 deny 192.168.2.0 0.0.0.255
access-list 10 permit any
```

Cette ACL bloque le trafic provenant du réseau 192.168.2.0/24 et autorise les autres sources.

### 3. Les ACL étendues

Les ACL étendues permettent un filtrage plus précis.

Elles peuvent prendre en compte :
- L'adresse IP source.
- L'adresse IP destination.
- Le protocole utilisé (IP, TCP, UDP, ICMP...).
- Les ports source et destination.

Elles utilisent généralement les numéros compris entre 100 et 199.

Exemple :

```cisco
access-list 100 deny icmp any any
access-list 100 permit ip any any
```

Cette ACL bloque les communications ICMP et autorise les autres protocoles IP.

### 4. Les masques génériques (Wildcard Mask ou joker en francais🎭)

Les ACL Cisco utilisent des masques génériques pour identifier les plages d'adresses IP.

Ils fonctionnent à l'inverse des masques de sous-réseau.

| Préfixe | Masque de sous-réseau | Wildcard Mask |
|---|---|---|
| /24 | 255.255.255.0 | 0.0.0.255 |
| /30 | 255.255.255.252 | 0.0.0.3 |
| /32 | 255.255.255.255 | 0.0.0.0 |

Par exemple :

```cisco
192.168.1.0 0.0.0.255
```

Cette expression correspond à l'ensemble des adresses du réseau 192.168.1.0/24.

### 5. Sens d'application des ACL

Une ACL peut être appliquée dans deux directions :

- **Inbound (in)** : filtre les paquets lorsqu'ils entrent sur une interface du routeur.
- **Outbound (out)** : filtre les paquets lorsqu'ils quittent une interface du routeur.

Exemple :

```cisco
interface gigabitEthernet0/0
ip access-group 100 in
```

Cette commande applique l'ACL 100 aux paquets entrant par l'interface G0/0.

### 6. Ordre des règles et refus implicite

Les règles d'une ACL sont examinées dans leur ordre d'apparition.

Le routeur applique la première règle qui correspond au paquet.

À la fin de chaque ACL, il existe un refus implicite :

```cisco
deny ip any any
```

Cela signifie que tout paquet ne correspondant à aucune règle explicite est automatiquement bloqué.

Il est donc important de prévoir les règles d'autorisation nécessaires.

---

# 🧪 Exercices pratiques

## Exercice 1 - Vérification du réseau existant

Avant de commencer, j'ai vérifiais que le réseau du LAB07 fonctionnais correctement.

Sur chaque routeur, j'ai consulter la table de routage :

```cisco
show ip route
show ip ospf neighbor
```

Puis sur les ordinateurs, j'effectuais des tests de connectivité grace au protocole ICMP :

Depuis PC0 :

```text
ping 192.168.2.10
ping 192.168.3.10
```

Depuis PC1 :

```text
ping 192.168.1.10
ping 192.168.3.10
```

Depuis PC2 :

```text
ping 192.168.1.10
ping 192.168.2.10
```

**Objectif :** vérifier que les trois réseaux communiquent correctement avant l'ajout des règles de filtrage.

## Exercice 2 - Mise en place d'une ACL standard

**Situation proposé :**

Le réseau informatique souhaite empêcher les machines du réseau 192.168.2.0/24 d'accéder aux autres réseaux locaux.

Les autres réseaux doivent conserver leur fonctionnement normal.

**Travail demandé :**

1. Créer une ACL standard sur R2.
2. Bloquer les communications provenant du réseau 192.168.2.0/24.
3. Autoriser les autres sources.
4. Appliquer l'ACL sur l'interface G0/0 de R2, en entrée.

**Etape de réalisation :**

```cisco
enable
configure terminal

access-list 10 deny 192.168.2.0 0.0.0.255
access-list 10 permit any

interface gigabitEthernet0/0
ip access-group 10 in

end
```

**Tests effectué :**

Depuis PC1 :

```text
ping 192.168.1.10
ping 192.168.3.10
```

Depuis PC0 :

```text
ping 192.168.3.10
```

**Nettoyage :**

```cisco
configure terminal

interface gigabitEthernet0/0
no ip access-group 10 in

exit
no access-list 10

end
```

## Exercice 3 - Mise en place d'une ACL étendue

**Situation :**

L'entreprise souhaite maintenant interdire les communications entre le réseau 192.168.2.0/24 et le réseau 192.168.3.0/24.

Cependant, les communications entre les autres réseaux doivent rester autorisées.

**Travail demandé :**

1. Créer une ACL étendue sur R3.
2. Bloquer uniquement le trafic provenant de 192.168.2.0/24 à destination de 192.168.3.0/24.
3. Autoriser les autres communications.
4. Appliquer l'ACL sur l'interface G0/0 de R3, en sortie.

**Etape de réalisation :**

```cisco
enable
configure terminal

access-list 100 deny ip 192.168.2.0 0.0.0.255 192.168.3.0 0.0.0.255
access-list 100 permit ip any any

interface gigabitEthernet0/0
ip access-group 100 out

end
```

**Tests à effectuer :**

Depuis PC1 :

```text
ping 192.168.3.10
```

Depuis PC0 :

```text
ping 192.168.3.10
```

**Nettoyage :**

```cisco
configure terminal

interface gigabitEthernet0/0
no ip access-group 100 out

exit
no access-list 100

end
```

## Exercice 4 - Filtrage selon le protocole ICMP

**Situation :**

L'entreprise souhaite empêcher les machines du réseau 192.168.1.0/24 d'envoyer des requêtes ICMP vers le réseau 192.168.3.0/24.

Les autres communications doivent rester autorisées.

**Travail demandé :**

1. Créer une ACL étendue.
2. Bloquer les paquets ICMP entre les deux réseaux dans le sens indiqué.
3. Autoriser les autres communications IP.
4. Appliquer l'ACL sur R3 G0/0 en sortie.

**Etape de réalisation :**

```cisco
enable
configure terminal

access-list 101 deny icmp 192.168.1.0 0.0.0.255 192.168.3.0 0.0.0.255
access-list 101 permit ip any any

interface gigabitEthernet0/0
ip access-group 101 out

end
```

**Tests à effectuer :**

Depuis PC0 :

```text
ping 192.168.3.10
```
![Schéma ICMP](schema_blocage_icmp.png)
Le schéma ci-dessus nous montre à quel endroit eu lieu un blocage lors du protocole ICMP.

**Nettoyage :**

```cisco
configure terminal

interface gigabitEthernet0/0
no ip access-group 101 out

exit
no access-list 101

end
```

## Exercice 5 - Filtrage selon les ports TCP

**Objectif :**

Découvrir comment autoriser ou bloquer des communications en fonction des ports TCP utilisés.

Pour cet exercice, ajouter facultativement un équipement Server-PT au réseau local de R3.

Configuration du serveur :

| Paramètre | Valeur |
|---|---|
| Adresse IP | 192.168.3.100 |
| Masque | 255.255.255.0 |
| Passerelle | 192.168.3.1 |

Activer les services HTTP et HTTPS dans l'onglet Services du serveur.

**Situation :**

L'entreprise souhaite autoriser les machines du réseau 192.168.1.0/24 à accéder au serveur Web uniquement via HTTP et HTTPS.

Les autres communications provenant de ce réseau vers ce serveur doivent être bloquées.

**Etapes de réalisation :**

```cisco
enable
configure terminal

access-list 102 permit tcp 192.168.1.0 0.0.0.255 host 192.168.3.100 eq 80
access-list 102 permit tcp 192.168.1.0 0.0.0.255 host 192.168.3.100 eq 443
access-list 102 deny ip 192.168.1.0 0.0.0.255 host 192.168.3.100
access-list 102 permit ip any any

interface gigabitEthernet0/0
ip access-group 102 out

end
```

**Tests à effectuer :**

Depuis PC0, ouvrir le navigateur Web et accéder à :

```text
http://192.168.3.100
https://192.168.3.100
```

Vérifier que les services Web sont accessibles.

Effectuer ensuite des tests complémentaires pour observer le comportement des autres protocoles.
**Remarque :** cet exercice utilise un serveur supplémentaire facultatif. Il ne nécessite aucune modification de la topologie existante entre les trois routeurs.

---

# 🔍 Vérification et commandes utiles

Les commandes suivantes permettent de contrôler la configuration et le fonctionnement des ACL.

| Commande | Utilité |
|---|---|
| `show access-lists` | Afficher les ACL configurées |
| `show ip access-lists` | Afficher les ACL IP |
| `show ip interface g0/0` | Vérifier les ACL appliquées à une interface |
| `show running-config` | Afficher la configuration active |
| `show ip route` | Consulter la table de routage |
| `show ip ospf neighbor` | Vérifier les voisins OSPF |

Les compteurs affichés par `show access-lists` permettent notamment d'observer le nombre de paquets ayant correspondu à chaque règle.

# 📖 Notions théoriques intéressantes à retenir

À l'issue de ce laboratoire, les notions suivantes doivent être comprises :

- Différence entre ACL standard et ACL étendue.
- Fonctionnement des règles Permit et Deny.
- Utilisation des Wildcard Masks.
- Ordre de traitement des règles.
- Principe du refus implicite.
- Différence entre les directions Inbound et Outbound.
- Filtrage selon les adresses IP source et destination.
- Filtrage selon les protocoles ICMP, TCP et UDP.
- Filtrage selon les ports TCP.
- Interaction entre les ACL et le routage dynamique OSPF.
---

## 📚 Remarque

Ce TP m'a vraiment plu et permet de découvrir comment filtrer un réseau de manière optimal. 

⭐ Niveau de difficulté : ⭐⭐⭐☆☆
