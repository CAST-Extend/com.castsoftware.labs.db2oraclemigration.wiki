***

Welcome to the com.castsoftware.labs.db2oraclemigration wiki!

>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license



# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#aipcompatibility)
- [Supported DBMS servers](#supporteddbms)
- [Configuration instructions](#configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#analysis)
   - [Checks to be performed upon analysis](#checks)
- [What results can you expect?](#expect)
   - [List of custom objects](#objects)
   - [List of links between custom objects](#links)
   - [Sample graphical view in Enlighten](#graphical)
   - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#limitations)
- [Release Notes](#rn)


# Introduction
This extension adds support for **Db2** .sql , *.java , *.properties file and Cobol Sql queries/
It manages the following aspects:
* Create property for the code line to address the modified specification of DB2 to oracle 
* Application reference pattern  ***.sql** ,***.java** , ***.properties**, shell and perl files, cobol sql queries.
* Reference patterns are pre-defined in `parsedefine.xml` available at the root of the extension.

Details of pre-defined reference patterns:   

Support for Db2 ..**.sql files
Reference pattern pre-defined in `<Search>` tag of the extension. 

Support for ..**.java files   
Reference pattern pre-defined in `<javafileSearch>` tag of the extension. 

Support for ..**.properties and shell files    
Reference pattern pre-defined in `<propertiesfileSearch>` tag of the extension. 

Support for ..**.COBOL and JCL SQL Queris
Reference pattern pre-defined in `<cobSearch>` tag of the extension. 

  > Define the following in config 
* 	RegexPattern (Default)
* 	propertyname (pre-defined in the extension) 
* 	Rulename(pre-defined in the extension) 

It manages the following aspects:
* Create a property for following Db2 Ref in SQL code to help Oracle code specification:
  - Modified Built-In functions between Db2 & Oracle 
  - Modified Data Types  between Db2 & Oracle 
  - Modified language expressions between Db2 & Oracle 
   

<a name="situation"></a>

# In what situation should you install this extension?
This extension is a client-specific User community extension, to be used when application needs Db2 to Oracle migration.  
The analysis results provides the code lines that need to be refactored during migration process.     
By default, these results are available as rules violations in CAST AIP Engineering Dashboard.  
Potentially these results can be extracted to Excel or other formats for further consumption.       

<a name="use-cases"></a>

## Use cases

This extension provides the following support:
* **Knowledge Discovery** : a green tick indicates that Impact Analysis within Enlighten is supported, as far as links accuracy permits
* **Sizing**: a green tick indicates that the quality model can measure technical sizes
* **Quality**: a green tick indicates that a minimum set of code Migration bookmark Rules category exists and needs manual attention.

| Knowledge Discovery | FP count  | Sizing | Quality |
|:-------------------:|:---------:|:------:|:-------:|
| ![](https://github.com/CAST-Extend/resourceALT/blob/master/check.png) | ![](https://github.com/CAST-Extend/resourceALT/blob/master/error.png) | ![](https://github.com/CAST-Extend/resourceALT/blob/master/error.png) | ![](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)| 


<a name="use-cases"></a>


# DB2  versions compatibility

This extension is compatible with the following versions :

|  version   | Supported | Comment |
| -----------------------------|:---------:|:--------|
| IBM Db2 for LUW, z/OS and OS/400 11.x, 10.x, 9.x, 8.x and 7.x      |   ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)  |   |
| oracle 13.x, 12.x, 11.x, 10.x and 9.x     |   ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)  |   |

<a name="aipcompatibility"></a>


# CAST AIP compatibility

This extension is compatible with all AIP versions from 8.3.3 + and will be also in future versions.
It relies on Extension SDK API, and comes with its own AIP upgrade (backward compatible)   

<a name="supporteddbms"></a>


# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):


| CAST AIP release       | CSS3 | CSS4 | PG on Linux|
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 

<a name="configuration"></a>


# Configuration instructions

Once registered (Manage Extension with Server Manager), this extension process .SQL Db2oracle migration after analysis in Application unit.

* Save settings

<a name="operation"></a>


# Operation instructions

<a name="preparation"></a>


## Source preparation and analysis configuration instructions
Extension  will work  at application level (after all analyzers)


 <a name="analysis"></a>

## Analysis Dependency 
    
    product SQL Analyzer >= 2.1.0
   
<a name="checks"></a>


* Check Application Unit content
   ![](https://github.com/CAST-Extend/com.castsoftware.labs.db2oraclemigration/blob/master/log.png)
  * properties created will be reported in the log. The content will also reflect this.
    

<a name="expect"></a>

# What results can you expect?
Support for oracle Db2 migration and code reference line
![](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.labs.db2oraclemigration/master/dashboard.png)

<a name="objects"></a>


## List of custom objects: 
None

<a name="links"></a>


## List of links between custom objects:
None

<a name="graphical"></a>

## Sample graphical view in Enlighten:
![](https://github.com/CAST-Extend/com.castsoftware.labs.db2oraclemigration/blob/master/fetchCapture.PNG)

<a name="rules"></a>


## List of quality rules 
*  Built-in SQL Functions need to be refactored.
*  Converting SQL language elements variations from DB2 to oracle.
*  Datetime interval expressions need to be refactored.
*  Data Types variations  from DB2 to oracle.
*  SELECT Statements from DB2 to oracle need to be refactored.
*  CREATE TABLE statement from DB2 to oracle need to be refactored


# Known issues

<a name="knownIssues"></a>

- None reported


# Limitations and potential enhancements
Dependency : SQL Analyzer , Mainframe Analyzers, SHELL Analyzer & JEE Analyzer and AIP 8.3.3
Limitation : Db2oraclemigration will scan db2 *.sql ,  *.java , *.properties  only.   

<a name="rn"></a>
# Release Notes

## Version 1.0.0 Release Notes

## Version 2.5.7 Release Notes
Added support to Cobol SQL Queries

## Version 2.5.8 Release Notes
Improved processing efficiency

## Version 2.5.9 Release Notes
Added Linux Compatibility