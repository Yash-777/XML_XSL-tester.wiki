#### [XSLT Transformations](https://docs.microsoft.com/en-us/dotnet/standard/data/xml/xslt-transformations)

> XSL Template

```xml
<?xml version="1.0" encoding="UTF-8"?>
<xsl:transform xmlns:xsl="http://www.w3.org/1999/XSL/Transform" version="2.0">
  <xsl:output method="html" doctype-public="XSLT-compat" omit-xml-declaration="yes" encoding="UTF-8" indent="yes" />
  <xsl:template match="/">
    <xsl:apply-templates />
  </xsl:template>
  
  <!-- <xsl:template match="Employee"> -->
  <!-- <xsl:copy> <xsl:apply-templates select="@*|node()"/> </xsl:copy>-->
</xsl:transform>
```

> [XPath Functions](https://docs.microsoft.com/en-us/previous-versions/dotnet/netframework-4.0/ms256138(v=vs.100))

XSL Concat String, [stackoverflow example](https://stackoverflow.com/questions/10395488/how-to-concat-a-string-to-xslvalue-of-select)

```xml
<img> <xsl:attribute name="src"> <xsl:value-of select="concat(//your/xquery/path,'vmLogo.gif')"/> </xsl:attribute> </img>

<img src="{concat(//your/xquery/path,'vmLogo.gif')}" />
```

[substring-after()](https://docs.microsoft.com/en-us/previous-versions/dotnet/netframework-4.0/ms256455(v=vs.100)), [concat()](https://docs.microsoft.com/en-us/previous-versions/dotnet/netframework-4.0/ms256123(v=vs.100)) ,[String concat stackoverflow example](https://stackoverflow.com/questions/10395488/how-to-concat-a-string-to-xslvalue-of-select)

```
string substring-after(string, string)
string substring-before(string, string)

string concat(string, string, string*)
```

```xml
<!-- XML -->
<Employee>
 <ver><dob>20/Aug</dob></ver>
 <ver><dob>20/Au</dob></ver>
 <ver><dob>20/Aug</dob></ver>
</Employee>

<!-- XML Transformer -->
<EmployeeMain>
  <DOB_Main> <stringConcatReplace>20/O8</stringConcatReplace> </DOB_Main>
  <DOB_Main> <stringConcatReplace>20/Augs</stringConcatReplace> </DOB_Main>
</EmployeeMain>

<!-- XSL -->
<xsl:template match="Employee">
<EmployeeMain>
  <xsl:apply-templates select="ver" />
</EmployeeMain>
</xsl:template>
<xsl:template match="ver">
<DOB_Main>
  <xsl:choose>
    <xsl:when test="(substring-after(dob/text(),'/')) = 'Aug'">
      <stringConcatReplace> <xsl:value-of select="concat(substring-before(dob/text(),'/'), '/O8')" /> </stringConcatReplace>
    </xsl:when>
    <xsl:otherwise>
      <stringConcatReplace> <xsl:value-of select="dob/text()" /> </stringConcatReplace>
    </xsl:otherwise>
  </xsl:choose>
</DOB_Main>
</xsl:template>
```

------

Function [starts-with()](https://docs.microsoft.com/en-us/previous-versions/dotnet/netframework-4.0/ms256174(v=vs.100))

[Example of Starts-with and substring](https://stackoverflow.com/questions/12508566/xsl-if-test-starts-with)

```
boolean starts-with(string, string)
```

```xml
<!--  XML -->
<Employee>
 <ver><dob>20/Aug</dob></ver>
 <ver><dob>Aug/20</dob></ver>
 <ver><dob>20/Augs</dob></ver>
 <ver><dob>Au/20</dob></ver>
</Employee>

<!-- XML Transformed -->
<EmployeeMain>
  <stringConcatAfter>20/O8</stringConcatAfter>
  <stringConcatBefore>08/20</stringConcatBefore>
  <stringConcatAfter>20/Augs</stringConcatAfter>
  <stringConcatBefore>Au/20</stringConcatBefore>
</EmployeeMain>

<!-- XSL -->
<xsl:template match="Employee">
<EmployeeMain>
  <xsl:for-each select="ver">
    <xsl:variable name="strCheck" select="dob/text()" />
    <xsl:if test="(starts-with(substring-before($strCheck,'/'), 'A'))">
      <xsl:choose>
        <xsl:when test="(substring-before($strCheck,'/')) = 'Aug'">
          <stringConcatBefore> <xsl:value-of select="concat('08/', substring-after($strCheck,'/'))" /> </stringConcatBefore>
        </xsl:when>
        <xsl:otherwise>
          <stringConcatBefore> <xsl:value-of select="$strCheck" /> </stringConcatBefore>
        </xsl:otherwise>
      </xsl:choose>
    </xsl:if>
    <xsl:if test="not(starts-with(substring-before($strCheck,'/'), 'A'))">
      <xsl:choose>
        <xsl:when test="(substring-after($strCheck,'/')) = 'Aug'">
          <stringConcatAfter> <xsl:value-of select="concat(substring-before($strCheck,'/'), '/O8')" /> </stringConcatAfter>
        </xsl:when>
        <xsl:otherwise>
          <stringConcatAfter> <xsl:value-of select="$strCheck" /> </stringConcatAfter>
        </xsl:otherwise>
      </xsl:choose>
    </xsl:if>
  </xsl:for-each>
</EmployeeMain>
</xsl:template>
```

> [Check string condition and replace the value](http://xsltransform.net/jyptUtU)

```xml
<!-- XML -->
<Employee>
 <ver><id>8505_ CODE)</id><version>1</version></ver>
 <ver><id>8505_2</id><version>2</version></ver>
</Employee>

<!-- XML Transformed -->
   <version><code>8505_1</code></version>
   <version><code>8505_2</code></version>
</EmployeeMain>

<!-- XSL -->
<xsl:template match="Employee">
<EmployeeMain>
  <xsl:apply-templates select="ver" />
</EmployeeMain>
</xsl:template>
<xsl:template match="ver">
<version>
<xsl:variable name="versionCheck" select="id/text()" />
<xsl:variable name="versionCode" select="version/text()" />
  <xsl:choose>
    <xsl:when test="(substring-after($versionCheck,'_')) = ' CODE)'">
      <code> <xsl:value-of select="concat(substring-before($versionCheck,'_'), concat('_', $versionCode))" /> </code>
    </xsl:when>
    <xsl:otherwise>
      <code> <xsl:value-of select="$versionCheck" /> </code>
    </xsl:otherwise>
  </xsl:choose>
</version>
</xsl:template>
```

> regular Expression with replace funciton [post](https://stackoverflow.com/a/31007215/5081877)

```xml
<!-- Input --> <t>a_35345_0_234_345_666_888</t>
<!-- output --><t>a_234_0_234_345_666_888</t>

<xsl:template match="/">
    <t><xsl:value-of select='replace(., "(.*?)_\d+(.*)", "$1_234$2")'/></t>
</xsl:template>

<!-- Input --> <t>20210216_A01_8591824038505_ CODE)</t>
<!-- output --><t>20210216_A01_8591824038505_1</t>
<xsl:template match="/">
    <t><xsl:value-of select='replace(., "^(.*?)_(.*?)_(.*?)_(.*?)$", "$1_$2_$3_1")'/></t>
</xsl:template>
```

> [string-replace-all](https://stackoverflow.com/a/10528912/5081877)

```xml
<!-- XML -->
<temp>
  <t>20210216_A01_8591824038505_ CODE)</t>
  <version>1</version>
</temp>
<!--  XML Transformed -->
<code>20210216_A01_8591824038505_1</code>

<!-- XSL -->
<xsl:template match="/temp">

<xsl:variable name="strVal" select="t/text()" />
<xsl:variable name="replaceCompare" select="' CODE)'" />
<xsl:variable name="replaceWithStr" select="version/text()" />

<xsl:variable name="myVariable ">
  <xsl:call-template name="string-replace-all">
    <xsl:with-param name="text" select="$strVal" />
    <xsl:with-param name="replace" select="$replaceCompare" />
    <xsl:with-param name="by" select="$replaceWithStr" />
  </xsl:call-template>
</xsl:variable>

<code> <xsl:value-of select="$myVariable" /> </code>

</xsl:template>


<xsl:template name="string-replace-all">
  <xsl:param name="text" />
  <xsl:param name="replace" />
  <xsl:param name="by" />
  <xsl:choose>
    <xsl:when test="contains($text, $replace)">
      <xsl:value-of select="substring-before($text,$replace)" />
      <xsl:value-of select="$by" />
      <xsl:call-template name="string-replace-all">
        <xsl:with-param name="text" select="substring-after($text,$replace)" />
        <xsl:with-param name="replace" select="$replace" />
        <xsl:with-param name="by" select="$by" />
      </xsl:call-template>
    </xsl:when>
    <xsl:otherwise>
      <xsl:value-of select="$text" />
    </xsl:otherwise>
  </xsl:choose>
</xsl:template>
```

> [substring-before-last](https://stackoverflow.com/a/1119666/5081877) `image_thumbnail.jpg`