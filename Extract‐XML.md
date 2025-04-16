### Description

Extract-XML transforms XML files using a provided XSLT stylesheet and loads the resulting data into a staging schema in Lakehouse. 

The XSLT logic is embedded via the ActivitySettings parameter, allowing for flexible parsing and formatting of XML structures. It also supports structured ingestion of XML content stored in Lakehouse file paths.

### Parameters
* SourceSettings: Source file settings in JSON format such as Source Directory location in Data Lake, source file name, row separator, First row as header, escape character

   > Example: `'{"Directory" : "unittest/XML", "File" : "xmlTest.xml"}'`

* TargetSettings = Settings for destination table such as Schema Name, write mode in JSON format

   > Example: `'{"TableName" : "xmlTest","SchemaName" : "dbo", "mode":"overwrite" }'`

* SourceConnectionSettings = JSON settings for source connection, it could be SFTP, database, web, API, storage blob. If not provided, it defaults to NULL.

  > Example: `none`

* SinkConnectionSettings = JSON settings for destination connection, it could be SFTP, database, etc. If not provided, it defaults to NULL.

  > Example: `none`

* ActivitySettings = JSON Settings for archiving file after extract is finished such as dedupe to only store unique file, archive directory location in data lake. If not provided, it defaults to NULL.

  > Example: `'''<xsl:stylesheet version="1.0" xmlns:xsl="http://www.w3.org/1999/XSL/Transform">
  <xsl:output method="text" encoding="UTF-8"/>
  <xsl:template match="/data">
    <xsl:text>"Name","Email","Grade","Age"&#10;</xsl:text>
    <xsl:apply-templates select="student"/>
  </xsl:template>
  <xsl:template match="student">
	<xsl:text>"</xsl:text>
    <xsl:value-of select="@name"/>
    <xsl:text>","</xsl:text>
    <xsl:value-of select="email"/>
    <xsl:text>","</xsl:text>
    <xsl:value-of select="grade"/>
    <xsl:text>","</xsl:text>
    <xsl:value-of select="age"/>
    <xsl:text>"&#10;</xsl:text>
  </xsl:template>
</xsl:stylesheet>
'''`

* LineageKey = Auto generated lineage key by the framework for audit trail of source file

  > Example: `'055E2BF9-A092-4C2B-ADBA-806B3EE7F156'`

