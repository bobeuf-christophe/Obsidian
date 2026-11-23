---
tags:
  - TP
  - reseau
  - vmware
date: 2026-11-23
---

# Compte rendu – TP Réseau : communication hôte / machines virtuelles

## 1. Introduction

Ce TP vérifie que le système hôte et ses machines virtuelles peuvent communiquer sur le réseau, dans les deux sens. Pour cela, on utilise la commande `ping`. Elle envoie des paquets ICMP « Echo Request » vers une adresse IP et attend des réponses « Echo Reply ».

**Environnement de travail :**

| Rôle | Système | Outil pour lire l'IP |
| --- | --- | --- |
| Machine hôte | Ubuntu | `ip a` |
| Hyperviseur | VMware | — |
| VM n°1 | Debian 13 | `ip a` |
| VM n°2 | Windows | `ipconfig` |

Dans tout le document, remplace les adresses en `X` par celles relevées sur tes machines.

## 2. Configuration réseau dans VMware

La carte réseau de la VM est en mode **NAT / Bridged (à compléter)**. On le vérifie VM éteinte, dans **VM → Settings → Network Adapter**.

- **NAT** : la VM est dans un réseau privé créé par VMware. L'hôte la joint par son interface virtuelle `vmnet8`.
- **Bridged (pont)** : la VM est directement sur le réseau local, comme un ordinateur de plus branché sur la box.

Les deux modes permettent le ping dans les deux sens. Le mode choisi détermine quelle IP de l'hôte utiliser : celle de `vmnet8` en NAT, celle de la carte réelle (`enp…` ou `wlp…`) en Bridged.

> [!info] Capture 1 – Fenêtre « Network Adapter » de VMware, mode réseau sélectionné visible
> ![[capture-01.png]]

## 3. Partie 1 : communication entre l'hôte et la VM Debian 13

### 3.1 Relevé des adresses IP

Sur la VM Debian, la commande `ip a` affiche les interfaces réseau. L'adresse IPv4 se lit sur la ligne `inet` de l'interface `ens33`. L'interface `lo` (127.0.0.1) est ignorée : c'est la boucle locale.

```bash
ip a
```

Adresse relevée pour Debian : **172.16.134.129**

> [!info] Capture 2 – Résultat de `ip a` sur Debian, IP de `ens33` entourée
> ![[capture-02.png]]

Sur l'hôte Ubuntu, on utilise la même commande. On relève l'IP de `vmnet8` (mode NAT) ou de la carte réelle (mode Bridged).

Adresse relevée pour l'hôte : **172.16.134.1**

> [!info] Capture 3 – Résultat de `ip a` sur Ubuntu, IP de l'hôte entourée
> ![[capture-03.png]]

### 3.2 Ping de l'hôte (Ubuntu) vers la VM (Debian)

Depuis un terminal Ubuntu :

```bash
ping -c 4 192.168.X.X
```

L'option `-c 4` limite l'envoi à 4 paquets. Sans elle, le ping Linux continue jusqu'à `Ctrl + C`.

**Résultat :** 4 paquets transmis, 4 reçus, 0 % de perte. La VM Debian répond bien à l'hôte.

> [!success] Capture 4 – Ping réussi depuis Ubuntu vers Debian
> ![[capture-04.png]]

### 3.3 Ping de la VM (Debian) vers l'hôte (Ubuntu)

Depuis un terminal Debian :

```bash
ping -c 4 172.16.134.1
```

Si la commande est absente sur une installation minimale, on l'installe en root avec `apt install iputils-ping`.

**Résultat :** 4 paquets transmis, 4 reçus, 0 % de perte. L'hôte répond bien à la VM.

> [!success] Capture 5 – Ping réussi depuis Debian vers Ubuntu
> ![[capture-05.png]]

La VM Debian est ensuite arrêtée avec `sudo poweroff`.

## 4. Partie 2 : communication entre l'hôte et la VM Windows

### 4.1 Relevé de l'adresse IP de Windows

Dans l'invite de commandes (`cmd`), la commande `ipconfig` affiche la configuration réseau. On lit la ligne « Adresse IPv4 » de la carte Ethernet.

```cmd
ipconfig
```

Adresse relevée pour Windows : **172.16.134.128**

> [!info] Capture 6 – Résultat de `ipconfig`, ligne « Adresse IPv4 » entourée
> ![[capture-06.png]]

### 4.2 Ping de l'hôte (Ubuntu) vers la VM Windows

Depuis un terminal Ubuntu :

```bash
ping -c 4 172.16.134.128
```

**Premier essai : échec**, avec 100 % de paquets perdus. Le pare-feu Windows Defender bloque par défaut les requêtes ICMP entrantes. La VM est donc joignable, mais elle refuse de répondre au ping.

> [!failure] Capture 7 – Ping en échec depuis Ubuntu (100 % packet loss)
> ![[capture-07.png]]

**Solution :** on autorise les requêtes d'écho ICMPv4 dans le pare-feu Windows, par l'une de ces deux méthodes.

1. **Interface graphique** : Pare-feu Windows Defender avec fonctions avancées de sécurité → Règles de trafic entrant → « Partage de fichiers et d'imprimantes (Demande d'écho - Trafic entrant ICMPv4) » → clic droit → Activer la règle.
2. **Ligne de commande** (`cmd` en administrateur) :

```cmd
netsh advfirewall firewall add rule name="Autoriser Ping" protocol=icmpv4:8,any dir=in action=allow
```

Dans cette commande, `icmpv4:8` désigne le type ICMP 8 (Echo Request), et `dir=in` vise le trafic entrant.

> [!info] Capture 8 – Règle ICMPv4 activée dans le pare-feu, ou commande `netsh` avec le message « Ok. »
> ![[capture-08.png]]

**Second essai : réussite.** 4 paquets transmis, 4 reçus, 0 % de perte.

> [!success] Capture 9 – Ping réussi depuis Ubuntu vers Windows
> ![[capture-09.png]]

### 4.3 Ping de la VM Windows vers l'hôte (Ubuntu)

Depuis l'invite de commandes Windows :

```cmd
ping 172.16.134.1
```

Sous Windows, le ping envoie 4 paquets par défaut puis s'arrête.

**Résultat :** « Paquets : envoyés = 4, reçus = 4, perdus = 0 ». Aucune configuration n'est nécessaire de ce côté : le pare-feu d'Ubuntu (`ufw`) est inactif par défaut.

> [!success] Capture 10 – Ping réussi depuis Windows vers Ubuntu
> ![[capture-10.png]]

## 5. Récapitulatif des résultats

| Source | Destination | Commande | Résultat | Capture |
| --- | --- | --- | --- | --- |
| Ubuntu (hôte) | Debian (VM) | `ping -c 4 <IP Debian>` | Réussi, 0 % de perte | 4 |
| Debian (VM) | Ubuntu (hôte) | `ping -c 4 <IP hôte>` | Réussi, 0 % de perte | 5 |
| Ubuntu (hôte) | Windows (VM) | `ping -c 4 <IP Windows>` | Échec (pare-feu), puis réussi après la règle ICMP | 7, 8, 9 |
| Windows (VM) | Ubuntu (hôte) | `ping <IP hôte>` | Réussi, 0 % de perte | 10 |

## 6. Conclusion

L'hôte Ubuntu et les deux machines virtuelles communiquent dans les deux sens. Le seul obstacle venait du pare-feu Windows : il bloque par défaut les pings entrants, et une règle ICMPv4 a suffi à les autoriser.

Ce TP montre aussi qu'un ping qui échoue ne prouve pas que la machine est injoignable. Un pare-feu peut simplement refuser de répondre.
