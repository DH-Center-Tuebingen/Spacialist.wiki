The importer is used to batch create entities using a `.csv` file. This page describes the setup of said file.

## Parent Path

You must specify the path of the entity in the entity tree divided with `\\`

## Attribute Type Formats

* <a href="#bool">Boolean</a>
* <a href="#date">Date</a>
* <a href="#dim">Dimensions</a>
* <a href="#dropdown">Dropdown (Single)</a>
* <a href="#dropdown_m">Dropdown (Multiple)</a>
* <a href="#entity">Entity (Single)</a>
* <a href="#entity_m">Entity (Multiple)</a>
* <a href="#epoch">Epoch</a>
* <a href="#float">Floating Point Number (Double)</a>
* <a href="#geometry">Geometry</a>
* <a href="#integer">Integer</a>
* <a href="#list">List</a>
* <a href="#precentag">Percentage</a>
* <a href="#richtext">Richtext</a>
* <a href="#rism">RISM</a>
* <a href="#string">String</a>
* <a href="#stringfield">String Field</a>
* <a href="#table">Table</a>
* <a href="#timeperiod">Time Period</a>
* <a href="#userlist">User List</a>


### Symbolism
+ ... - is a placeholder for various content
+ \[...\] - Stand for optional syntax, the squared brackets should be ignored
+ [... ⟳] - Stands for an expression that can be repeated indefinetly


<h3 id="bool">Boolean</h3>

**FORMAT:** `TEXT`

| name | description |
|-|-|
| TEXT | Represents _true_ if the text is either 'true' or 't' or it can be parsed to an integer `i; i > 0` else it's _false_  |

<h3 id="date">Date</h3>

**FORMAT:** `DATE`

| name | description |
|-|-|
| DATE | ? |

<h3 id="dim">Dimensions</h3>

**FORMAT:** `(WIDTH|LENGTH|HEIGHT|UNIT)`

| name | description |
|-|-|
| WIDTH | Floating point number |
| LENGTH | Floating point number |
| HEIGHT | Floating point number |
| UNIT | Text |

<h3 id="dropdown">Dropdown (Single)</h3>

**FORMAT:** `TEXT`

| name | description |
|-|-|
| TEXT| Content URL of the Thesaurus concept, e.g. `https://spacialist.escience.uni-tuebingen.de/spacialist/description#20240126125421` |

<h3 id="dropdown_m">Dropdown (Multiple)</h3>

**FORMAT:** `TEXT[;TEXT ⟳]`

| name | description |
|-|-|
| TEXT| Content URL of the Thesaurus concept, e.g. `https://spacialist.escience.uni-tuebingen.de/spacialist/description#20240126125421` |



<h3 id="entity">Entity(Single)</h3>

**FORMAT:** `TEXT`

| name | description |
|-|-|
| TEXT | Path to entity separated with `\\` in the format of `TEXT[\\TEXT ⟳]` |

<h3 id="entity_m">Entity(Multiple)</h3>

**FORMAT:** `TEXT[;TEXT ⟳]`

| name | description |
|-|-|
| TEXT | Path to entity separated with `\\` in the format of `TEXT[\\TEXT ⟳]` |


<h3 id="epoch">Epoch</h3>

**FORMAT**: `(START;END;CONCEPT)`

| name | description |
|-|-|
| START | the starttime as integer (can be negative for bc) |
| END  | the endtime as integer (can be negative for bc) needs to be bigger than start|
| CONCEPT | the string of the concept uri |



<h3 id="float">Floating Point Number (Double)</h3>

**FORMAT:** `TEXT`

| name | description |
|-|-|
| TEXT | Floating point number |



<h3 id="geometry">Geometry</h3>

**FORMAT:** `TEXT`

| name | description |
|-|-|
| TEXT | A text string as valid WKT |

<h3 id="integer">Integer</h3>

**FORMAT:** `Number`

| name | description |
|-|-|
| Number| A whole number |

<h3 id="list">List</h3>

**FORMAT:** `TEXT[;TEXT ⟳]`

| name | description |
|-|-|
| TEXT| Any text |

<h3 id="percentage">Percentage</h3>

**FORMAT:** `Number`

| name | description |
|-|-|
| Number| A whole number |

<h3 id="richtext">Richtext</h3>

**FORMAT:** `TEXT`

| name | description |
|-|-|
| TEXT| Any text (can contain markdown syntax) |

<h3 id="rism">RISM</h3>

**FORMAT:** `TEXT`

| name | description |
|-|-|
| TEXT| Any text  |

<h3 id="string">String</h3>

**FORMAT:** `TEXT`

| name | description |
|-|-|
| TEXT| Any text  |

<h3 id="stringfield">String Field</h3>

**FORMAT:** `TEXT`

| name | description |
|-|-|
| TEXT| Any text  |

<h3 id="table">Table</h3>

**Cannot be imported via importer**

<h3 id="timeperiod">Time Period</h3>

**FORMAT**: `(START;END)`

| name | description |
|-|-|
| START | the starttime as integer (can be negative for bc) |
| END  | the endtime as integer (can be negative for bc) needs to be bigger than start |

<h3 id="userlist">User List</h3>

**FORMAT**: `USER_ARRAY`

| name | description |
|-|-|
| USER_ARRAY | JSON encoded array containing a list of USER_OBJECTS  |
| USER_OBJECT | ? ]
