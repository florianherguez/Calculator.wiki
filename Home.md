---------------------------------------------FRANCAIS------------------------------------------------------------
# Projet Calculatrice
## Objectif :
L’objectif ici est une découverte du langage C++ à travers l’implémentation d’une calculatrice. 
Avant même de débuter l’implémentation des fonctionnalités des différentes phases, il faudra créer et déterminer la structure du projet.

Ici la calculatrice sera réalisée via une méthode de Théorie des langages et donc pour cela 3 parties distinctes serons introduit, un Lexer, un Parser et un Compilateur.

Avec cela nous réaliserons dans un premier temps une interface basique (interface Commande), puis par la suite nous réaliserons une interface graphique.

En plus du code C++ du projet, des tests unitaires et la documentation seront réalisés afin d’apprendre à manipuler ces derniers dans ce langage. 

Cette calculatrice sera découpée en 3 phases principales et aura les fonctionnalités suivantes :
* Phase 1
  * Evaluation de la RPN (Nombre de priorité de risque)
  * Nombres réels
  * Parenthèses
  * Séquence d’expressions
  * Mémoire
* Phase 2
  * Fonctions unaires
  * Fonctions n-aires
  * Fonctions à nombres variable d’arguments
* Phases 3
  * Fonctions curryfiées
  * Fonctions spécialisées
* Phase 4 (Optionnel)
  * Interface Graphique

## Outils techniques utilisé : 
La réalisation suivante sera faite avec le langage C++20 sur l’IDE Visual Studio 2019.

## Règle de style utilisée
Tout sera noté en anglais que ce soit les noms de classe, de variable ou la documentation.

Pour la syntaxe des différents éléments du code cela se présente de la manière suivantes : 
* Le nom de classe commence par une majuscule puis suit la règle du Camel Case (c'est-à-dire pas d'espace entre les mots mais chaque nouveau mot commence par une majuscule).

Exemple : MaClass
* Le nom d'une interface suit les mêmes règles que les classes mais commence par un I.

Exemple : IMonInterface
* Le nom d'une énumération suit les mêmes règles que les classes mais commence par un E.

Exemple : EMonEnumeration
* Le nom de variables en minuscule avec '_' pour séparer les mots.

Exemple : ma_variable
* Le nom d'un attribut suit les mêmes règles que les variables mais commence par un m.

Exemples : m_mon_attribut
* Le nom d'une méthode ou d'une fonction commence par une minuscule puis suit la règle du Camel Case.

Exemple : maMéthode
