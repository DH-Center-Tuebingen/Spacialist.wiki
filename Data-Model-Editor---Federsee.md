Attributes (Form sheets) of all entity types are freely configurable to match the user's needs. The _Data Model Editor_ (DME) is  used to create and edit _entity types_ as well as _attributes_. The _DME_ is part of the [Settings Menu](Settings-Menu) and is accessed via the menu in the upper right corner of the UI.

> **Note**: Before you can "use" the _DME_, you have to create concepts in [ThesauRex](https://github.com/eScienceCenter/ThesauRex) or any other SKOS-tool. These concepts can then be used as labels for attribute names or attribute value choices. Without concepts you **can not** create _attributes_ or _entity types_.

The _DME_ is structured in three columns. First one is an _attribute_ list, second one an _entity type_ list and the third one the properties of the selected _entity type_.

#### Attributes
On a new installation, the left column is empty. Use the _+ Add Attribute_ button to add new attributes. In the _New Attribute_ popup, you have to set a label using the search bar (searches for concept labels of your vocabulary) and a type. Type can be one of the following:
- _Textfield_: A single-line input field for free text values.
- _Textbox_: A input field for free text with multiple rows.
- _Single Choice Dropdown_: A dropdown where one value can be selected.
- _Multiple Choice Dropdown_: A dropdown where several values can be selected.
- _Numeric Input (Floating Point)_: Floating Point values (0.1, 2.42, ...)
- _Numeric Input (Integer)_: Integer values (1, 2, 3, ...)
- _Checkbox_: A simple checkbox for yes/no or true/false values
- _Percentage_: A slider with values from 0 to 100 (integers)
- _Entity_: Link to another entity
- _Time Period and Epoch_: Combination of inputs for time periods (200 BC to 300 AD) and a single choice dropdown for epoch selection
- _Date_: A datepicker
- _Dimensions (BxHxT)_: Set dimension for up to 3 dimensions
- _List_: A list of free text values
- _WKT (Well-Known-Binary)_: Input for geodata in WKT format. Additionally, it is possible to add geodata on a map using the _Map_ button
- _Table_: A combination of several columns in one attribute. The possible types for columns are a subset of all available types.
- _SQL-Query_: Write a SQL-Query that is executed every time an entity is loaded. Use `:entity_id` in your query to refer to the ID of the entity this attribute is bound to. Result can be either a table or a single value.
- _Serial (Auto-incrementing ID)_: A unique name, that supports a counter, which is incremented, every time a new entity with that attribute is created.

Several datatypes support choosing values from a predefined list (dropdowns and epoch). To tell Spacialist which values should be selectable, fill out the _Parent-Element_ with the root element of your list choices. You can also choose between a recursive list (all descendants of the parent element are selectable) or a non-recursive list (only direct descendants are selectable).

The _SQL-Query` type requires the field _Content_, where you have to specify your query.

The _Serial_ type also requires the _Content_ field. You can use whatever text you like. Add a `%d` somewhere in the _Content_ to add a counter.

**Example**:

`My_Special_Find_Type_%d` would result in `My_Special_Find_Type_1` for the first entity of this type and `My_Special_Find_Type_328` for the 328th. To pad lower values, simply add a minimum length for the `%d`. For a minimum length of 5 you would use `%05d` instead of `%d`. `My_Special_Find_Type_1` would then become `My_Special_Find_Type_00001`.

Table columns are added the same way as normal attributes. But not all types are available as table column types.

##### Delete Attributes
When an attribute is no longer needed, you can hover over an attribute in the left column and click on the trash icon. In the confirmation popup you can see how many entities/values are affected. If you confirm, these values get deleted.

#### Entity-Types
All available entity types are listed in the center column. To add new types, click on _+ Add Entity-Type_ at the bottom of the list. In the popup you need to select a label from your vocabulary, the same way as for the attributes. You also have to decide whether this type should be a _Top-Level-Entity-Type_. Only _Top-Level-Entity-Types_ can be added to the first level in the tree hierarchy in the main UI. The third field is the _Geometry-Type_. As you can link  entities to geodata, you have to restrict the type of geodata, that should be possible to link to _entity types. Choose _Any_ if there should be no restriction.

#### Entity-Type Properties
To edit properties, select one of the entity types.

##### Change Properties
It is possible to change the _Top-Level-Entity-Type_ property. On top of the properties column, there is a checkbox.

Beside the _Top-Level_ property, it is also possible to restrict which entity types are allowed under this entity type in the tree hierarchy. If you click _Deselect All_, no type is allowed under this type, disabling the _Add new Sub-Entity_ entry in the [tree](Entity-Column)'s item's context menu.

##### Add Attributes
Add attributes by drag and drop them from the [attribute](#Attributes) column. The list of attributes represents the layout of the form sheet.

Remove and edit options are available by hovering over the attribute.

> **Note**: By removing an attribute from an _entity type_ all corresponding entries (values) will also be deleted. In the confirmation popup, you can see how many values are affected.

It is also possible to change the order of attributes by drag and drop. The arrows beside the edit and remove buttons enable drag and drop.

###### Dependencies
It is also possible to create dependencies between two attributes so that one attribute only appears if there is a specific entry for the other attribute.

**Example**:
Attribute _State_ should only appear if attribute _Country_ is _USA_.
- If the entity type should have possible sub-entities, add their entity-type to “allowed sub-entities” box above the attributes.
- The creation and editing of new attributes (create only), entity types and corresponding form sheets are possible any time.

> **Hint**: The creation of new attributes and creation and editing of entity types and corresponding form sheets is possible at any time.