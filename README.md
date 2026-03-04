# Héritage avec Hibernate - Stratégies de Mapping

#### Ce TP a pour objectif de comprendre et implémenter 3 stratégies d’héritage en JPA / Hibernate : SINGLE_TABLE, JOINED, TABLE_PER_CLASS.

### - SINGLE_TABLE

@Entity

@Inheritance(strategy = InheritanceType.SINGLE_TABLE)

@DiscriminatorColumn(name = "type_vehicule", discriminatorType = DiscriminatorType.STRING)

public abstract class Vehicule { ... }


@Entity

@DiscriminatorValue("VOITURE")

public class Voiture extends Vehicule { ... }

Tables générées:

<img width="479" height="370" alt="image" src="https://github.com/user-attachments/assets/96db5dab-3abc-431e-b199-879b1817d656" />

Remarques:

1 seule table générée contient tous les colonnes des tables voiture et moto, avec une colonne "type_vehicule" qui designe quelle classe fille. Cette table a des colonnes NULL.

En notant que cette strategie ne génère aucune jointure.


### - JOINED

@Entity

@Inheritance(strategy = InheritanceType.JOINED)

public abstract class Employe { ... }


@Entity

@Table(name = "developpeurs")

public class Developpeur extends Employe { ... }



Tables générées:

Employe

<img width="1600" height="788" alt="image" src="https://github.com/user-attachments/assets/6b187749-4caa-4919-b32d-7ad2846b477c" />

Developpeur

<img width="1582" height="500" alt="image" src="https://github.com/user-attachments/assets/e52990dc-6a31-4fe2-b639-45d2e64ec838" />

Manager

<img width="1412" height="462" alt="image" src="https://github.com/user-attachments/assets/2fed1268-835e-4e2c-ba41-995509153f70" />

Remarques:

3 seule table générées avec des ointures nécessaires pour récupérer un objet complet. Pas de colonnes NULL inutiles. Chaque table d'une classe fille a une colonne comme FK vers la classe mère Employe.


### - TABLE_PER_CLASS

@Entity

@Inheritance(strategy = InheritanceType.TABLE_PER_CLASS)

public abstract class Produit { ... }


@Entity

@Table(name = "livres")

public class Livre extends Produit { ... }


Tables générées

Livres

<img width="678" height="370" alt="image" src="https://github.com/user-attachments/assets/a5f72aeb-a23e-4e09-98d3-ff7ce7a3e3f5" />

Produits électroniques 

<img width="528" height="349" alt="image" src="https://github.com/user-attachments/assets/77adb82c-eb48-4b4c-aff7-63ebefad1ae9" />

Remarques:

une table distincte pour chaque classe concrète de la hiérarchie. Chaque table contient toutes les colonnes de la classe et de ses superclasses.
