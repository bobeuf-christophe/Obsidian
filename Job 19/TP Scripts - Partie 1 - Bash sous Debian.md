# TP Scripts – Partie 1 : script Bash sous Debian

## Ce qu'on va faire

On va écrire un petit **script** qui :

1. affiche la **date** ;
2. affiche l'**espace disque libre** ;
3. affiche l'**adresse IP** de la machine ;
4. **enregistre** tout ça dans un fichier, qu'on appelle un **journal**.

---

## C'est quoi, un script ?

Un script, c'est un **fichier texte qui contient une liste de commandes**.
Au lieu de taper les commandes une par une dans le terminal, on les écrit une fois dans le fichier. Ensuite, on lance le fichier, et l'ordinateur exécute toutes les commandes **dans l'ordre, d'un seul coup**.

**Bash** est le « langage » du terminal sous Linux. Un script Bash finit en général par **`.sh`**.

---

## Étape 1 – Tester les commandes une par une

Avant d'écrire le script, on essaie chaque commande dans le terminal de Debian pour voir ce qu'elle fait.

| Commande | Ce qu'elle fait | Exemple de résultat |
| --- | --- | --- |
| `date` | Affiche la date et l'heure | `jeu. 26 nov. 2026 08:40:12 CET` |
| `df -h /` | Affiche l'espace du disque principal | `Taille 20G  Utilisé 5G  Dispo 14G` |
| `hostname -I` | Affiche l'adresse IP de la machine | `172.16.134.134 172.16.249.128` |

> [!tip] Bon à savoir
> - Dans `df -h /`, le **`-h`** veut dire *human* : les tailles sont écrites en Go, faciles à lire. Le **`/`** veut dire « le disque principal ».
> - La colonne qui nous intéresse est **`Dispo`** (ou `Avail` en anglais) : c'est l'espace **libre**.
> - `hostname -I` affiche **toutes** les adresses IP. Notre Debian en a deux : une pour le réseau NAT, une pour le réseau host-only.

---

## Étape 2 – Créer le fichier du script

On ouvre l'éditeur de texte **nano** pour créer le fichier `infos.sh` dans notre dossier personnel :

```bash
nano ~/infos.sh
```

> [!note] Le signe `~`
> `~` veut dire « mon dossier personnel », par exemple `/home/chris`.

---

## Étape 3 – Écrire le script

On recopie ce texte dans nano :

```bash
#!/bin/bash
# infos.sh : affiche la date, l'espace disque libre et l'adresse IP
# et les enregistre dans un fichier journal.

JOURNAL="$HOME/journal.txt"

echo "===== Rapport =====" | tee -a "$JOURNAL"
echo "Date : $(date)" | tee -a "$JOURNAL"
echo "Espace disque :" | tee -a "$JOURNAL"
df -h / | tee -a "$JOURNAL"
echo "Adresse IP : $(hostname -I)" | tee -a "$JOURNAL"
echo "" | tee -a "$JOURNAL"

echo "Les informations sont enregistrees dans $JOURNAL"
```

Pour **enregistrer** et **quitter** nano :

1. `Ctrl + O`, puis `Entrée` : enregistrer ;
2. `Ctrl + X` : quitter.

---

## Étape 4 – Comprendre le script, ligne par ligne

### La première ligne

```bash
#!/bin/bash
```

Elle dit à Linux : « ce fichier doit être lu par **Bash** ». Elle se met **toujours tout en haut**.

### Les commentaires

```bash
# infos.sh : affiche la date...
```

Une ligne qui commence par **`#`** est un **commentaire**. L'ordinateur l'ignore. Elle sert seulement à expliquer le script aux humains.

### La variable

```bash
JOURNAL="$HOME/journal.txt"
```

On crée une **variable** appelée `JOURNAL`. Une variable, c'est comme une **boîte avec une étiquette** : on range une valeur dedans pour la réutiliser plus tard.
Ici, la boîte contient le chemin du fichier journal : `/home/chris/journal.txt`.

> [!warning] Attention
> Pas d'espace autour du `=` : `JOURNAL="..."`, et pas `JOURNAL = "..."`.

Pour **utiliser** la variable, on met un **`$`** devant : `$JOURNAL`.

### Afficher du texte

```bash
echo "===== Rapport ====="
```

