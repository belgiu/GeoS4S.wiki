eXtensible Markup Language

**XML Overview**

XML in a markup language used to store, transport and exchange data between organizations and systems. The main characteristics of this markup lanaguage are:
* it is extensible: the users can define their own tags
* it is a standard defined by the World Wide Web Consortium (W3C)
* it is used to transport the data, not to vizualize them

**XML Declaration**

The XML declaration provides a parser with the required information about the key charateristics of an XML document. The specification of the XML declaration is not mandatory, but, if defined, it needs to have the following syntax:
`<?xml version="1.0" encoding="UTF-8" standalone="no" ?>`
* XML version: refers to the version of the XML standard
* XML encoding: refers to the character encoding used in the document (e.g. UTF-8, UTF-16 etc.)
* Standalone attribute of the declaration can take two values, namely 'yes' if the XML document does not depend on any external resource and 'no', if the XML document relies on external resources. Please note that the default value of 'standalone' is 'no'

**XML Tags**

To explan the XML tags, elements and attributes, we will make use of the following XML example:

`<?xml version="1.0" encoding="UTF-8" standalone="no" ?>`
`<Cities>`
 `<City>`
 `<Name>Vienna</Name>`
`</City>`
</Cities>`

There are three types of tags:
* **start tag**: `<Cities>, <City> and <Name>` are start tags
* **end tag**: `</Cities>, </City> and </Name>` are end tags
* **content** : Salzburg is the content of the <City> tag
* **empty tag**: if an XML element (the element defined by the start and end tag) does not contain any content, then we deal with a so called empty tag. Please note that there are two ways for representing an empty element: either `<City></City> or <City />`

When defining XML tags, the following rules have to be considers:

* **tags are case-sensitive**: for example the `<City>Salzburg</City>` element is correctly defined, whereas `<City>Salzburg</city>`is not correctly defined 
* **XML tags have to be closed in the proper order**: in the example provided above, the <City> element has to be closed before closing the <Cities> element

**XML Elements**

The XMl elements have a name and can also contains attributes used to define the properties of an element and to distinguish between elements with the same name. For example, we can group the cities of the world in european and asian cities, by defining an attribute called `category` for the `<City> element`. The attributes are defined following this syntax `name = "value"`, keeping in mind that the value can be in double or single quotes. Coming back to our previous XML example, we can define the attribute `"name"` with the value `"european cities" ` and `"asian cities"` for the `<City>` element. In this way we can categorize the worldwide cities without having to define different elements for different city category.

`<?xml version="1.0" encoding="UTF-8" standalone="no" ?>
<Cities>
 <City category="european cities">
 <Name>Vienna</Name>
 <City category="asian cities">
 <Name>Almaty</Name>
</City>
</Cities>`

 If more than one attribute is defined for an XML element, then the attributes are separated by white spaces. 

As we have already discussed about rules which applies to tags, it is important to mention additional rules which apply to the XML elements:
* an element name can contain any alphanumeric characters, including some punctuation mark such as hyphen (-), under-score (_) and period
* as already mentioned when explaining the XML tags, the names of the XML elements are case sensitive

**XML Comments**
The XML comments have the following syntax:`<!-------Your comment----->`
**XML Schema**

**XML Validation**