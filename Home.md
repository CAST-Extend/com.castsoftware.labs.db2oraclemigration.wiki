Welcome to the com.castsoftware.labs.db2oraclemigration wiki!

>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

# Introduction
This extension adds support for **DB2** .sql , *.java , *.properties file, shell and perl scripts.
It manages the following aspects:
* Create property for the code line to address the modified specification of DB2 to Oracle 
* Application reference pattern  ***.sql** ,***.java** , ***.properties**, shell and perl files
* Reference pattern  pre-defined in  xml config  file  of the extension. 

Support for Db2 ..**.sql files
Reference pattern pre-defined in  XML config file Search tag of the extension. 

Support for ..**.java files
Reference pattern pre-defined in  XML config file javafileSearch tag of the extension. 
 
Support for ..**.properties, shell and perl files
Reference pattern pre-defined in xml config file propertiesfileSearch tag of the extension. 
  > Define the following in config 
* 	RegexPattern (Default)
* 	propertyname (pre-defined in the extension) 
* 	Rulename(pre-defined in the extension) 

It manages the following aspects:
* Create a property for following DB2 Ref in SQL code to help oracle code specification:
  - Modified Built-In functions between DB2 & Oracle
  - Modified Data Types  between DB2 & Oracle
    Modified language expressions between DB2 & Oracle
   

  
# In what situation should you install this extension?
This extension is a client-specific User community extension,  When your application needs DB2 to Oracle migration and has **.SQL** file especially need to capture a list of code lines that need to be refactored during migration progress and sizing.

## Use cases

This extension provides the following support:
* **Knowledge Discovery** : a green tick indicates that Impact Analysis within Enlighten is supported, as far as links accuracy permits
* **Sizing**: a green tick indicates that the quality model can measure technical sizes
* **Quality**: a green tick indicates that a minimum set of code Migration bookmark Rules category exists and needs manual attention.

| Knowledge Discovery | FP count  | Sizing | Quality |
|:-------------------:|:---------:|:------:|:-------:|
| ![](https://github.com/CAST-Extend/resourceALT/blob/master/check.png) | ![](https://github.com/CAST-Extend/resourceALT/blob/master/error.png) | ![](https://github.com/CAST-Extend/resourceALT/blob/master/error.png) | ![](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)| 


# DB2  versions compatibility

This extension is compatible with the following versions :

|  version   | Supported | Comment |
| -----------------------------|:---------:|:--------|
| IBM DB2 for LUW, z/OS and OS/400 11.x, 10.x, 9.x, 8.x and 7.x      |   ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)  |   |
| Oracle 19c, 18c, 12c and 11g     |   ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)  |   |

# CAST AIP compatibility

This extension is compatible with all AIP versions from 8.3.3 + and will be also in future versions.
It relies on Extension SDK API, and comes with its own AIP upgrade (backward compatible)

# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS2 & CSS3 | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)  |    ![Not Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/error.png)   |    ![Not Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/error.png)    | 

# Configuration instructions

Once registered (Manage Extension with Server Manager), this extension process .SQL Db2Oracle migration after analysis in Application unit.
![](https://github.com/CAST-Extend/com.castsoftware.labs.db2oraclemigration/master/ibmdb.png)

* Save settings


# Operation instructions

## Source preparation and analysis configuration instructions
Extension  will work  at application level (after all analyzers)


 
## Analysis Dependency 
    
    product SQL Analyzer >= 2.1.0
   

* Check Application Unit content
   ![](https://github.com/CAST-Extend/com.castsoftware.labs.db2oraclemigration/blob/master/log.png)
  * properties created will be reported in the log. The content will also reflect this.
    

# What results can you expect?
Support for oracle Db2 migration and code reference line
![](https://github.com/CAST-Extend/com.castsoftware.labs.db2oraclemigration/blob/master/dashboard.png)

## List of custom objects: 
None
## List of links between custom objects:
None
## Sample graphical view in Enlighten:
![](https://github.com/CAST-Extend/com.castsoftware.labs.db2oraclemigration/blob/master/fetchCapture.PNG)

## List of quality rules 
*  Built-in SQL Functions need to be refactored.
*  Converting SQL language elements variations from DB2 to oracle.
*  Datetime interval expressions need to be refactored.
*  Data Types variations  from DB2 to Oracle.
*  SELECT Statements from DB2 to Oracle need to be refactored.
*  CREATE TABLE statement from DB2 to Oracle need to be refactored


# Known issues

- None reported


# Limitations and potential enhancements
Dependency : SQL Analyzer, & JEE Analyzer and AIP 8.3.3
Limitation : Db2oraclemigration will scan db2 *.sql ,*.java , *.properties file only as per parse definition Xml file.

Below Db2oraclemigration file extension is for code reference and modernization support only.


# Versions

## Version 2.3.0 Release Notes
*  First public version

## Version 2.3.1 Release Notes
*  Rules and property attached to specific sql script object instead of source file.

## Version 2.3.2 Release Notes
*  Removed distribution parameters  in metric files

## Version 2.5.1 Release Notes
*  Added Java file and properties file search.

## Version 2.5.2 Release Notes
*  Property display bug fixed.

## Version 2.5.3 Release Notes
*  Patterns kept same for all the searches.

## Version 2.5.4 Release Notes
*  Support of shell and perl scripts.

## Version 2.5.5 Release Notes
*  Only SQL.PROPERTIES files are scanned.

## Version 2.5.6 Release Notes
*  Fixed few bugs