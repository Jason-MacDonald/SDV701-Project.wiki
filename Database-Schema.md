# ERD

![](https://github.com/Jason-MacDonald/SDV701-Project/blob/master/Diagrams/SDV701%20ERD%20v3.PNG)

# Important Notes:
## Bike:

**bike id** will **auto increment.** 

* _E-Bikes contain a serial number for each individual bike which could optionally be used as an id, however each entity references a number of bikes rather than an individual bike. This provides the ability to apply the quantity based functionality for the project._

~Each bike **must** include **one** subclass (**usedBike** or **newBike**)~
_Subclasses removed as outcome of this [issue](https://github.com/Jason-MacDonald/SDV701-Project/issues/4)_

Each bike **must** belong to **one** category.

Each bike **can** belong to **one or more** orders. (**bike** is a number of bikes rather than a single bike.) 

## Category:

**name** 
* Predetermined list of categories as per project requirements.

**description** 
* Additional category(/label/brand) attribute as per project requirements.

Each category **can** belong to **one or more** bikes.

## Order:

**order invoiceNumber** will **auto increment.** 

* _The order system only requires basic functionality. As such a generated invoice number will suffice._

**order price** and **invoiceDate** 

* _Each order will be required to maintain a record of price at the time of purchase._

**name** and **email** 

* _Due to limited project requirements for users (no registration or login), each order will only be required to maintain a record of the customers name and email._

Each order **must** have one **bike**. (Project requirements stipulate purchase of a quantity of one bike at a time.)

## Questions: 
~Should "**bike**" be a child of an introduced "**item**" entity for future sub-classing?~ _Outside project scope._


