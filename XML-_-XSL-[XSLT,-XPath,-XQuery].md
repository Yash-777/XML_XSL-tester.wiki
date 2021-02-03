An XSL file describes how to display an XML document of a given type
XSL consists of the follwing
 * **XSLT**   - a language for transforming XML documents.
 * **XPath**  - a language for navigating in XML documents.
 * **XQuery** - a language for querying XML documents.

#### XSL Transformer - XSLT <sup>[freeformatter.com](https://www.freeformatter.com/xsl-transformer.html)</sup>

XSLT is used to transform XML document from one form to another form. XSLT uses Xpath to perform matching of nodes to perform these transformation . The result of applying XSLT to XML document could be an another XML document, HTML, text or any another document from technology prespective.

```xml
Structure of a XML Doc              Structure of a XSL Doc
<?xml version="1.0"                 <?xml version="1.0"
    encoding="ISO-8859-1"?>             encoding="ISO-8859-1"?>
<?xml-stylesheet type="text/xsl"    <xsl:stylesheet version="1.0"
    href="w3School.xsl" ?>              xmlns:xsl="http://www.w3.org/1999/XSL/Transform">
                                    
<root_element>                      <!-- Series of template that match items in the source
  <chile_element>                   tree and define the content to placed in the result tree -->
                                    <xsl:template match="/root_element">
  </chile_element>                  
</root_element>                     </xsl:template>
```

> XML with XSLT results Transformed XML <sup>[youtube](https://www.youtube.com/watch?v=BujLy71JY1k)</sup>

XML File: [`http://www.xmlspy.com/` redirects to `https://www.altova.com/`]
```xml
<?xml version="1.0" encoding="ISO-8859-1"?>
<!-- This XML file does not appear to have any style information associated with it. The document tree is shown below. -->
<!-- Browser URI: file:///F:/Yash/XSLT_XML/w3School.xml -->
<?xml-stylesheet href="w3School.xsl" type="text/xsl" ?> <!-- Applying style -->

<catalog xmlns:foo="http://www.foo.org/" xmlns:bar="http://www.bar.org">
    <foo:cd>
        <title>Empire Burlesque</title>
        <artist>Bob Dylan</artist>
        <country>USA</country>
        <company>Columbia</company>
        <price>10.90</price>
        <bar:year>1985</bar:year>
    </foo:cd>
</catalog>
```
XSL File:
```xsl
<?xml version="1.0" encoding="ISO-8859-1"?>
<xsl:stylesheet version="1.0" xmlns:xsl="http://www.w3.org/1999/XSL/Transform"
    xmlns:foo="http://www.foo.org/" xmlns:bar="http://www.bar.org">

<xsl:template match="/catalog">
  <html>
  <body>
  <h2>My CD Collection</h2>
    <table border="1">
      <tr bgcolor="#9acd32">
        <th>Title</th> <th>Artist</th> <th>Country</th> <th>Company</th> <th>Price</th> <th>Year</th>
      </tr>
      
      <xsl:apply-templates select="foo:cd" />
      
    </table>
  </body>
  </html>
</xsl:template>
<xsl:template match="foo:cd">
    <tr>
        <td><xsl:value-of select="title"/></td>
        <td><xsl:value-of select="artist"/></td>
        <td><xsl:value-of select="country"/></td>
        <td><xsl:value-of select="company"/></td>
        <td><xsl:value-of select="price"/></td>
        <td><xsl:value-of select="bar:year"/></td>
      </tr>
</xsl:template>

</xsl:stylesheet>
```