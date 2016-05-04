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

`> <?xml version="1.0" encoding="UTF-8" standalone="no" ?>`
`> <Cities>`
`>  <City>`
`>  <Name>Vienna</Name>`
`> </City>`
`> </Cities>`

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

> `<?xml version="1.0" encoding="UTF-8" standalone="no" ?>
> <Cities>
>  <City category="european cities">
>  <Name>Vienna</Name>
>  <Country>Austria</Country>
>  </City>
>  </Cities>
>  <Cities>
>  <City category="asian cities">
>  <Name>Almaty</Name>
>  <Country>kazakhstan</Country>
> </City>
> </Cities>`

 If more than one attribute is defined for an XML element, then the attributes are separated by white spaces. 

As we have already discussed about rules which applies to tags, it is important to mention additional rules which apply to the XML elements:
* an element name can contain any alphanumeric characters, including some punctuation mark such as hyphen (-), under-score (_) and period
* as already mentioned when explaining the XML tags, the names of the XML elements are case sensitive

**XML Comments**
The XML comments have the following syntax:`<!-------Your comment----->`

**XML Namespace**

A namespaced is defined using a reserved attribute, namely the `"xmlns"` followed by the namespace prefix such as `xmlns:geos4s`. By defining this prefix, all XML elements have to start using this prefix: e.g. `<geos4s:City>`. As you already knwow, an attribute consists of a name and the value of that attribute. Therefore, the `xmlns:geos4s` attribute is followed by a user defined value, which in this particular case is an Unique Resource Identifier (URL) used to uniquely identify the XML document: e.g. `xmlns:geos4s="www.geos4s.com/xml/tutorial"`. Going back to our XML example, we can add this namespace and change the whole XML document accordingly:

> > `<?xml version="1.0" encoding="UTF-8" standalone="no" ?>
> > <geos4s:Cities **xmlns:geos4s="www.geos4s.com/xml/tutorial"**>
> >  <geos4s:City category="european cities">
> >  <geos4s:Name>Vienna</geos4s:Name>
> >  <geos4s:Country>Austria</geos4s:Country>
> >  </geos4s:City>
> >  </geos4s:Cities>
> >  <geos4s:Cities>
> >  <geos4s:City category="asian cities">
> >  <geos4s:Name>Almaty</geos4s:Name>
> >  <geos4s:Country>kazakhstan</geos4s:Country>
> > </geos4s:City>
> > </geos4s:Cities>`

We discuss a lot about namepsace, but why do we actually need them? A namespace is actually a mechanism for either assigning elements and attributes to a specific group or to concatenate in the same XML document XML elements which have the same name, but they refer to different things. 

**XML Schema**
The structure and the content (elements, attributes and data types) of an XML document is defined by a schema. The existence of a schema assures consistency when defining an XML document. Consider that you are working in the city planning domain and you want to store data on cities using the same properties used by your colleagues from other city planning departments, you need a solution to fullfill this consistency requirement.  The easiest way to do that is to define a schema which specifies the properties of cities. An XML schema is commonly known as XML Schema Definition (XSD). An` xsd `file starts with schema declaration `<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema">` which is placed after a classic XML declaration as explained in the XML declaration section above: `<?xml version="1.0" encoding="UTF-8"?>`. In the next step, we have to define the  elements, attributes and datatypes. Going back to the cities XML example, we have to define the following element: `cities, city, name` and the attribute `category` together with the datatype. Please have a look at the schema provided below:

 `<?xml version="1.0" encoding="UTF-8"?>
 <xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema" xmlns:geos4s="www.geos4s.com/xml/tutorial" elementFormDefault="qualified">
 <xs:element name="cities"/>
 <xs:attribute name="category" type="xs:string"/> 
 <xs:element name="city">
    <xs:complexType>
        <xs:sequence>
          <xs:element name="name" type="xs:string" />
           <xs:element name="country" type="xs:string" />
        </xs:sequence>
    </xs:complexType>
</xs:element>
 </xs:schema>`
You can easily see that there are two types of elements. The so-called simple type such as the `cities` element, an the complex type such as the `city`element which is defined as a sequence of several simple elements such as `name` and `country`. Please keep in mind that the sequence defined in the schema has to be preserved when defining the XML document: e.g. you cannot define country element before the name element. 

You can also see that we defined a namespance for the schema, namely the `xmlns:xs="http://www.w3.org/2001/XMLSchema"` and all elements of the defined schema start with the `xs` name. 

When we define a complex element, we can use either using the `sequence` compositor as explained above, or by using `choice `element or `all` element. When we use the `choice` element, it means that only one of the sub-element can be defined in the XML document. If we use `all` compositor, it means that we can use all sub-elements defined for a complex type element and the order in which the sub-elements are defined is not important (compared to the `sequence` compositor, where the order is very important).

**XML Validation**

When you create your own XML document you have to be sure that it is well-formed (it adheres to the syntax rules defined in the XML specification: e.g. XML tags are case-sensitive) and it is valid (if adheres to the rules defined by the xsd file). There are several ways to valide an XML document: either using one of the existing online XML schema validators such as the one available [here](http://www.xmlforasp.net/SchemaValidator.aspx), by using desktop software such as Notepad++ or by developing your own schema validator:)