**`echo`** affiche simplement le texte entre guillemets.

### Mettre le résultat d'une commande dans une phrase

```bash
echo "Date : $(date)"
```

**`$( ... )`** veut dire : « lance la commande qui est entre les parenthèses, et mets son résultat ici ».
Résultat affiché : `Date : jeu. 26 nov. 2026 08:40:12 CET`.

### Afficher ET enregistrer en même temps

```bash
| tee -a "$JOURNAL"
```

- Le **`|`** (le *pipe*, `AltGr + 6`) envoie le résultat de la commande de gauche à la commande de droite.
- **`tee`** fait deux choses à la fois : il **affiche** le texte à l'écran **et** l'**écrit** dans le fichier.
- **`-a`** veut dire *append*, « ajouter à la fin ». Le fichier n'est **jamais effacé** : chaque nouveau rapport s'ajoute sous l'ancien.

> [!tip] Pour s'en souvenir
> `tee` vient de la lettre **T** : comme un tuyau en forme de T, le texte part dans deux directions, vers l'écran et vers le fichier.

### La ligne vide

```bash
echo "" | tee -a "$JOURNAL"
```

Elle ajoute une **ligne vide** pour séparer les rapports dans le journal.

---

## Étape 5 – Rendre le script exécutable

Par sécurité, Linux ne laisse pas lancer un fichier tant qu'on ne lui a pas donné la **permission d'exécution**.

```bash
chmod +x ~/infos.sh
```

- **`chmod`** : changer les permissions d'un fichier ;
- **`+x`** : ajouter (`+`) le droit d'**exécuter** (`x`).

---

## Étape 6 – Lancer le script

```bash
~/infos.sh
```

**Résultat attendu à l'écran :**

```
===== Rapport =====
Date : jeu. 26 nov. 2026 08:45:03 CET
Espace disque :
Sys. de fichiers Taille Utilisé Dispo Uti% Monté sur
/dev/sda1           20G    5,2G   14G  28% /
Adresse IP : 172.16.134.134 172.16.249.128
Les informations sont enregistrees dans /home/chris/journal.txt
```

Les chiffres de la date et du disque seront différents chez toi : c'est normal.

---

## Étape 7 – Prouver que le script fonctionne

### Test 1 : le journal existe et contient le rapport

```bash
cat ~/journal.txt
```

**`cat`** affiche le contenu d'un fichier. On doit retrouver exactement le rapport affiché à l'étape 6.

### Test 2 : le journal garde l'historique

On relance le script une **deuxième fois**, puis on regarde le journal :

```bash
~/infos.sh
cat ~/journal.txt
```

On doit voir **deux rapports** l'un sous l'autre, avec **deux heures différentes**.
C'est la preuve que **`-a`** fonctionne : le script **ajoute** au journal sans effacer l'ancien contenu.

---

## Si ça ne marche pas

| Message d'erreur | Pourquoi | Solution |
| --- | --- | --- |
| `Permission non accordée` | Le script n'est pas exécutable | `chmod +x ~/infos.sh` |
| `commande introuvable` | Faute de frappe dans le nom | Vérifier l'orthographe : `infos.sh` |
| `JOURNAL : commande introuvable` | Espaces autour du `=` | Écrire `JOURNAL="..."` collé |
| Le journal ne garde qu'un rapport | `-a` oublié après `tee` | Écrire `tee -a` |

---

## Pour aller plus loin (facultatif)

Linux peut lancer le script **tout seul**, à heure fixe, grâce à **cron**, le « réveil » de Linux :

```bash
crontab -e
```

Ajouter cette ligne tout en bas, en remplaçant `chris` par ton nom d'utilisateur :

```
0 * * * * /home/chris/infos.sh
```

Le script se lance alors **toutes les heures**, à la minute 0.

---

## Ce qu'il faut retenir

- Un **script** = une liste de commandes dans un fichier.
- **`#!/bin/bash`** en première ligne, **`#`** pour les commentaires.
- Une **variable** se crée avec `NOM="valeur"` et s'utilise avec `$NOM`.
- **`$(commande)`** insère le résultat d'une commande dans du texte.
- **`tee -a`** affiche à l'écran **et** ajoute à la fin d'un fichier.
- **`chmod +x`** rend le script exécutable.
