#### Transforming XML Data with XSLT <sup>[Oracle DOC](https://docs.oracle.com/javase/tutorial/jaxp/xslt/transformingXML.html)</sup>

The Extensible Stylesheet Language Transformations (XSLT) APIs can be used for many purposes. For example, with a sufficiently intelligent stylesheet, you could generate PDF or PostScript output from the XML data. But generally, XSLT is used to generate formatted HTML output, or to create an alternative XML representation of the data.

> XSL Transformer - XSLT Online Tool:

 * [XSLT Editor](http://www.stylusstudio.com/xslt-editor.html)
 * https://www.freeformatter.com/xsl-transformer.html#ad-output
 * https://xslttest.appspot.com/
 * https://www.online-toolz.com/tools/xslt-transformation.php

In this section, an XSLT transform is used to translate XML input data to XML output.

> Transformation API for XML

The package [`javax.xml.transform`](https://docs.oracle.com/javase/8/docs/api/javax/xml/transform/package-summary.html) defines the generic APIs for processing transformation instructions, and performing a transformation from source to result.
 * We use this API to write object contents into a file. We can convert `XML to PDF`, `XML to XML/HTML/text by applying XSLT` and `document to file`.

> [`How to apply xsl to xml in Java`](https://stackoverflow.com/a/5977906/5081877)
```java
public static void xsl(String inFilename, String outFilename, String xslFilename) {
    try {
        // Create transformer factory
        TransformerFactory factory = javax.xml.transform.TransformerFactory.newInstance();

        // Use the factory to create a template containing the xsl file
        Templates template = factory.newTemplates(new StreamSource(new FileInputStream(xslFilename)));

        // Use the template to create a transformer
        Transformer xformer = template.newTransformer();

        // Prepare the input and output files
        Source source = new StreamSource(new FileInputStream(inFilename));
        Result result = new StreamResult(new FileOutputStream(outFilename));

        // Apply the xsl file to the source file and write the result to the output file
        xformer.transform(source, result);
    } catch (FileNotFoundException e) {
    } catch (TransformerConfigurationException e) {
        // An error occurred in the XSL file
    } catch (TransformerException e) { // An error occurred while applying the XSL file
        SourceLocator locator = e.getLocator();
        System.out.println("Get location of error in input file :" +locator);
    }
}
```

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns:foo="http://www.foo.org/">
  <modelVersion>4.0.0</modelVersion>
  <MessageVersion val="1"/>
  <Identifier value-of="10" name="ID1"/>
  <foo:cd>
    <title>Empire Burlesque</title>
    <artist>Bob Dylan</artist>
  </foo:cd>

  <dependencies>
    <dependency>
        <groupId>javax.xml.soap</groupId>
        <artifactId>saaj-api</artifactId>
        <version>1.3.4</version>
    </dependency>
    <dependency>
        <groupId>javax.xml</groupId>
        <artifactId>jaxrpc-api</artifactId>
        <version>1.1</version>
    </dependency>
  </dependencies>
</project>
```

```xml
<?xml version="1.0"?>
<xsl:stylesheet xmlns:xsl="http://www.w3.org/1999/XSL/Transform" version="1.0"
  xmlns:foo="http://www.foo.org/" exclude-result-prefixes="foo xsl">
  
  <xsl:decimal-format name="de" decimal-separator=","
    grouping-separator="." />
  <xsl:output method="xml" indent="yes" />
  
  <xsl:decimal-format name="de" decimal-separator="," grouping-separator="." />
    
  <xsl:template match="/">
    <xsl:apply-templates />
  </xsl:template>
  
  <xsl:template match="project">
    <projectSample xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xmlns:foo="http://www.foo.org/">
        
      <revisionNumber>
        <xsl:value-of select="MessageVersion/@val" />
      </revisionNumber>      
            
      <version>
        <xsl:attribute name="ids">
          <xsl:value-of select="modelVersion" />
        </xsl:attribute>
      </version>
	  
      <xsl:if test="Identifier/@value-of!='7'">
        <View>
          <xsl:attribute name="name"><xsl:value-of select="Identifier/@name" /></xsl:attribute>
          <xsl:value-of select="Identifier/@value-of" />
        </View>
      </xsl:if>
	  
      <xsl:for-each select="foo:cd">
      <foo>
        <xsl:value-of select="title"/>
      </foo>
      </xsl:for-each>
	  
      <!-- their can be multiple parent tags, So use templates/for-each for parent also -->
      <xsl:apply-templates select="dependencies" />


    </projectSample>
  </xsl:template>
    
  <xsl:template match="dependencies">
    <dependencies>
    <xsl:apply-templates select="dependency" />
    </dependencies>
  </xsl:template>
  
  <xsl:template match="dependency">
    <dependency>  
    <!-- We can also use xsl:choose > when,Otherwise -->
    <xsl:value-of select="groupId" /> : <xsl:value-of select="artifactId" /> : <xsl:value-of select="version" /> 
    </dependency>
  </xsl:template>
</xsl:stylesheet>
```

---

```xml
<a>
  <b>
    <c1>cc</c1>
    <c2>cccc</c2>
  </b>
  <b>
    <c1>ccvv</c1>
    <c2>cccvvv</c2>
  </b>
</a>
<!-- =========================================================== -->

<xsl:for-each select="a">
  <a>
  <xsl:for-each select="b">
    <bb>
    <c1><xsl:value-of select="c1" /></c1>
    <c2>
      <xsl:value-of select="c1" />:<xsl:value-of select="c2" />
    </c2>
    </bb>
  </xsl:for-each>
  </a>
</xsl:for-each>

<xsl:for-each select="a">
  <a>
  <xsl:for-each select="b">
    <bb>
    <xsl:choose>
      <xsl:when test="c1='ccvv'">
        <c1><xsl:value-of select="c1" /></c1>
      </xsl:when>
      <xsl:otherwise>
        <c2>
          <xsl:value-of select="c1" />:<xsl:value-of select="c2" />
        </c2>
      </xsl:otherwise>
    </xsl:choose>
    </bb>
  </xsl:for-each>
  </a>
</xsl:for-each>
<!-- =========================================================== -->

<a>
  <bb>
    <c1>cc</c1>
    <c2>cc:cccc</c2>
  </bb>
  <bb>
    <c1>ccvv</c1>
    <c2>ccvv:cccvvv</c2>
  </bb>
</a>
<a>
  <bb>
    <c2>cc:cccc</c2>
  </bb>
  <bb>
    <c1>ccvv</c1>
  </bb>
</a>
```

----

XML Input:

```xml
<Employee>
 <name sirname="M">Yash</name>
 <age>30</age>
 <dob>20/Aug/1900</dob>
 <gender>Male</gender>
</Employee>
```

XSL Input:

```xml
<xsl:stylesheet version="1.0" xmlns:xsl="http://www.w3.org/1999/XSL/Transform"  exclude-result-prefixes="xsl">
  <xsl:output method="xml" encoding="UTF-8" indent="yes" />

  <xsl:template match="/">
    <xsl:apply-templates/>
  </xsl:template>

  <xsl:template match="Employee">
    <xsl:variable name="sameMonth" select="Aug"/>
    <Employee>
    <xsl:attribute name="level">1/Jr Dev</xsl:attribute>
      
      <name>
        <xsl:attribute name="first"> <xsl:value-of select="name/text()" />   </xsl:attribute>
        <xsl:attribute name="last">  <xsl:value-of select="name/@sirname" /> </xsl:attribute>
      </name>
      <age v="{age/text()}"/>
      <dob>
        <xsl:attribute name="date"> <xsl:value-of select="substring-before(dob/text(),'/')" />   </xsl:attribute>
        <xsl:attribute name="month"> <xsl:value-of select="(substring-before(substring-after(dob/text(),'/'), '/'))" />   </xsl:attribute>
        <xsl:attribute name="year"> <xsl:value-of select="(substring-after(substring-after(dob/text(),'/'), '/'))" />   </xsl:attribute>
        <xsl:attribute name="text"> <xsl:value-of select="dob/text()" />   </xsl:attribute>
      </dob>
      
      <xsl:choose>
       <xsl:when test="(substring-before(substring-after(dob/text(),'/'), '/')) = 'Aug'">
         <samemonth> true </samemonth>
       </xsl:when>
       <xsl:otherwise>
        <samemonth> false </samemonth>
       </xsl:otherwise>
       </xsl:choose>
       
      <xsl:if test="number((substring-before(dob/text(),'/')))  &gt;= 20">
        <sameDay> true </sameDay>
      </xsl:if>
    </Employee>
  </xsl:template>
</xsl:stylesheet>
```
Transformed XML:

```xml
<Employee level="1/Jr Dev">
  <name first="Yash" last="M"/>
  <age v="30"/>
  <dob date="20" month="Aug" year="1900" text="20/Aug/1900"/>
  <samemonth> true </samemonth>
  <sameDay> true </sameDay>
</Employee>
```

---

```xml
XML:
<Domain v="" codingScheme=""/>
<Domain v="" codingScheme="A01"/>
XSLT:
<xsl:if test="(Domain/@codingScheme != '')"> <!-- not(Domain/@codingScheme = '') -->
    <domain.mRID>
        <xsl:attribute name="codingScheme">
            <xsl:value-of select="Domain/@codingScheme" />
        </xsl:attribute>
        <xsl:value-of select="Domain/@v" />
    </domain.mRID>
</xsl:if>
<xsl:if test="(Domain/@codingScheme = '')">
    <domain.mRID codingScheme="A01">Domain_Code</domain.mRID>
</xsl:if>
Output XML:
<domain.mRID codingScheme="A01">Domain_Code</domain.mRID>
<domain.mRID codingScheme="A01"/>
```
