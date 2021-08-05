# Phase 1 : Parser d'expression mathématique "simple"

Dans cette partie, un début de langage sera réalisé permettant de gérer 4 éléments, des calculs basiques (addition, soustraction, multiplication et division), les priorités de calcules (parenthèses), l’affichage du calcule (ici cela se distinguera par un ‘;’) et enfin l’assignation du résultat d’un calcule dans une variable.

Donc pour cela il nous faut pour représenter les mots du langage les Token suivant :
* NUMBER : représentant des chiffres réels
* PLUS : représentant l’addition ‘+’.
* MINUS : représentant la soustraction ‘-’.
* MUL : représentant la multiplication ‘*’.
* DIV : représentant la division ‘/’.
* LEFT_PARE : représentant le début de la priorité ‘(’.
* RIGHT_PARE : représentant la fin de la priorité ‘)’.
* END : représentant l’annulation de l’affichage ‘ ;’.
* ID : représentant une variable.
* ASSIGNED : représentant l’assignation ‘=’.

Maintenant que les mots du langage sont définis, nous allons déterminer dans un premier temps la syntaxe sans prendre en compte la mémoire.

## Langage Simple sans mémoire

|  **S**       |     **B**              |     **A**            |            **E**                  |
|:-------------|:-----------------------|:---------------------|:----------------------------------|
| S -> **B**   | B -> **A**             | A -> **E**           |  E -> NUMBER                      |
|              | B -> **A** PLUS **A**  | A -> **E** MUL **E** |  E -> MINUS **E**                 |
|              | B -> **A** MINUS **A** | A -> **E** DIV **E** |  E -> LEFT_PARE **B** RIGHT_PARE  |

On remarque que B s’occupe des addition et soustraction et A s’occupe des multiplications et divisions, cela permet de gérer les priorités mathématiques sans parenthèse (multiplication/division à une priorité supérieure à l’addition/soustraction).

## Langage Simple ajout de la mémoire
Nous allons étendre le langage afin de pouvoir mémorisé des calcules dans des variables ainsi que manipulé ces dernières dans d'autres calcules et affichage.
|  **S**       |     **B**              |     **A**            |            **E**                  |
|:-------------|:-----------------------|:---------------------|:----------------------------------|
| S -> **B**   | B -> **A**             | A -> **E**           |  E -> NUMBER                      |
|              | B -> **A** PLUS **A**  | A -> **E** MUL **E** |  E -> MINUS **E**                 |
|              | B -> **A** MINUS **A** | A -> **E** DIV **E** |  E -> LEFT_PARE **B** RIGHT_PARE  |
|              |                        |                      |                                   |
|              |                        |                      |  E -> ID                          |
|              |                        |                      |  E -> ID ASSIGNED **B**           |
