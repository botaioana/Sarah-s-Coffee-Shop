# Coffee Shop Domain Modeling — Problem 1

This repository contains the solution for **Problem 1** from the Siemens 2026 internship test.
It models the operations of a coffee shop chain using both object-oriented design and relational database design.

## Overview

The project models:

* Beverage types (Espresso, Latte, Cappuccino)
* Size-based pricing (Small, Medium, Large)
* Drink customizations (extras with additional cost)
* Customer loyalty program (Regular and Gold tiers)
* Order tracking with barista assignment, timestamp, and total price

## Contents

* **UML Class Diagram**
  Defines entities, attributes, methods, and relationships for the domain logic.

* **ER Diagram**
  Defines tables, columns, primary keys, and foreign key relationships for persistent storage.

## Requirements

### Functional Domain

1. The system must support three beverage types:

   * Espresso
   * Latte
   * Cappuccino

2. Each beverage must be available in three sizes:

   * Small
   * Medium
   * Large
     Each size has a different price.

3. Drinks can be customized with extras:

   * Extra espresso shot
   * Vanilla syrup
   * Caramel syrup
   * Whipped cream
     Each extra adds an additional cost.

4. The loyalty program must support:

   * **Regular members** — 1 point per euro spent
   * **Gold members** — 2 points per euro spent
   * Points can be redeemed for free drinks.

5. Order tracking must include:

   * Customer
   * Selected beverage, size, and extras
   * Assigned barista
   * Order timestamp
   * Total price

6. Each coffee shop location can have multiple baristas.

### Deliverables

* UML **Class Diagram** including:

  * Classes
  * Attributes
  * Methods
  * Relationships

* **ER Diagram** including:

  * Tables and columns
  * Primary keys
  * Foreign keys
  * Relationships
