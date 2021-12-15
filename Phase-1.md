--English
# Phase 1 : Parser of "simple" mathematical expression

In this part, a beginning of language will be realized allowing to manage 4 elements, basic calculations (addition, subtraction, multiplication and division), the priorities of calculations (parenthesis), the display of the calculation (here that will be distinguished by one ';') and finally the assignment of the result of a calculation in a variable.

So for that we need to represent the words of the language the following tokens:
* NUMBER : representing real numbers
* PLUS : representing the addition '+'.
* MINUS : representing the subtraction '-'.
* MUL : representing multiplication '*'.
* DIV : representing the division '/'.
* LEFT_PARE : representing the beginning of the priority '('.
* RIGHT_PARE : representing the end of the priority ')'.
* END : representing the cancellation of the display ' ;'.
* ID : representing a variable.
* ASSIGNED : representing the assignment '='.

Now that the words of the language are defined, we will first determine the syntax without taking into account the memory.

## Simple language without memory

|  **S**       |     **B**              |     **A**            |            **E**                  |
|:-------------|:-----------------------|:---------------------|:----------------------------------|
| S -> **B**   | B -> **A**             | A -> **E**           |  E -> NUMBER                      |
|              | B -> **A** PLUS **A**  | A -> **E** MUL **E** |  E -> MINUS **E**                 |
|              | B -> **A** MINUS **A** | A -> **E** DIV **E** |  E -> LEFT_PARE **B** RIGHT_PARE  |

We notice that B takes care of addition and subtraction and A takes care of multiplication and division, this allows to manage mathematical priorities without parenthesis (multiplication/division has a higher priority than addition/subtraction).

## Simple language adding memory
We are going to extend the language in order to be able to store calculations in variables as well as manipulate them in other calculations and displays.

|  **S**       |     **B**              |     **A**            |            **E**                  |
|:-------------|:-----------------------|:---------------------|:----------------------------------|
| S -> **B**   | B -> **A**             | A -> **E**           |  E -> NUMBER                      |
|              | B -> **A** PLUS **A**  | A -> **E** MUL **E** |  E -> MINUS **E**                 |
|              | B -> **A** MINUS **A** | A -> **E** DIV **E** |  E -> LEFT_PARE **B** RIGHT_PARE  |
|              |                        |                      |                                   |
|              |                        |                      |  E -> ID                          |
|              |                        |                      |  E -> ID ASSIGNED **B**           |

--Français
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
