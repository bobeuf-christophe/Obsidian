---
titre: TP Debian – Utilisateurs et permissions
date: 2026-11-24
tags:
  - linux
  - debian
  - TP
  - permissions
  - utilisateurs
---

# TP Debian : Utilisateurs et permissions

> [!abstract] Objectifs du TP
> - Créer trois utilisateurs : un **administrateur**, un **technicien** et un **utilisateur simple**.
> - Configurer les permissions du dossier partagé `/srv/starfleet_data` pour que **seuls le technicien et l'administrateur** puissent y écrire.
> - **Tester** les accès de chaque utilisateur.

> [!info] Environnement
> - Système : Debian
> - Toutes les commandes sont exécutées en **root** (ou précédées de `sudo`).

## Sommaire

- [[#1. Création des utilisateurs]]
- [[#2. Création du groupe d'écriture]]
- [[#3. Configuration du dossier partagé]]
- [[#4. Tests des accès]]
- [[#5. Bonus : ACL par défaut]]
- [[#Conclusion]]

---

## Tableau récapitulatif des utilisateurs

| Utilisateur | Rôle | Groupe `starfleet` | Groupe `sudo` | Écriture dans `/srv/starfleet_data` |
|---|---|:---:|:---:|:---:|
| `admin` | Administrateur | ✅ | ✅ | ✅ |
| `technicien` | Technicien | ✅ | ❌ | ✅ |
| `utilisateur` | Utilisateur simple | ❌ | ❌ | ❌ |

---

## 1. Création des utilisateurs

On crée les trois comptes avec `adduser`, qui demande un mot de passe et crée le dossier personnel (`/home/<nom>`).

```bash
adduser admin         # administrateur
adduser technicien    # technicien
adduser utilisateur   # utilisateur simple
```

> [!example] 📸 Capture d'écran n°1 : création des utilisateurs
> Montrer l'exécution des trois commandes `adduser`.
>
> ![[capture_01_adduser.png]]

### Droits d'administration pour l'administrateur

On ajoute `admin` au groupe `sudo` pour qu'il puisse administrer le système :

```bash
apt install sudo          # si sudo n'est pas encore installé
usermod -aG sudo admin
```

> [!example] 📸 Capture d'écran n°2 : ajout au groupe sudo
> Montrer la commande `usermod -aG sudo admin`.
>
> ![[capture_02_sudo.png]]

### Vérification

```bash
cat /etc/passwd | grep -E "admin|technicien|utilisateur"
```

> [!example] 📸 Capture d'écran n°3 : vérification des comptes dans /etc/passwd
>
> ![[capture_03_passwd.png]]

---

## 2. Création du groupe d'écriture

On crée un groupe `starfleet` qui contiendra uniquement les utilisateurs autorisés à écrire.

```bash
groupadd starfleet
usermod -aG starfleet admin
usermod -aG starfleet technicien
```

> [!warning] Attention à l'option `-aG`
> Le `-a` (*append*) est indispensable : sans lui, l'utilisateur est **retiré de tous ses autres groupes**.

> [!note]
> `utilisateur` n'est volontairement **pas** ajouté au groupe `starfleet`.

### Vérification

```bash
id admin
id technicien
id utilisateur
getent group starfleet
```

> [!example] 📸 Capture d'écran n°4 : groupes de chaque utilisateur
> Montrer que `admin` et `technicien` appartiennent au groupe `starfleet`, mais pas `utilisateur`.
>
> ![[capture_04_id_groupes.png]]

---

## 3. Configuration du dossier partagé

```bash
mkdir -p /srv/starfleet_data
chown root:starfleet /srv/starfleet_data
chmod 2775 /srv/starfleet_data
```

### Explication des permissions `2775`

| Chiffre | Concerne | Droits | Signification |
|:---:|---|:---:|---|
| `2` | Bit spécial **setgid** | – | Les nouveaux fichiers héritent du groupe `starfleet` |
| `7` | Propriétaire (`root`) | `rwx` | Lecture, écriture, accès |
| `7` | Groupe (`starfleet`) | `rwx` | Lecture, écriture, accès |
| `5` | Autres (`utilisateur`) | `r-x` | Lecture et accès, **pas d'écriture** |

> [!tip] Pourquoi le setgid ?
> Sans setgid, un fichier créé par `technicien` appartiendrait à son groupe personnel `technicien`. Avec le setgid, il appartient au groupe `starfleet`, ce qui facilite le travail en commun.

> [!tip] Variante plus restrictive
> Si l'utilisateur simple ne doit même pas pouvoir **lire** le dossier, utiliser `chmod 2770 /srv/starfleet_data`.

### Rappel : droits sur un répertoire

| Droit | Sur un répertoire |
|:---:|---|
| `r` | Lister le contenu (`ls`) |
| `w` | Créer, renommer ou supprimer des fichiers |
| `x` | Entrer dans le dossier (`cd`) |

### Vérification

```bash
ls -ld /srv/starfleet_data
```

Résultat attendu :

```
drwxrwsr-x 2 root starfleet 4096 24 nov. 15:47 /srv/starfleet_data
```

> [!note]
> Le `s` à la place du `x` du groupe (`rws`) confirme que le **setgid** est actif.

> [!example] 📸 Capture d'écran n°5 : création et permissions du dossier
> Montrer les commandes `mkdir`, `chown`, `chmod` et le résultat de `ls -ld`.
>
> ![[capture_05_dossier_permissions.png]]

---

## 4. Tests des accès

> [!info]
> L'appartenance à un groupe n'est prise en compte qu'à la **prochaine connexion**. Les commandes `su -` ouvrent une nouvelle session, les tests fonctionnent donc immédiatement.

### Test 1 : le technicien (`technicien`)

```bash
su - technicien -c "touch /srv/starfleet_data/test_tech"
```

**Résultat attendu :** ✅ le fichier est créé.

> [!example] 📸 Capture d'écran n°6 : écriture réussie par le technicien
>
> ![[capture_06_test_technicien.png]]

### Test 2 : l'administrateur (`admin`)

```bash
su - admin -c "touch /srv/starfleet_data/test_admin"
```

**Résultat attendu :** ✅ le fichier est créé.

> [!example] 📸 Capture d'écran n°7 : écriture réussie par l'administrateur
>
> ![[capture_07_test_admin.png]]

### Test 3 : l'utilisateur simple (`utilisateur`)

**Écriture :**

```bash
su - utilisateur -c "touch /srv/starfleet_data/test_user"
```

**Résultat attendu :** ❌ `touch: impossible de faire un touch '/srv/starfleet_data/test_user': Permission non accordée`

**Lecture :**

```bash
su - utilisateur -c "ls -l /srv/starfleet_data"
```

**Résultat attendu :** ✅ `utilisateur` peut lister le contenu (avec `2775`).

> [!example] 📸 Capture d'écran n°8 : refus d'écriture et lecture autorisée pour l'utilisateur simple
> Montrer le message « Permission non accordée » puis le `ls` qui fonctionne.
>
> ![[capture_08_test_utilisateur.png]]

### Vérification finale du contenu du dossier

```bash
ls -l /srv/starfleet_data
```

Résultat attendu : seuls `test_tech` et `test_admin` sont présents, avec le groupe `starfleet`.

> [!example] 📸 Capture d'écran n°9 : contenu final du dossier
>
> ![[capture_09_contenu_final.png]]

### Synthèse des tests

| Utilisateur | Lecture | Écriture | Résultat conforme |
|---|:---:|:---:|:---:|
| `admin` (admin) | ✅ | ✅ | ✅ |
| `technicien` (technicien) | ✅ | ✅ | ✅ |
| `utilisateur` (utilisateur) | ✅ | ❌ | ✅ |

---

## Conclusion

- Trois utilisateurs ont été créés avec des rôles distincts.
- Le groupe `starfleet` regroupe les utilisateurs autorisés à écrire (`admin`, `technicien`).
- Le dossier `/srv/starfleet_data` appartient à `root:starfleet` avec les droits `2775` :
  - écriture réservée au groupe `starfleet` ;
  - lecture seule pour les autres utilisateurs ;
  - héritage du groupe grâce au setgid.
- Les tests confirment que le technicien et l'administrateur peuvent écrire, et que l'utilisateur simple ne le peut pas.

---

## Aide-mémoire des commandes

| Commande | Rôle |
|---|---|
| `adduser <nom>` | Créer un utilisateur |
| `groupadd <groupe>` | Créer un groupe |
| `usermod -aG <groupe> <nom>` | Ajouter un utilisateur à un groupe |
| `id <nom>` | Afficher les groupes d'un utilisateur |
| `chown <user>:<groupe> <chemin>` | Changer le propriétaire et le groupe |
| `chmod 2775 <chemin>` | Définir les permissions (avec setgid) |
| `ls -ld <chemin>` | Afficher les permissions d'un dossier |
| `su - <nom> -c "<cmd>"` | Exécuter une commande en tant qu'un autre utilisateur |
| `setfacl` / `getfacl` | Gérer et afficher les ACL |
