
> [xslt-string-replace](https://stackoverflow.com/questions/3067113/xslt-string-replace/10528912#10528912) - [recursive funtion Online](http://xsltransform.net/bFum1Q9/2)

output:
```xml
<p>image~jpg</p>
<p>image.09.07.11~jpg</p>
<p>image~gif</p>
<p>image with spaces~jpg</p>
<p>image  with  irregular    spaces~jpg</p>
<p>image.jpg.again~jpg</p>
```

xsl transformer:
```xsl
<?xml version="1.0" encoding="UTF-8"?>
<xsl:stylesheet xmlns:xsl="http://www.w3.org/1999/XSL/Transform" version="1.0">
  <xsl:output method="xml" indent="yes" />
  <xsl:template match="/">
    <xsl:text>XSLT Standard Library: https://stackoverflow.com/questions/3067113/xslt-string-replace</xsl:text>
    <p>
      <xsl:call-template name="image_thumbnail">
        <xsl:with-param name="filename" select="'image.jpg'" />
      </xsl:call-template>
    </p>
    <p>
      <xsl:call-template name="image_thumbnail">
        <xsl:with-param name="filename" select="'image.09.07.11.jpg'" />
      </xsl:call-template>
    </p>
    <p>
      <xsl:call-template name="image_thumbnail">
        <xsl:with-param name="filename" select="'image.gif'" />
      </xsl:call-template>
    </p>
    <p>
      <xsl:call-template name="image_thumbnail">
        <xsl:with-param name="filename" select="'image with spaces.jpg'" />
      </xsl:call-template>
    </p>
    <p>
      <xsl:call-template name="image_thumbnail">
        <xsl:with-param name="filename" select="'image  with  irregular    spaces.jpg'" />
      </xsl:call-template>
    </p>
    <p>
      <xsl:call-template name="image_thumbnail">
        <xsl:with-param name="filename" select="'image.jpg.again.jpg'" />
      </xsl:call-template>
    </p>
  </xsl:template>
  <xsl:template name="image_thumbnail">
    <xsl:param name="filename" />
    <xsl:param name="saperator" />
    <xsl:choose>
      <xsl:when test="contains($filename, $saperator)">
        <xsl:variable name="before" select="substring-before($filename, $saperator)" />
        <xsl:variable name="after" select="substring-after($filename, $saperator)" />
        <xsl:choose>
          <xsl:when test="contains($after, $saperator)">
            <xsl:variable name="recursive">
              <!-- <xsl:variable name="resursiveSaperator" select="$saperator" /> -->
              <xsl:call-template name="image_thumbnail">
                <xsl:with-param name="filename" select="$after" />
                <xsl:with-param name="saperator" select="'.'" />
                <!--
   Error at xsl:call-template on line 55 
  Too many nested template or function calls. The stylesheet may be looping.
  at xsl:call-template name="image_thumbnail" (#55)         
            -->
              </xsl:call-template>
            </xsl:variable>
            <xsl:value-of select="concat($before, $saperator, $recursive)" />
          </xsl:when>
          <xsl:otherwise>
            <xsl:value-of select="concat($before, '~', $after)" />
          </xsl:otherwise>
        </xsl:choose>
      </xsl:when>
      <xsl:otherwise>
        <xsl:value-of select="$filename" />
      </xsl:otherwise>
    </xsl:choose>
  </xsl:template>
</xsl:stylesheet>
```

----

output: [online](http://xsltransform.net/bFum1Q9/1)
```xml
<?xml version="1.0" encoding="utf-8"?>XSLT : https://stackoverflow.com/questions/3067113/xslt-string-replace<p>image.2horses.jpg-png.xml<br/>
   <before>image</before>
   <after>2horses.jpg.png.xml</after>
</p>
<br/>before and after Last:<br/>
<p>   <beforeLast>image.2horses.jpg-png</beforeLast></p>
<p>   <afterLast>xml</afterLast>   </p>
<p>   <BeforeAfterLast/>        </p>
```

```xml
<?xml version="1.0" encoding="UTF-8"?>
<xsl:stylesheet xmlns:xsl="http://www.w3.org/1999/XSL/Transform" version="1.0">
  <xsl:output method="xml" encoding="utf-8" indent="yes" />
  <!-- indent No- Single line, YES- XML format
  http://xsltransform.net/bFum1Q9
  -->
  <xsl:template match="/">
  <xsl:text>XSLT : https://stackoverflow.com/questions/3067113/xslt-string-replace</xsl:text>
    <xsl:variable name="filename" select="'image.2horses.jpg-png.xml'" />
    <p>
    <xsl:value-of select="$filename" />
    <br />
    <xsl:variable name="string1" select="'image.2horses.jpg.png.xml'" />
    <xsl:variable name="string2" select="'.'" />
    <before>
    <xsl:value-of select="substring-before($string1, $string2)" />
    </before>
    <after>
    <xsl:value-of select="substring-after($string1, $string2)" />
    </after>
    </p><br />
    
    <xsl:text>before and after Last:</xsl:text><br />
    <p>
    <xsl:variable name="beforeLast">
      <xsl:call-template name="substring-before-last">
        <xsl:with-param name="text" select="$filename" />
        <xsl:with-param name="chars" select="'.'" />
      </xsl:call-template>
    </xsl:variable>
    <beforeLast>
      <xsl:value-of select="$beforeLast" />
    </beforeLast>
    </p>
    
    <p>
    <xsl:variable name="afterLast">
      <xsl:call-template name="substring-after-last">
        <xsl:with-param name="text" select="$filename" />
        <xsl:with-param name="char" select="'.'" />
      </xsl:call-template>
    </xsl:variable>
    <afterLast>
      <xsl:value-of select="$afterLast" />
    </afterLast>
    </p>
    
    <p>
    <xsl:variable name="BeforeAfterLast">
      <xsl:call-template name="substring_before_after_last">
        <xsl:with-param name="filename" select="$filename" />
        <xsl:with-param name="saperator" select="'.'" />
      </xsl:call-template>
    </xsl:variable>
    <BeforeAfterLast>
      <xsl:value-of select="BeforeAfterLast" />
    </BeforeAfterLast>
    </p>
  </xsl:template>
  
<xsl:template name="substring_before_after_last">
<xsl:param name="filename"/>
<xsl:param name="saperator" />
<xsl:choose>
<xsl:when test="contains($filename, $saperator)">
    <xsl:variable name="before" select="substring-before($filename, $saperator)"/>
	<xsl:variable name="after" select="substring-after($filename, $saperator)"/>
	<xsl:choose>
	<xsl:when test="contains($after, $saperator)">
    <xsl:value-of select="$after"/>
		<xsl:variable name="recursive">
			<xsl:call-template name="substring_before_after_last">
			<xsl:with-param name="filename" select="$after"/>
			<xsl:with-param name="saperator" select="$saperator"/>
			</xsl:call-template>
		</xsl:variable>
		<xsl:value-of select="concat($before, $saperator, $recursive)"/>
	</xsl:when>
	<xsl:otherwise>
		<xsl:value-of select="concat($before, '_', $after)"/>
	</xsl:otherwise>
	</xsl:choose>
</xsl:when>
<xsl:otherwise>
	<xsl:value-of select="$filename"/>
</xsl:otherwise>
</xsl:choose>
</xsl:template>

  <xsl:template name="substring-after-last">
    <xsl:param name="text" />
    <xsl:param name="char" />
    <xsl:choose>
      <xsl:when test="contains($text, $char)">
        <xsl:variable name="last" select="substring-after($text, $char)" />
        <xsl:choose>
          <xsl:when test="contains($last, $char)">
            <xsl:call-template name="substring-after-last">
              <xsl:with-param name="text" select="$last" />
              <xsl:with-param name="char" select="$char" />
            </xsl:call-template>
          </xsl:when>
          <xsl:otherwise>
            <xsl:value-of select="$last" />
          </xsl:otherwise>
        </xsl:choose>
      </xsl:when>
      <xsl:otherwise>
        <xsl:value-of select="$text" />
      </xsl:otherwise>
    </xsl:choose>
  </xsl:template>
  <xsl:template name="substring-before-last">
    <xsl:param name="text" />
    <xsl:param name="chars" />
    <xsl:choose>
      <xsl:when test="string-length($text) = 0" />
      <xsl:when test="string-length($chars) = 0">
        <xsl:value-of select="$text" />
      </xsl:when>
      <xsl:when test="contains($text, $chars)">
        <xsl:call-template name="substring-before-last-aux">
          <xsl:with-param name="text" select="$text" />
          <xsl:with-param name="chars" select="$chars" />
        </xsl:call-template>
      </xsl:when>
      <xsl:otherwise>
        <xsl:value-of select="$chars" />
      </xsl:otherwise>
    </xsl:choose>
  </xsl:template>
  <xsl:template name="substring-before-last-aux">
    <xsl:param name="text" />
    <xsl:param name="chars" />
    <xsl:choose>
      <xsl:when test="string-length($text) = 0" />
      <xsl:when test="contains($text, $chars)">
        <xsl:variable name="after">
          <xsl:call-template name="substring-before-last-aux">
            <xsl:with-param name="text" select="substring-after($text, $chars)" />
            <xsl:with-param name="chars" select="$chars" />
          </xsl:call-template>
        </xsl:variable>
        <xsl:value-of select="substring-before($text, $chars)" />
        <xsl:if test="string-length($after) &gt; 0">
          <xsl:value-of select="$chars" />
          <xsl:copy-of select="$after" />
        </xsl:if>
      </xsl:when>
      <xsl:otherwise />
    </xsl:choose>
  </xsl:template>
  <xsl:template name="subst">
    <xsl:param name="text" />
    <xsl:param name="replace" />
    <xsl:param name="with" />
    <xsl:choose>
      <xsl:when test="string-length($replace) = 0">
        <xsl:value-of select="$text" />
      </xsl:when>
      <xsl:when test="contains($text, $replace)">
        <xsl:variable name="before" select="substring-before($text, $replace)" />
        <xsl:variable name="after" select="substring-after($text, $replace)" />
        <xsl:value-of select="$before" />
        <xsl:value-of select="$with" />
        <xsl:call-template name="subst">
          <xsl:with-param name="text" select="$after" />
          <xsl:with-param name="replace" select="$replace" />
          <xsl:with-param name="with" select="$with" />
        </xsl:call-template>
      </xsl:when>
      <xsl:otherwise>
        <xsl:value-of select="$text" />
      </xsl:otherwise>
    </xsl:choose>
  </xsl:template>
</xsl:stylesheet>
```


----

[Online](http://xsltransform.net/948FSM5/4)

Input
```xml
<Employee>
<eid>20210511_A01_8591824038505_ CODE)</eid>
 <ver> <id>8591824038505_ALPIQ - BU (NO CODE)</id>
 <input>8505_ CODE)</input>
 <output>8591824027707</output>
 </ver>
 <ver> <id>8591824038505_8591824027707</id>
 <input>8505_2</input>
 <output>_ALPIQ - BU (NO CODE)1</output>
 </ver>
 <ver> <id>ALPIQ - BU (NO CODE)_8591824038505</id>
 <input>8505_ CODE)</input>
 <output>ALPIQ - BU (NO CODE)</output>
 </ver>
</Employee>
<!--
8591824038505 - 1234567890123
 CODE) - 123456
-->
```
Output:
```xml
<!DOCTYPE html
  PUBLIC "XSLT-compat">
<EmployeeMain>XSLT Standard Library:http://xsltsl.sourceforge.net/idStaticReplaceText:
   <idStaticReplaceText>123456</idStaticReplaceText>
   <afterLast></afterLast>
   <beforeLast></beforeLast>
   <replacedValue>_123456</replacedValue>
   <idText length="0"></idText>
   <idText_temp length="1">_</idText_temp>
   <codereplace>_123456</codereplace>
   <version>ID:
      <id>1234567890123</id>
      <replacedValue2>8591824038505_1234567890123</replacedValue2>
      <replacedValue3>8591824027707</replacedValue3>
      <idStaticReplaceTextOut>8591824027707</idStaticReplaceTextOut>
   </version>
   <version>ID:
      <id>1234567890123</id>
      <replacedValue2>8591824038505_8591824027707</replacedValue2>
      <replacedValue3>1234567890123</replacedValue3>
      <idStaticReplaceTextOut>_1</idStaticReplaceTextOut>
   </version>
   <version>ID:
      <id>1234567890123</id>
      <replacedValue2>1234567890123_8591824038505</replacedValue2>
      <replacedValue3>1234567890123</replacedValue3>
      <idStaticReplaceTextOut></idStaticReplaceTextOut>
   </version>
</EmployeeMain>
```

XSL Transformer
```xml
<?xml version="1.0" encoding="UTF-8"?>
<xsl:transform xmlns:xsl="http://www.w3.org/1999/XSL/Transform" version="2.0">
  <xsl:output method="html" doctype-public="XSLT-compat" omit-xml-declaration="yes" encoding="UTF-8" indent="yes" />
  <xsl:template match="Employee">
    <EmployeeMain>
      <xsl:text>XSLT Standard Library:http://xsltsl.sourceforge.net/</xsl:text>
      <xsl:variable name="idText" select="idStaticReplaceText/text()" />
      <xsl:variable name="idStaticReplaceText" select="'123456'" />
      <xsl:text>idStaticReplaceText:</xsl:text>
      <idStaticReplaceText>
        <xsl:value-of select="$idStaticReplaceText" />
      </idStaticReplaceText>
      <xsl:variable name="afterLast">
        <xsl:call-template name="substring-after-last">
          <xsl:with-param name="text" select="$idText" />
          <xsl:with-param name="char" select="'_'" />
        </xsl:call-template>
      </xsl:variable>
      <afterLast>
        <xsl:value-of select="$afterLast" />
      </afterLast>
      <xsl:variable name="beforeLast">
        <xsl:call-template name="substring-before-last">
          <xsl:with-param name="text" select="$idText" />
          <xsl:with-param name="chars" select="'_'" />
        </xsl:call-template>
      </xsl:variable>
      <beforeLast>
        <xsl:value-of select="$beforeLast" />
      </beforeLast>
      <xsl:variable name="replacedValue">
        <xsl:call-template name="custom_replacer">
          <xsl:with-param name="idText" select="$idText" />
          <xsl:with-param name="splitBy" select="'_'" />
          <xsl:with-param name="idStaticReplaceText" select="$idStaticReplaceText" />
        </xsl:call-template>
      </xsl:variable>
      <replacedValue>
        <xsl:value-of select="$replacedValue" />
      </replacedValue>
      <!-- Replace Apphabatic-Chars with empty and then check length before and after to conform that string 
contains non-numeric chars [alpha-numeric chars] -->
      <idText>
        <xsl:attribute name="length">
          <xsl:value-of select="string-length($idText)" />
        </xsl:attribute>
        <xsl:value-of select="$idText" />
      </idText>
      <!-- <xsl:variable name="idText_temp" select="replace($idText, '[^0-9_]', '')" /> -->
      <xsl:variable name="idText_temp_last" select="replace($afterLast, '[^0-9_]', '')" />
      <xsl:variable name="idText_temp" select="concat(concat($beforeLast, '_'), $idText_temp_last)" />
      <!-- <xsl:variable name="idText_temp" select='replace($idText, "^(.*?)_(.*?)_(.*?)_([^.\d+])$", "$1_$2_$3_$4")' /> -->
      <!-- replace(<string>, '[^a-zA-Z0-9]', '') -->
      <idText_temp>
        <xsl:attribute name="length">
          <xsl:value-of select="string-length($idText_temp)" />
        </xsl:attribute>
        <xsl:value-of select="$idText_temp" />
      </idText_temp>
      <xsl:choose>
        <xsl:when test="string-length($idText) = string-length($idText_temp)">
          <code>
            <xsl:value-of select="$idText" />
          </code>
        </xsl:when>
        <xsl:otherwise>
          <codereplace>
            <xsl:value-of select="concat(concat($beforeLast, '_'), $idStaticReplaceText)" />
          </codereplace>
        </xsl:otherwise>
      </xsl:choose>
      <xsl:apply-templates select="ver" />
    </EmployeeMain>
  </xsl:template>
  <xsl:template match="ver">
    <version>
      <xsl:variable name="id" select="'1234567890123'" />
      <xsl:text>ID:</xsl:text>
      <id>
        <xsl:value-of select="$id" />
      </id>
      <xsl:variable name="emp_id" select="id/text()" />
      <xsl:variable name="emp_id_temp" select="replace($emp_id, '[^0-9_]', '')" />
      <xsl:if test="(starts-with($emp_id_temp, '_'))">
        <replacedValue2>
          <xsl:value-of select="concat($id,$emp_id_temp)" />
        </replacedValue2>
      </xsl:if>
      <xsl:if test="not(starts-with($emp_id_temp, '_'))">
        <xsl:variable name="replacedValue2">
          <xsl:call-template name="custom_replacer">
            <xsl:with-param name="idText" select="$emp_id" />
            <xsl:with-param name="splitBy" select="'_'" />
            <xsl:with-param name="idStaticReplaceText" select="$id" />
          </xsl:call-template>
        </xsl:variable>
        <replacedValue2>
          <xsl:value-of select="$replacedValue2" />
        </replacedValue2>
      </xsl:if>
      <xsl:variable name="emp_output" select="output/text()" />
      <xsl:variable name="replacedValue3">
        <xsl:call-template name="custom_check">
          <xsl:with-param name="idText" select="$emp_output" />
          <xsl:with-param name="idStaticReplaceText" select="$id" />
        </xsl:call-template>
      </xsl:variable>
      <replacedValue3>
        <xsl:value-of select="$replacedValue3" />
      </replacedValue3>
      <idStaticReplaceTextOut>
        <xsl:value-of select="replace($emp_output, '[^0-9_]', '')" />
      </idStaticReplaceTextOut>
      <!--
<xsl:variable name="versionCode" select="output/text()" />
  <xsl:choose>
    <xsl:when test="(substring-after(input/text(),'_')) = ' CODE)'">
      <code> <xsl:value-of select="concat(substring-before(input/text(),'_'), concat('_', $versionCode))" /> </code>
    </xsl:when>
    <xsl:otherwise>
      <code> <xsl:value-of select="input/text()" /> </code>
    </xsl:otherwise>
  </xsl:choose>
-->
    </version>
  </xsl:template>
  <xsl:template name="substring-after-last">
    <xsl:param name="text" />
    <xsl:param name="char" />
    <xsl:choose>
      <xsl:when test="contains($text, $char)">
        <xsl:variable name="last" select="substring-after($text, $char)" />
        <xsl:choose>
          <xsl:when test="contains($last, $char)">
            <xsl:call-template name="substring-after-last">
              <xsl:with-param name="text" select="$last" />
              <xsl:with-param name="char" select="$char" />
            </xsl:call-template>
          </xsl:when>
          <xsl:otherwise>
            <xsl:value-of select="$last" />
          </xsl:otherwise>
        </xsl:choose>
      </xsl:when>
      <xsl:otherwise>
        <xsl:value-of select="$text" />
      </xsl:otherwise>
    </xsl:choose>
  </xsl:template>
  <xsl:template name="substring-before-last">
    <xsl:param name="text" />
    <xsl:param name="chars" />
    <xsl:choose>
      <xsl:when test="string-length($text) = 0" />
      <xsl:when test="string-length($chars) = 0">
        <xsl:value-of select="$text" />
      </xsl:when>
      <xsl:when test="contains($text, $chars)">
        <xsl:call-template name="substring-before-last-aux">
          <xsl:with-param name="text" select="$text" />
          <xsl:with-param name="chars" select="$chars" />
        </xsl:call-template>
      </xsl:when>
      <xsl:otherwise>
        <xsl:value-of select="$chars" />
      </xsl:otherwise>
    </xsl:choose>
  </xsl:template>
  <xsl:template name="substring-before-last-aux">
    <xsl:param name="text" />
    <xsl:param name="chars" />
    <xsl:choose>
      <xsl:when test="string-length($text) = 0" />
      <xsl:when test="contains($text, $chars)">
        <xsl:variable name="after">
          <xsl:call-template name="substring-before-last-aux">
            <xsl:with-param name="text" select="substring-after($text, $chars)" />
            <xsl:with-param name="chars" select="$chars" />
          </xsl:call-template>
        </xsl:variable>
        <xsl:value-of select="substring-before($text, $chars)" />
        <xsl:if test="string-length($after) &gt; 0">
          <xsl:value-of select="$chars" />
          <xsl:copy-of select="$after" />
        </xsl:if>
      </xsl:when>
      <xsl:otherwise />
    </xsl:choose>
  </xsl:template>
  <xsl:template name="subst">
    <xsl:param name="text" />
    <xsl:param name="replace" />
    <xsl:param name="with" />
    <xsl:choose>
      <xsl:when test="string-length($replace) = 0">
        <xsl:value-of select="$text" />
      </xsl:when>
      <xsl:when test="contains($text, $replace)">
        <xsl:variable name="before" select="substring-before($text, $replace)" />
        <xsl:variable name="after" select="substring-after($text, $replace)" />
        <xsl:value-of select="$before" />
        <xsl:value-of select="$with" />
        <xsl:call-template name="subst">
          <xsl:with-param name="text" select="$after" />
          <xsl:with-param name="replace" select="$replace" />
          <xsl:with-param name="with" select="$with" />
        </xsl:call-template>
      </xsl:when>
      <xsl:otherwise>
        <xsl:value-of select="$text" />
      </xsl:otherwise>
    </xsl:choose>
  </xsl:template>
  <xsl:template name="custom_replacer">
    <xsl:param name="idText" />
    <xsl:param name="splitBy" />
    <xsl:param name="idStaticReplaceText" />
    <!--      
<xsl:variable name="idText" select="idStaticReplaceText/text()" />
<xsl:variable name="idStaticReplaceText" select="'123456'" />
-->
    <xsl:variable name="afterLast">
      <xsl:call-template name="substring-after-last">
        <xsl:with-param name="text" select="$idText" />
        <xsl:with-param name="char" select="$splitBy" />
      </xsl:call-template>
    </xsl:variable>
    <xsl:variable name="beforeLast">
      <xsl:call-template name="substring-before-last">
        <xsl:with-param name="text" select="$idText" />
        <xsl:with-param name="chars" select="$splitBy" />
      </xsl:call-template>
    </xsl:variable>
    <xsl:variable name="idText_temp_last" select="replace($afterLast, '[^0-9_]', '')" />
    <xsl:variable name="idText_temp" select="concat(concat($beforeLast, $splitBy), $idText_temp_last)" />
    <xsl:choose>
      <xsl:when test="string-length($idText) = string-length($idText_temp)">
        <xsl:value-of select="$idText" />
      </xsl:when>
      <xsl:otherwise>
        <xsl:value-of select="concat(concat($beforeLast, '_'), $idStaticReplaceText)" />
      </xsl:otherwise>
    </xsl:choose>
  </xsl:template>
  <xsl:template name="custom_check">
    <xsl:param name="idText" />
    <xsl:param name="idStaticReplaceText" />
    <xsl:variable name="idText_temp" select="replace($idText, '[^0-9]', '')" />
    <xsl:choose>
      <xsl:when test="string-length($idText) = string-length($idText_temp)">
        <xsl:value-of select="$idText" />
      </xsl:when>
      <xsl:otherwise>
        <xsl:value-of select="$idStaticReplaceText" />
      </xsl:otherwise>
    </xsl:choose>
  </xsl:template>
</xsl:transform>
```

----

