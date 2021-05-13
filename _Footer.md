XSLT Standard Library <sup>[Version 1.2.1](http://xsltsl.sourceforge.net/)</sup>: The [XSLT](http://www.w3.org/Style/XSL) Standard Library, xsltsl, provides the XSLT developer with a set of XSLT templates for commonly used functions

```xml
<xsl:output method="xml" doctype-public="XSLT-compat" omit-xml-declaration="yes" encoding="UTF-8" indent="yes" />

<xsl:text>Print text on `xsl:output`</xsl:text>

<xsl:variable name="returnValueHolder">
  <xsl:call-template name="function">
	<xsl:with-param name="param1" select="'String1'" />
	<xsl:with-param name="param2" select="'String2'" />
  </xsl:call-template>
</xsl:variable>
<returnValueHolderEle> <xsl:value-of select="$returnValueHolder" /> </returnValueHolderEle>

<xsl:template name="function">
<xsl:param name="param1"/>
<xsl:param name="param2" />
<xsl:choose>
<xsl:when test="contains($param1, $param2)">
    <xsl:value-of select="$returnValue"/>
</xsl:when>
<xsl:otherwise>
	<xsl:value-of select="$returnValue"/>
</xsl:otherwise>
</xsl:choose>
</xsl:template>
```