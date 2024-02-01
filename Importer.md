The importer is used to batch create entities using a `.csv` file. This page describes the setup of said file.

## Attribute Type Formats

* <a href="#epoch">Epoch</a>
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


### Symboligy
+ ... - is a placeholder for various content
+ \[...\] - Stand for optional syntax, the squared brackets should be ignored
+ [... ⟳] - Stands for an expression that can be repeated indefinetly



<h3 id="epoch">Epoch</h3>

**FORMAT**: `(START|END|CONCEPT)`

| name | description |
|-|-|
| START | the starttime as integer (can be negative for bc) |
| END  | the endtime as integer (can be negative for bc) needs to be bigger than start|
| CONCEPT | the string of the concept uri |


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

**FORMAT:** `TEXT[|TEXT ⟳]`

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

**FORMAT**: `(START|END)`

| name | description |
|-|-|
| START | the starttime as integer (can be negative for bc) |
| END  | the endtime as integer (can be negative for bc) needs to be bigger than start |

<h3 id="userlist">User List</h3>

**FORMAT**: `[[USEROBJ[, USEROBJ ⟳]]`

| name | description |
|-|-|
| USEROBJ | ? |
