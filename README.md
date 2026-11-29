# TP Java : Programmation Orientée Objet (POO)

**Réalisé par :** Tasnim Cheikhrouhou  
**Groupe :** LIG3  
**Établissement :** ISGB  

## Description du projet
Ce projet est une application pédagogique en Java modélisant les personnes d'un établissement scolaire (étudiants et enseignants) ainsi que les cours, afin de mettre en pratique les concepts fondamentaux de la Programmation Orientée Objet :
* **Abstraction** (`Personne` comme classe abstraite)
* **Héritage** (`Etudiant` et `Enseignant` héritent de `Personne`)
* **Polymorphisme et redéfinition** (`@Override` sur `getRole()` et `afficherInfos()`)
* **Association entre classes** (`Cours` gérant un enseignant responsable et une liste d'étudiants)

## Structure du projet
Le package `edu.isgb.tp` contient les classes suivantes :
* `Personne.java` : Classe abstraite de base contenant les attributs communs (`nom`, `prenom`, `email`).
* `Etudiant.java` : Sous-classe représentant un étudiant (`matricule`, tableau de `notes`, calcul de moyenne).
* `Enseignant.java` : Sous-classe représentant un enseignant (`specialite`, `nbHeures`).
* `Cours.java` : Classe représentant un cours avec son responsable et ses étudiants inscrits, permettant de trouver le meilleur étudiant.
* `Main.java` : Classe principale testant le polymorphisme sur un tableau `Personne[]` et l'exécution complète du programme.

## Technologies utilisées
* **Langage :** Java (JDK 17+)
* **IDE :** Eclipse
