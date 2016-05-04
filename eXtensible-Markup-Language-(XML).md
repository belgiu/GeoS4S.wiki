eXtensible Markup Language

**XML Overview**

XML in a markup language used to store, transport and exchange data between organizations and systems. The main characteristics of this markup lanaguage are:
* it is extensible: the users can define their own tags
* it is a standard defined by the World Wide Web Consortium (W3C)
* it is used to transport the data, not to vizualize it

**XML Declaration**

The XML declaration provides a parser with the required information about the key charateristics of an XML document. The specification of the XML declaration is not mandatory, but, if defined, it needs to have the following syntax:
<?xml version="1.0" encoding="UTF-8" standalone="no" ?>
* XML version: refers to the version of the XML standard
* XML encoding: refers to the character encoding used in the document (e.g. UTF-8, UTF-16 etc.)
* Standalone attribute of the declaration can take two values, namely 'yes' if the XML document does not depend on any external resource and 'no', if the XML document relies on external resources. Please note that the default value of 'standalone' is 'no'

**XML Tags**

To explan the XML tags, elements and attributes, we will make use of the following XML example:

<?xml version="1.0" encoding="UTF-8" standalone="no" ?>
<Cities>
 <City>
  <Name>Salzburg</Name>
 </City>
</Cities>

There are three types of tags:
* starting tag

**XML Elements**

**XML Attributes**

**XML Comments**

**XML Schema**

**XML Validation**