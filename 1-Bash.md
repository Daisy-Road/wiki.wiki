[Unix Game, pour apprendre les commandes bash en résolvant des énigmes](https://www.unixgame.io/unix50)
# Commandes basiques
(par Hinode et Supre =3)

En bash, les commandes ont toutes une structure simple:  
`cmd <arguments> -o <paramètre> --option <paramètre>`  

Ici on a exécuter la commande `cmd` qui peut avoir une option `-o`, cette option prend un paramètre `<paramètre>`  
On a aussi utiliser l'option `--option` qui prend aussi un `<paramètre>` sauf qu'on a utilisé 2 tirets puisque l'option qu'on a utilisé est un mot complet.

## Arborescence

### Le fonctionnement de l'aborescence UNIX (Linux)

Un chemin est une succession de répertoires séparés par / (e.g. rep1/rep2/rep3), dont l'origine peut être:  
— \<rien\> : le répertoire courant par défaut  
— ./     : le répertoire courant  
— ../    : le répertoire parent du répertoire courant  
— /      : la racine du système, on parle alors de chemin absolu  
— ~/     : votre Home, le dossier de départ de toute session bash  

### Contrôle de l'arborescence

- `cd <directory>` (change directory) : va dans le `<directory>` indiqué
- `mkdir <directory>` (make directory) : créer un dossier
**Paramètre**: `-p` : créer les dossiers parents de l'arborescence donnée s'il n'existe pas. (Pour créer une arborescence en une commande)
**Exemple :** 
Si le dossier /parent n'existe pas et que vous lancez la commande : `mkdir -p ./parent/enfant` cela va créer le dossier `/parent` et le dossier `/enfant`

- `rmdir <directory>` (remove directory): destruction du dossier (pas de corbeille !)
- `touch <file>` : créer le fichier file dans le répertoire courant, s'il existe, la commande changera juste la date d'édition du fichier pour maintenant
- `cp <source> <destination>` (copy): copie la `<source>` dans la `<destination>`
***
- `rm <file>` (remove): supprime le fichier `<file>`  

**Paramètres:**  
- `-r` (recursive): Surpprimera le dossier passer en option (comme `rmdir`) !
- `-rf` (recursive force) : force la suppression
- `-i`: demande à l'utilisateur de confirmer l'effacement de chaque fichier. Si la réponse ne commence pas par `y' ou `Y', le fichier est ignoré. Si les options -f et -i sont fournies simultanément, la dernière sur la ligne de commandes a l'avantage.
***
**Deux en un**, la commande `mv`!  

- `mv <source> <target>/` (move): déplace le dossier ou répertoire `<source>` vers le dossier `<target>/`
- `mv <old_name> <new_name>`: renomme le fichier <old_name> vers <new_name>
***
`ls` (liste): liste des fichiers et répertoires du répertoire courant   

**Paramètres:**  
- `-a` (all): affiche tous les fichiers et répertoires cachés ou non 
- `-l` (list): affiche ls dans une liste indiquant également les permission et la date de création des fichiers
***

#### Permissions (chmod)
Chaque dossier et fichier dispose d'une permission qui peut s'écrire `rwxrwxrwx` et s'accompagne d'un `d` devant pour indiquer que c'est un dossier 
Où le premier triplet correspond aux permissions du propriétaire du fichier (l'entité `u` pour _user_), le second au groupe du propriétaire (l'entité `g` pour _groupe_) et le troisième à tous les autres utilisateurs du système (l'entité `o` pour _others_).  
Ces lettres correspondent à:  
- `r` _(read)_: le droit de lecture sur un fichier/dossier
- `w` _(write)_: le droit d'écriture
- `x` _(eXecute)_: le droit d'exécution

On peut changer ces permissions grâce à la commande `chmod`:  
- `chmod <entités>+<permissions> <fichier>` : permet à celui qui possède le fichier de gérer les droits sur celui-ci
**Exemple :**
`chmod u+rx file` : donne la permission de lecture d'exécution à l'utilisateur sur le fichier `file`
