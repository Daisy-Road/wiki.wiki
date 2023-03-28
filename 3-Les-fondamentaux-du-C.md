Par Supre =3, Tifenn et Hinode
# Les variables

En C (comme dans la plupart des langages) une initialisation se fait comme suit  
`type <nom> = <valeur>;`
les types existants les plus utilisés en C sont (Liste plus complète [ici](https://www.google.com/url?sa=i&url=https%3A%2F%2Fwww.darkwiki.in%2Fbasic-terms-of-c-programming-language-in-hindi%2F&psig=AOvVaw2BZO6yOo1J2JOytYuSVBD3&ust=1675113866175000&source=images&cd=vfe&ved=0CBAQjRxqFwoTCNik-Mnb7fwCFQAAAAAdAAAAABA0):
- `char`: Un nombre variant prenant les valeurs de -128 à 127 et pouvant s'identifiant à un caractère dans le [Tableau ASCII](https://cdn.shopify.com/s/files/1/1014/5789/files/Standard-ASCII-Table_large.jpg?10669400161723642407)
- `int`: Un nombre entier (on arrive rarement aux bornes maximum d'un `int`)
- `float`: Un nombre à virgule flottante
- `double`: Un nombre à virgule flottante qui accepte plus de nombres après la virgules

On peut associer à ces types différentes "modifications":
- `unsigned`: La variable ne stockera que des nombres positifs. Ainsi, on ajoutera à la borne maximal de tous les types, la valeur absolue de leur ancienne borne minimale.  
**Par exemple:** `unsigned char` stockera des valeurs entre 0 et 255
- `long`: Pour augmenter la taille allouée à une variable
- `short`: Pour diminuer la taille allouée à une variable  

Ainsi, voilà une variable toute jolie
```c
unsigned long int ma_variable = 94547565786675765765678;
```
Si vous avez tout compris, cette variable ne stockera que les nombres positifs et aura une borne plus grande que la borne maximale `unsigned int`

## Petit point sur les opérateurs
```c
int n = 0;
n++; // incrémente de 1 la variable n puis renvoi la nouvelle valeur et c'est équivalent à faire n = n + 1
++n; // incrémente de 1 la variable n puis renvoi l'ancienne valeur
```

Idéalement, n'utilisez pas le ++n pour éviter toute confusion.


# La logique

En C, la syntaxe logique se rapproche également de nombreux langages.

## Opérateurs logiques

### Entre les nombres
Prenons `a` et `b` deux nombres à comparer, les instructions suivantes testeront tels que...  
- `a == b`: a égal à b
- `a != b`: a différent de b
- `a < b` : a strictement inférieur à b
- `a > b` : a strictement supérieur à b
- `a <= b`: a inférieur ou égal à b
- `a >= b`: a supérieur ou égal à b

### Entre des conditions (opérateurs logiques) 
Prenons cette fois ci les conditions `c1` et `c2`, les instructions suivantes testeront telles que...
- `c1 && c2`: c1 et c2 sont vraies
- `c1 || c2`: c1 ou c2 **OU BIEN LES DEUX** sont vraies
- `!c1`: c1 n'est pas vraie

## Blocs if et else
```c
if (condition) {
     // Code à exécuter si la condition est vraie
} else if (condition) {
    // Code à exécuter si la condition précédente N'EST PAS VALIDE mais que celle-ci l'est
} else {
    // Code à exécuter DANS TOUS LES CAS
}
```
## Blocs switch
L'utilisation du `else if` peut devenir très lourde et peu lisible pour de nombreuses conditions, c'est pourquoi il existe le `switch`
de manière général la syntaxe du `switch` peut se faire ainsi:
```c
switch(variable) { 
    case (v1):
         // Action à exécuter si la variable == v1
         break; // Une fois cette instruction atteinte, le programme sortira du switch et ne testera pas les situations suivantes
    case (v2):
         // Action à exécuter si la variable == v2
         break; // Une fois cette instruction atteinte, le programme sortira du switch et ne testera pas les situations suivantes
    case (v3):
         // Action à exécuter si la variable == v3
         break; // Une fois cette instruction atteinte, le programme sortira du switch et ne testera pas les situations suivantes
    default:
         // Action à exécuter peu importe la valeur de la variable
         break; // Même si ce n'est pas nécessaire ici, il est de convention de laisser le break à la fin de l'instruction default
```
**Par exemple:** Voici à quoi peut ressembler un switch dans un véritable programme
```c
int age = 15;

switch(age) { 
    case 0: // L'utilisation des parenthèse n'est pas obligatoire pour l'instruction "case" lorsqu'il s'agit de simples nombres
        printf("Tu as 0 an.\n");
        break;
    case 15:
        printf("Tu as 15 ans.\n");
        break;
    default:
        printf("Tu n'as ni 0 ans ni 15 ans\n");
        break;
}
```
**Le programme retourne:** Tu as 15 ans.  
On remarque notamment l'intérêt du `break`:
```c
int age = 15;

switch(age) { 
    case 0: // L'utilisation des parenthèse n'est pas obligatoire pour l'instruction "case" lorsqu'il s'agit de simples nombres
        printf("Tu as 0 an.\n");
    case 15:
        printf("Tu as 15 ans.\n");
    default:
        printf("Tu n'as ni 0 ans ni 15 ans\n");
        break;
}
```
**Le programme retourne:**  
Tu as 15 ans.  
Tu n'as ni 0 ans ni 15 ans  
## One liner
Il est possible de tester une condition en une ligne et d'exécuter une instruction avec l'opérateur `?`  
**Exemple**
```c
int age = 17;
(age == 15) ? printf("Tu as 15 ans.\n") : printf("Tu n'as pas 15 ans\n");

// Output
// Tu n'as pas 15 ans
```
de manière général on peut écrire ceci:
```c
(condition) ? /* Instruction si vraie */ : /*Instruction si faux */
```
Un autre exemple concret, serait de définir une variable en fonction du résultat.
```c
int il_a_quinze_ans = (age == 15) ? 1 : 0;
```
Ainsi la valeur de `il_a_quinze_ans` sera de `1` si la condition `age == 15` est vérifiée, et elle sera de `0` sinon.

# Les boucles

La syntaxe de C avec les boucles se rapproche de beaucoup de langages de programmation notamment Java. 
## La boucle while
Il s'agit de la boucle la plus primitive...  
```c
while(condition) { 
    // Le bloc de code s'éxecutera tant que la condition est satisfaite
}
```
## Le do ... while
Il va exécuter le contenu de la boucle au moins une fois avant de tester la condition de celle-ci.  
Lire ce code se rapproche plus du langage naturel:  
_fait ça... (je ne connais pas la condition encore donc je le fais) puis continue tant que ..._
```c
do { 
    // Le code va s'exécuter une fois
} while(condition) // Le code se réexécutera si la condition est validée
```
## La boucle for
Le mieux est de voir la syntaxe directement
```c
for(<initialisation de l'itérateur>; <condition>; <pas de l'itérateur>) { 
    // Code
}
```
Ainsi, voici plusieurs syntaxe de boucle `for` qui tourneront exactement 5 fois.
```c
// -------- Le plus courant ----------
// (1)
for (int i=0; i < 5; i++) { 
    printf("Bonjour %d fois !\n", i)
}
// -----------------------------------
// (2)
for (int i=0; i < 5; i+=1) { 
    printf("Bonjour %d fois !\n", i)
}
// -----------------------------------
// (3)
for (int i=0; i < 5; i=i+1) { 
    printf("Bonjour %d fois !\n", i)
}
// --- Déclaration de i en dehors ---
// (4)
int i;
for (i=0; i < 5; i++) { 
    printf("Bonjour %d fois !\n", i)
}
```
**Le programme renvoie:**  
Bonjour 0 fois !  
Bonjour 1 fois !  
Bonjour 2 fois !  
Bonjour 3 fois !  
Bonjour 4 fois !   
  

**A noter que:** la variable i sera accessible uniquement au sein de la boucle et n'existera plus au delà sauf pour la syntaxe de la boucle `(4)` car C est un langage qui suit une logique de bloc ! C'est-à-dire que si vous voulez conserver un itérateur en dehors de la boucle, il faudra le déclarer en amont. 

## Instruction dans les boucles
`break` est une nouvelle instruction que tu n'as pas encore vue, elle va de paire avec l'instruction `continue`

`break` arrête la boucle immédiatement sans sortir de la fonction, ça permet de pouvoir utiliser le code suivant

`continue` fait passer la boucle à l'étape suivante sans exécuter le reste de son contenu.

Voici un schéma explicatif issue [de ce site](https://www.programiz.com/c-programming/c-break-continue-statement) sur ce que fait le code à chaque instruction dans chaque boucle.

![Schéma break continue](schema_break_continue.jpg)

# Les pointeurs
[Cours sur les pointeurs (OpenClassroom)](https://openclassrooms.com/fr/courses/19980-apprenez-a-programmer-en-c/7672176-creez-et-initialisez-des-pointeurs)  

Le pointeur n'est autre qu'une variable contenant l'adresse mémoire d'une autre variable
Dans le `printf` pour afficher la valeur d'un pointeur ou d'une adresse en général, il faut utiliser `%p`  

Comme il s'agit d'un chapitre délicat et pourtant fondamental, il est important d'être précis:  
Prenons `int a = 9` une variable stockée dans la mémoire à l'adresse `0x7ffe5367e044` par exemple.  
**Remarquez que** la forme d'une adresse, n'a rien à voir avec un nombre classique (il s'agit d'un nombre hexadécimal). Ainsi, il faut bien faire cette distinction entre adresse, et la valeur contenu à cette adresse !   

Pour connaître l'adresse de a, je peux utiliser `&a` qui renverra donc l'adresse de notre variable  
Maintenant, si je souhaite la stocker, je vais de voir utiliser un pointeur. Il s'agit d'une autre variable, comme le `a` sauf que son `type` va être différent:  
`int* p` est une variable de type `int*` autrement dit, une variable qui stock l'adresse mémoire d'un `int`  

Si vous avez à peu près compris, vous saurez que pour faire stocker à p l'adresse de notre variable `a` il suffira d'exécuter l'instruction suivante:  
`int* p = &a;`  
Dorénavant, notre variable `p` prendra la valeur `0x7ffe5367e044`, autrement dit, la valeur de l'adresse de `a`.  

Afin de pouvoir accéder au contenu de l'adresse `0x7ffe5367e044`, je peux utiliser l'instruction `*p` qui me permettra ainsi de récupérer la valeur stockée à l'adresse `0x7ffe5367e044`. Si vous avez compris, la valeur de `*p` sera de `9`, c'est la valeur de `a`.  

Je peux tout à fait changer la valeur de `a`, en utilisant son adresse stockée dans `p`. Par exemple, je souhaite dorénavant que `a` prenne la valeur de `15`. On a deux instructions équivalentes:
`a = 15` <=> `*p=15`  
Equivalente ? Non pas tout à fait... Si c'était le cas, pourquoi s'embêter avec cette histoire de pointeur ?  

## Intérêt du pointeur
Il se trouve que ces instructions `a = 15` <=> `*p=15` sont belle et bien équivalente uniquement dans un certain bloc de code. Si par exemple je dispose de ce code

```c
#include <stdio.h>

void incrementer(int a) { 
    a = a + 1;
} 

int main() { 
    int x = 1;
    incrementer(x);
    printf("La valeur de x est %d.\n", x)
    return 0;
}
```
**Ce programme affichera:**  
La valeur de x est 1.  

Ce qu'il s'est passé, c'est qu'en entrant x dans le paramètre de la fonction `incremeter`, sa valeur a été copiée puis stockée dans une variable `a` le temps de l'exécution de la fonction  
Ainsi, si je souhaite réellement incrémenter la valeur de x par 1 je peux écrire ma fonction `incrémenter` comme ceci

```c
void incrementer(int* a) { 
    *a = *a + 1
}
```
**Remarquez** que la fonction incrémenter ne prend plus en paramètre un `int` mais bien un `int*` qui, si vous avez compris, est un type de variable qui permet de stocker l'adresse mémoire d'un `int`.  
Si vous avez également l'œil, vous aurez aussi probablement constater qu'on utilise `*a = *a + 1` car on récupère la valeur contenue à l'adresse indiquée par le pointeur `a`. Si on avait utilisé `a = a + 1` on aurait redéfini le contenu de la variable `a` qui stocke une adresse, ce qui n'est pas du tout ce que l'on souhaite.  

Ainsi, il est nécessaire de changer nos instructions dans notre fonction `main`:
```c
int main() { 
    int x = 1;
    int* p = &x
    incrementer(p);
    printf("La valeur de x est %d.\n", x)
    return 0;
}
```
**Ce programme affichera:**  
La valeur de x est 2.  

**Remarquez** que nous avons utilisé `&x` pour retrouver l'adresse de `x` et que nous l'avons stocké dans une variable `p`. Cette variable a été mise en paramètre `p`. Comme précédemment, celle-ci a aussi été copiée et mise dans une variable `a` durant l'exécution de la fonction `incrementer`. Cependant, cette fois-ci, le fait qu'elle soit copiée nous importe peu, puisqu'on ne modifie plus la valeur contenue dans `a` mais **la valeur contenue à l'adresse pointée par** `a`.  

Si vous avez tout compris ici, alors les pointeurs n'ont plus de secret pour vous !

# Les fonctions stdio
## Le scanf

La fonction `scanf` est une fonction qui attend une `input` utilisateur
Elle prend deux paramètre:

- En premier, c'est le *format* (donc % suivi de qqc) qui est entre guillemet. Il indique à C comment la mémoire doit être allouée: Doit-il traiter l'information comme un `float`, un `int`, un `char` ? C'est ce que tu indique dans le format (car effectivement ces variables ne sont pas codées de la même manière dans la mémoire)

- Le second paramètre est une adresse. Plus spécifiquement l'adresse sur laquelle tu souhaite stockée la valeur récupérée par l'utilisateur. 

Par exemple, je souhaite récupérer un `int` entré par l'utilisateur et le stocker dans la variable `a`.
Je peux écrire le code ci-dessous:
```c
int a;
scanf("%d", &a);
```
---

# Les structures

On définit une structure de la manière suivante,

```c
typedef struct _NOM {
   TYPE VARIABLE1;
   TYPE VARIABLE2;
   // etc...
} NOM
```

Le _ devant le nom c'est par convention, et le nom à la toute fin c'est le nom que l'on utilisera dans notre code.
On peut considérer une structure comme un type composé ( un type fait à partir de types primitifs ).

# La compilation
Il est recommandé de maîtriser [Bash](https://github.com/Daisy-Road/wiki/wiki/1-Bash) avant de continuer ici !

Pour compiler un programme en C rien de plus facile !  
Munissez vous d'abord des outils dont vous avez besoin. Si vous êtes sur Ubuntu vous pouvez exécuter la commande:
```bash
sudo apt install build-essential
```
Vous disposerez de toutes les commandes nécessaires pour travailler. Notamment la commande `gcc` pour _GNU C Compiler_ l'un des compilateurs les plus connus...  
Une fois que vous avez **sauvegardé** (oui ça arrive d'oublier !) exécuter la commande  
```bash
gcc <fichier> -o <nom> -Wall
```  
ici, dans `<fichier>` vous aurez indiqué ou se trouve le fichier dans votre arborescence et dans <nom> vous aurez indiqué le nom de votre fichier exécutable qui contient donc le code que vous avez écrit de manière lisible pour la machine.  
- le paramètre `-o` viens de **output** et indique donc quelle sera le fichier exécutable à créer (ou à modifier)
- le paramètre `-Wall` viens de **Warning all** et vous avertit de toutes les potentielles erreurs que vous ayez pu faire dans votre programme C

Pour exécuter le programme il suffit d'indiquer son chemin d'accès (son arborescence donc) à l'intérieur du terminal.