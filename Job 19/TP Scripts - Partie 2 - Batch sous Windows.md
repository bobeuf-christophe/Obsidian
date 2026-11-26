# TP Scripts – Partie 2 : script Batch sous Windows

## Ce qu'on va faire

On va écrire un petit **script** qui :

1. récupère la **date du jour** ;
2. crée un **dossier** qui porte cette date comme nom, par exemple `2026-11-26` ;
3. **copie** un fichier texte dans ce dossier.

---

## C'est quoi, un script Batch ?

Comme sous Linux, un script est un **fichier texte qui contient une liste de commandes**.
Sous Windows, ce sont des commandes de l'**invite de commandes** (`cmd`). On appelle ce genre de script un script **Batch**, et le fichier finit par **`.bat`**.

Quand on **double-clique** sur un fichier `.bat`, Windows exécute toutes les commandes, dans l'ordre.

---

## Étape 1 – Tester les commandes une par une

On ouvre l'invite de commandes : touche **Windows**, on tape **`cmd`**, puis **Entrée**.

| Commande | Ce qu'elle fait | Exemple |
| --- | --- | --- |
| `echo %date%` | Affiche la date du jour | `26/11/2026` |
| `mkdir C:\Test` | Crée un dossier | Le dossier `C:\Test` apparaît |
| `copy fichier.txt C:\Test` | Copie un fichier dans un dossier | `1 fichier(s) copié(s).` |

> [!warning] Le problème de la date
> La date s'écrit `26/11/2026`, mais **Windows interdit le `/` dans un nom de dossier**.
> On va donc **découper** la date et la **remettre dans l'ordre** : `2026-11-26`.

---

## Étape 2 – Comprendre le découpage de la date

On peut prendre **un morceau** du texte `%date%` avec cette écriture :

```
%date:~POSITION,LONGUEUR%
```

- **POSITION** : où on commence (on compte **à partir de 0**) ;
- **LONGUEUR** : combien de caractères on prend.

Les positions dans `26/11/2026` :

| Caractère | 2 | 6 | / | 1 | 1 | / | 2 | 0 | 2 | 6 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **Position** | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |

Donc :

| Morceau | Écriture | Résultat |
| --- | --- | --- |
| L'année | `%date:~6,4%` | `2026` (4 caractères à partir de la position 6) |
| Le mois | `%date:~3,2%` | `11` (2 caractères à partir de la position 3) |
| Le jour | `%date:~0,2%` | `26` (2 caractères à partir de la position 0) |

On peut essayer dans `cmd` :

```cmd
echo %date:~6,4%-%date:~3,2%-%date:~0,2%
```

Résultat : **`2026-11-26`**

> [!tip] Pourquoi l'année en premier ?
> Avec le format **année-mois-jour**, les dossiers se rangent **tout seuls dans l'ordre chronologique** dans l'Explorateur.

---

## Étape 3 – Créer le fichier du script

1. Ouvrir le **Bloc-notes**.
2. Recopier le script de l'étape 4.
3. **Fichier → Enregistrer sous…**
4. Choisir **Type : Tous les fichiers** (très important).
5. Nom du fichier : **`dossier_du_jour.bat`**.
6. L'enregistrer sur le **Bureau**.

> [!warning] Piège classique
> Si on laisse le type « Documents texte (*.txt) », Windows enregistre `dossier_du_jour.bat.txt`, et le script ne se lance pas.

---

## Étape 4 – Le script

```bat
@echo off
REM dossier_du_jour.bat : cree un dossier avec la date du jour
REM et y copie un fichier texte.

REM 1. Fabriquer la date du jour au format AAAA-MM-JJ
set jour=%date:~6,4%-%date:~3,2%-%date:~0,2%

REM 2. Le dossier de travail
set dossier=C:\TP_Script
if not exist "%dossier%" mkdir "%dossier%"

REM 3. Creer le fichier texte s'il n'existe pas encore
if not exist "%dossier%\notes.txt" echo Ceci est mon fichier texte de test > "%dossier%\notes.txt"

REM 4. Creer le dossier du jour
if not exist "%dossier%\%jour%" mkdir "%dossier%\%jour%"

REM 5. Copier le fichier texte dans le dossier du jour
copy "%dossier%\notes.txt" "%dossier%\%jour%\"

echo.
echo Termine ! Le fichier est copie dans %dossier%\%jour%
pause
```

> [!note] Pourquoi pas d'accents ?
> L'invite de commandes affiche mal les accents (`é` devient `Ú`). Dans les scripts Batch, on les évite.

---

## Étape 5 – Comprendre le script, ligne par ligne

### `@echo off`

Sans cette ligne, Windows **affiche chaque commande** avant de l'exécuter, ce qui fait beaucoup de texte inutile. Avec `@echo off`, on ne voit **que les résultats**.

### Les commentaires : `REM`

```bat
REM 1. Fabriquer la date du jour
```

**`REM`** (pour *remark*, « remarque ») indique un **commentaire**. Windows l'ignore. Il sert à expliquer le script. C'est l'équivalent du `#` en Bash.

### Les variables : `set`

