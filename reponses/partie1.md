## Questions sur les chemins

### 1-a. Ce que chaque `pwd` fait
`pwd` : /home/lisa/dev/revision-env-dev-lisa
`pwd` : /home/lisa/dev/revision-env-dev-lisa/projet/docs
`pwd` : /home/lisa/dev/revision-env-dev-lisa/projet
`pwd` : /home/lisa/dev

### 1-b. Que fait `cd ..` ?

`cd ..` fait remonter d'un niveau, vers le dossier parent (celui qui contient le dossier actuel).
`..` veut dire « le dossier au-dessus ».

Exemple : si je suis dans `/home/lisa/projet/docs`, après `cd ..` je suis dans `/home/lisa/projet`.

### 2. Où êtes-vous après `cd ../..` ? Pourquoi ?

`cd ../..` fait remonter de deux niveaux : le premier `..` mène au dossier parent, le second au parent du parent.

Exemple : si je suis dans `/home/lisa/projet/docs`, après `cd ../..` je suis dans `/home/lisa`, mon dossier personnel (`~`).
Pourquoi : `docs` → `projet` (1er `..`) → `lisa` (2e `..`).

### 3. Chemin absolu et chemin relatif vers `projet/docs`

- Chemin absolu : `/home/lisa/projet/docs` (ou `~/projet/docs`)
- Chemin relatif, depuis mon dossier personnel `/home/lisa` : `projet/docs`
  (depuis `/home/lisa/projet`, ce serait simplement `docs`)

Comment reconnaître un chemin absolu au premier coup d'œil :
il commence par `/`, la racine du système (ou par `~`, qui remplace `/home/lisa`).
Il part toujours du même point de départ et marche depuis n'importe quel dossier.

Un chemin relatif ne commence pas par `/`. Il part du dossier où l'on se trouve,
donc son résultat dépend de l'endroit où l'on est.

### 4. Ce qui se passe quand LS est utiliser

`LS` : command not found
`pwd` : /home/lisa/dev/revision-env-dev-lisa

### 5. Tableau des commandes

| Commande | Ce qu'elle fait |
| -------- | --------------- |
| `pwd`    | Affiche le chemin du dossier où je me trouve (print working directory) |
| `ls`     | Liste les fichiers et dossiers du dossier actuel |
| `cd`     | Change de dossier (`cd dossier` pour entrer, `cd ..` pour remonter, `cd` seul pour revenir au dossier personnel) |
| `mkdir`  | Crée un nouveau dossier (`mkdir images`) |
| `cp`     | Copie un fichier (`cp source destination`), ou un dossier avec `cp -r` |
| `rm`     | Supprime un fichier (`rm fichier`), ou un dossier et son contenu avec `rm -r` |

### 6. Après `rm`, peut-on récupérer le fichier dans une corbeille ?

Non. `rm` supprime le fichier définitivement : il ne passe pas par la corbeille et ne peut pas être récupéré simplement.
Il faut donc vérifier avec `pwd` et `ls` avant de supprimer, ou utiliser `rm -i`, qui demande une confirmation.
Seule la suppression depuis le gestionnaire de fichiers (interface graphique) envoie le fichier dans la corbeille.
EOF

### 7. Que fait `grep ERROR projet/serveur.log` ?

Elle cherche le mot `ERROR` dans le fichier `projet/serveur.log` et affiche uniquement les lignes qui le contiennent.

### 8. Pourquoi `grep error` n'affiche rien ?

Parce que `grep` fait la différence entre majuscules et minuscules : dans le fichier, le mot est écrit `ERROR` en majuscules, donc `error` en minuscules ne correspond à aucune ligne. Pour ignorer la casse, on utilise `grep -i error projet/serveur.log`.

### Droits : 1. Message d'erreur et droit manquant

Message : `bash: ./bonjour.sh: Permission denied`
Il manque le droit d'exécution (`x`) : le fichier peut être lu et modifié, mais pas lancé comme un programme.

### Droits : 2. Correction et changement

Correction : `chmod +x bonjour.sh`, puis `./bonjour.sh` fonctionne.

Avant : `-rw-r--r--`
Après : `-rwxr-xr-x`

Ce qui a changé : un `x` (exécution) est apparu dans chacun des trois groupes de droits :
le propriétaire (`rwx`), le groupe (`r-x`) et les autres (`r-x`).
Le premier caractère `-` indique que c'est un fichier ordinaire (un dossier aurait un `d`).

### Droits : 3. Lecture de `-rw-r-x---  1  yao  dev  340  Nov 20 09:00  sauvegarde.sh`

|                         | Lire | Modifier | Lancer |
| ----------------------- | ---- | -------- | ------ |
| Le propriétaire (yao)   | Oui  | Oui      | Non    |
| Le groupe (dev)         | Oui  | Non      | Oui    |
| Les autres              | Non  | Non      | Non    |

Explication : `-` = fichier ordinaire, puis `rw-` pour le propriétaire (lire et modifier, mais pas lancer),
`r-x` pour le groupe (lire et lancer, mais pas modifier) et `---` pour les autres (aucun droit).