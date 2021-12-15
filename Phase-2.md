--English
# Phase 2: Parsing mathematical expressions with functions
In this part we are going to extend the basic language established in phase 1 with the possibility to use different functions pre-registered in the project.
The implemented functions are the following ones:
* cos(x) : cosine function
* sin(x) : sine function
* tan(x) : tangent function
* log(x) : logarithm function
* exp(x) : exponential function
* sqrt(x) : square root function
* pow(x, y) : power function
* hypot(a, b) : hypotenuse function 
* lerp(x, a, b) : linear interpolation function
* polynome(k, a<sub>0</sub>, ... ,a<sub>k</sub>, x) : polynomial function
These functions introduce 2 new words into the language:
* NARY
* COMA
The first one is a kind of special token ID allowing to identify if the token corresponds to a keyword allowing to use a pre-registered function.
The second one is a separator between the variables of a function.
Now that the new words are introduced, we have to add them to the syntactic structure of the language. This gives us the following language:

|  **S**       |     **B**              |     **A**            |            **E**                                       |
|:-------------|:-----------------------|:---------------------|:-------------------------------------------------------|
| S -> **B**   | B -> **A**             | A -> **E**           |  E -> NUMBER                                           |
|              | B -> **A** PLUS **A**  | A -> **E** MUL **E** |  E -> MINUS **E**                                      |
|              | B -> **A** MINUS **A** | A -> **E** DIV **E** |  E -> LEFT_PARE **B** RIGHT_PARE                       |
|              |                        |                      |  E -> ID                                               |
|              |                        |                      |  E -> ID ASSIGNED **B**                                |
|              |                        |                      |                                                        |
|              |                        |                      |  E -> NARY LEFT_PARE **B** [COMA **B** ...] RIGHT_PARE |

Note : B [COMA B ...] represents the fact that there is a sequence of B separated by commas with at least one B in the sequence.
We notice that from now on LEFT_PARE and RIGHT_PARE are not only used to force mathematical priorities but also to distinguish the location of the different variables composing a function.

--Français
# Phase 2 : Parser d’expression mathématique avec fonctions
Dans cette partie nous allons étendre le langage de base établi dans la phase 1 avec la possibilité d’utilisé différentes fonctions pré-enregistrées dans le projet.
Les fonctions implémentées sont les suivantes :
* cos(x) : fonction cosinus
* sin(x) : fonction sinus
* tan(x) : fonction tangente
* log(x) : fonction logarithme
* exp(x) : fonction exponentielle
* sqrt(x) : fonction racine carrée
* pow(x, y) : fonction puissance
* hypot(a, b) : fonction hypoténuse 
* lerp(x, a, b) : fonction d'interpolation linéaire
* polynome(k, a<sub>0</sub>, ... ,a<sub>k</sub>, x) : fonction de polynôme
Ces fonctions introduisent 2 nouveaux mots dans le langage :
* NARY
* COMA
Le premier est une sorte de token ID spécial permettant d’identifier si le Token correspond à un mot clé permettant d’utiliser une fonction préenregistrée.
Le second quant à lui à un rôle de séparateur entre les variables composant une fonction.
Maintenant que les nouveaux mots sont introduits il faut les ajoutés à la structure syntaxique du langage. Ce qui nous donne le langage suivant :

|  **S**       |     **B**              |     **A**            |            **E**                                       |
|:-------------|:-----------------------|:---------------------|:-------------------------------------------------------|
| S -> **B**   | B -> **A**             | A -> **E**           |  E -> NUMBER                                           |
|              | B -> **A** PLUS **A**  | A -> **E** MUL **E** |  E -> MINUS **E**                                      |
|              | B -> **A** MINUS **A** | A -> **E** DIV **E** |  E -> LEFT_PARE **B** RIGHT_PARE                       |
|              |                        |                      |  E -> ID                                               |
|              |                        |                      |  E -> ID ASSIGNED **B**                                |
|              |                        |                      |                                                        |
|              |                        |                      |  E -> NARY LEFT_PARE **B** [COMA **B** ...] RIGHT_PARE |

Note : B [COMA B ...] représente le fait qu’il y a une suite de B séparé par des virgules avec au minimum un B dans la suite.
On remarque que dorénavant LEFT_PARE et RIGHT_PARE ne servent pas qu’a forcé des priorités mathématiques mais aussi a distingué la localisation des différentes variables composant une fonction.

