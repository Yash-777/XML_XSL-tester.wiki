Welcome to the XSL-tester wiki!

XSL Concat String: https://stackoverflow.com/questions/10395488/how-to-concat-a-string-to-xslvalue-of-select

```xml
<img>
  <xsl:attribute name="src"> <xsl:value-of select="concat(//your/xquery/path,'vmLogo.gif')"/>  </xsl:attribute>
</img>

<img src="{concat(//your/xquery/path,'vmLogo.gif')}" />
```

String Replace on Mactch and concat:

```xml
<Employee>
 <ver><dob>20/Aug</dob></ver>
 <ver><dob>20/Au</dob></ver>
 <ver><dob>20/Aug</dob></ver>
</Employee>

<?xml version="1.0" encoding="UTF-8" ?>
<xsl:transform xmlns:xsl="http://www.w3.org/1999/XSL/Transform" version="2.0">
    <xsl:output method="html" doctype-public="XSLT-compat" omit-xml-declaration="yes" encoding="UTF-8" indent="yes" />

    <xsl:template match="/">    
        <xsl:apply-templates/>
    </xsl:template>

    <xsl:template match="Employee">
    <EmployeeMain>
        <!-- <xsl:copy> <xsl:apply-templates select="@*|node()"/> </xsl:copy>-->
        
        <xsl:apply-templates select="ver"/>        
    </EmployeeMain> 
    </xsl:template>
    
    <xsl:template match="ver">
    <DOB_Main>
    <xsl:choose>
       <xsl:when test="(substring-after(dob/text(),'/')) = 'Aug'">
         <stringConcatReplace> <!-- https://stackoverflow.com/a/10396007/5081877 --> 
         <xsl:value-of select="concat(substring-before(dob/text(),'/'), '/O8')" />
         </stringConcatReplace>
       </xsl:when>
       <xsl:otherwise>
        <stringConcatReplace> <xsl:value-of select="dob/text()" /> </stringConcatReplace>
       </xsl:otherwise>
    </xsl:choose>
    </DOB_Main>
    </xsl:template>
</xsl:transform>


<EmployeeMain>
  <DOB_Main>
    <stringConcatReplace>20/O8</stringConcatReplace>
  </DOB_Main>
  <DOB_Main>
    <stringConcatReplace>20/Au</stringConcatReplace>
  </DOB_Main>
  <DOB_Main>
    <stringConcatReplace>20/O8</stringConcatReplace>
  </DOB_Main>
</EmployeeMain>
```