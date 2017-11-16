The Data-Model-Editor allows you to create new or edit existing form sheets of contexts and finds (representations of your individual research subjects) and connect them to specific attributes (properties that you are actually recording). 

* You will reach the `Data-Model-Editor` by clicking on the 'Settings' menu on the top right corner. The interface of the Data-Model-Editor consists of three columns:
* Left: a list of all created and available attributes so far. Missing attributes can be added by creating new *Concepts* in your specific project thesaurus (see ThesauRex).
* Center: list of already created Context-Types, which are stored as part of your specific data and can be modified.
* Right: form sheet with linked attributes of a Contect-Type selected from the list in the center.

[[https://github.com/eScienceCenter/eScienceCenter.github.io/blob/master/assets/spacialist/screenshots/dataModel_01.png]]

## Creating attributes

* The attribute names must be created in the project thesaurus in advance (see ThesauRex). If you want to have the attribute as a drop down list make sure to have all the child-concepts linked to one common parent-concept. When adding new child-concepts later on, these will automatically appear in the drop down list.

* You find the button `+ ADD ATTRIBUTE` below the existing attributes in the left colum. To create a new attribute hit this button.
* Choose the attribute name from the range of created concepts in the project thesaurus by typing the first letters of the concept name (t. ex. "architectural units).
* Now you can select the data type of your attribute (t. ex. number, text, date, ...).
* If you choose the drop down list, the box will ask you for the parent-concept from which the possible selection is drawn. Please make sure that all concepts, which should appear as selection, are grouped under one common parent-concept (t. ex. "architectural units" with children such as "roof", "door", "room",...).

[[https://github.com/eScienceCenter/eScienceCenter.github.io/blob/master/assets/spacialist/screencasts/dataModel_CreateAttribute.gif]]

* hit  `CREATE`. 
* now the new attribute appears in the list on the left and can be used in the form sheets.

## Creating new form sheets

* To create a new form sheet for a category of context or find hit the button `+ ADD NEW CONCEPT-TYPE`. 
* A box will appear in which you have to give the name of the Context-Type. Please note that the name must be created in advance as a //Concept//  in your project thesaurus (see ThesauRex).
* Choose whether this Context-Type should be a //context// or a //find//.
* hit  `CREATE`. 

[[https://github.com/eScienceCenter/eScienceCenter.github.io/blob/master/assets/spacialist/screenshots/dataModel_02.png]]

* Select the new Concept-Type from the list in the center. You can add attributes by clicking the `+ ADD ATTRIBUTE TO XY` on the right side (see //Editing existing form sheets//).

## Adding attributes and editing existing form sheets 

* Select the new Concept-Type (or an existing one) from the list in the center. You can add attributes by clicking the `+ ADD ATTRIBUTE TO XY` on the right side (if some attributes are already connected to the Concept-Type the button will appear beolw them).
* now choose one attribute from the drop down list. The data type of the attribute is given below the name. Please note that the attribute and its data type must be created in advance (see //Creating attributes//).
* When hovering over an attribute, additional buttons will appear left to the attribute name. The trash can icon enables you to delete the attribut from you form sheets while the up and down arrow icons allow you to change the position on this specific attribute within the form sheet.

[[https://github.com/eScienceCenter/eScienceCenter.github.io/blob/master/assets/spacialist/screencasts/dataModel_AddAttribute.gif]]

## Create Tables

[[https://raw.githubusercontent.com/eScienceCenter/eScienceCenter.github.io/master/assets/spacialist/screencasts/dataModel_CreateTable.gif]]

[[https://raw.githubusercontent.com/eScienceCenter/eScienceCenter.github.io/master/assets/spacialist/screenshots/dataModel_Table.png]]