```bat
set jour=%date:~6,4%-%date:~3,2%-%date:~0,2%
set dossier=C:\TP_Script
```

**`set`** crée une **variable**, une boîte avec une étiquette qui contient une valeur.

- La boîte `jour` contient `2026-11-26`.
- La boîte `dossier` contient `C:\TP_Script`.

Pour **utiliser** une variable, on l'entoure de **`%`** : `%jour%`, `%dossier%`.

### La condition : `if not exist`

```bat
if not exist "%dossier%" mkdir "%dossier%"
```

Se lit comme une phrase : « **si** le dossier **n'existe pas**, **alors** crée-le ».
Ça évite une erreur quand on lance le script une deuxième fois : le dossier existe déjà, donc on ne le recrée pas.

### Créer un dossier : `mkdir`

**`mkdir`** (*make directory*) crée un dossier.

### Créer le fichier texte

```bat
echo Ceci est mon fichier texte de test > "%dossier%\notes.txt"
```

- `echo` écrit le texte ;
- le **`>`** envoie ce texte **dans un fichier** au lieu de l'afficher à l'écran.

On obtient le fichier `notes.txt`, avec cette phrase dedans.

### Copier : `copy`

```bat
copy "%dossier%\notes.txt" "%dossier%\%jour%\"
```

**`copy`** copie un fichier : `copy` **d'où** **vers où**.
Ici, on copie `C:\TP_Script\notes.txt` dans `C:\TP_Script\2026-11-26\`.

### Les guillemets `" "`

On met les chemins entre guillemets pour éviter les problèmes si un nom contient des **espaces**. C'est une bonne habitude.

### `echo.` et `pause`

- **`echo.`** affiche une **ligne vide**, pour aérer.
- **`pause`** affiche « Appuyez sur une touche pour continuer… ». Sans cette ligne, la fenêtre se **fermerait tout de suite** et on n'aurait pas le temps de lire le résultat.

---

## Étape 6 – Lancer le script

**Double-cliquer** sur `dossier_du_jour.bat`, sur le Bureau.

**Résultat attendu :**

```
        1 fichier(s) copié(s).

Termine ! Le fichier est copie dans C:\TP_Script\2026-11-26
Appuyez sur une touche pour continuer...
```

---

## Étape 7 – Prouver que le script fonctionne

### Test 1 : dans l'Explorateur de fichiers

Ouvrir **`C:\TP_Script`**. On doit voir :

- le fichier **`notes.txt`** ;
- un dossier **`2026-11-26`** (la date du jour), et dedans une **copie de `notes.txt`**.

### Test 2 : avec une commande

Dans `cmd` :

```cmd
dir C:\TP_Script
dir C:\TP_Script\%date:~6,4%-%date:~3,2%-%date:~0,2%
```

**`dir`** affiche le contenu d'un dossier. La deuxième commande doit montrer **`notes.txt`** dans le dossier du jour.

### Test 3 : relancer le script

On double-clique une **deuxième fois** sur le script.
Il ne doit y avoir **aucune erreur** : le dossier existe déjà, donc il n'est pas recréé, et le fichier est simplement recopié.

Si on relance le script **un autre jour**, un **nouveau dossier** avec la nouvelle date apparaît.

---

## Si ça ne marche pas

| Problème | Pourquoi | Solution |
| --- | --- | --- |
| Le double-clic ouvre le Bloc-notes | Le fichier s'appelle `.bat.txt` | Réenregistrer avec **Type : Tous les fichiers** |
| La fenêtre se ferme tout de suite | `pause` oubliée | Ajouter `pause` à la fin |
| Dossier au nom bizarre (`1/26-…`) | Windows est en anglais (date `11/26/2026`) | Écrire `set jour=%date:~6,4%-%date:~0,2%-%date:~3,2%` |
| `Accès refusé` | Pas le droit d'écrire dans `C:\` | Remplacer `C:\TP_Script` par `%USERPROFILE%\TP_Script` |

---

## Bash et Batch : les mêmes idées

| Idée | Bash (Debian) | Batch (Windows) |
| --- | --- | --- |
| Extension du fichier | `.sh` | `.bat` |
| Commentaire | `#` | `REM` |
| Créer une variable | `NOM="valeur"` | `set NOM=valeur` |
| Utiliser une variable | `$NOM` | `%NOM%` |
| Afficher du texte | `echo` | `echo` |
| Écrire dans un fichier | `>` (ou `tee`) | `>` |
| Créer un dossier | `mkdir` | `mkdir` |
| Lancer le script | `./infos.sh` (après `chmod +x`) | Double-clic |

---

## Ce qu'il faut retenir

- Un script **Batch** = une liste de commandes Windows dans un fichier **`.bat`**.
- **`@echo off`** en première ligne, **`REM`** pour les commentaires.
- Une **variable** se crée avec `set nom=valeur` et s'utilise avec `%nom%`.
- **`%date:~6,4%`** découpe un morceau de la date.
- **`if not exist`** évite les erreurs quand le dossier existe déjà.
- **`pause`** garde la fenêtre ouverte pour lire le résultat.
