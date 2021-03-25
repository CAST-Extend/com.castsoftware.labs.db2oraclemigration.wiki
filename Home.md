Skip to content
Search or jump to…

Pull requests
Issues
Marketplace
Explore
 
@CastNatesan 
CAST-Extend
/
com.castsoftware.labs.db2oraclemigration
2
0
0
Code
Issues
Pull requests
Actions
Projects
Wiki
Security
Insights
Settings
Editing Home
Home
    
Edit mode: 
Markdown
Welcome to the com.castsoftware.labs.Gosu wiki!

>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

# Introduction
This extension adds support for **Gosu** .gs file.
It manages the following aspects:
* Create objects and links for the following 
* Parse ***.gs**  file
It manages the following aspects:
* Create objects and links for the following Gosu specification:
  - @package, 
  - @uses, 
  - @class, 
  - @interface, 
  - @method, 
  - @function, 
  - @property, 
  - @Static variable
  
# In what situation should you install this extension?
This extension is client specific User community extension,  When your  application uses **Gosu**, and has **.gs** file especially need to capture listed objects and links.

## Use cases

This extension provides the following support:
* **Knowledge Discovery** : a green tick indicates that Impact Analysis within Enlighten is supported, as far as links accuracy permits
* **Function Points (transactions)**: a green tick indicates that OMG Function Point counting and Transaction Risk Index are supported
* **Sizing**: a green tick indicates that the quality model can measure technical sizes
* **Quality**: a green tick indicates that a minimum set of Quality Rules exists

| Knowledge Discovery | FP count  | Sizing | Quality |
|:-------------------:|:---------:|:------:|:-------:|
| ![](https://github.com/CAST-Extend/resourceALT/blob/master/check.png) | ![](https://github.com/CAST-Extend/resourceALT/blob/master/error.png) | ![](https://github.com/CAST-Extend/resourceALT/blob/master/error.png) | ![](https://github.com/CAST-Extend/resourceALT/blob/master/error.png)| 


# Gosu  versions compatibility

This extension is compatible with following versions of Spring Integration:

| Gosu version   | Supported | Comment |
| -----------------------------|:---------:|:--------|
| Gosu 1.7+      |   ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)  |   |

# CAST AIP compatibility

This extension is compatible with all AIP versions from 8.3.3 + and will be also in future versions.
It relies on Extension SDK API, and comes with its own AIP upgrade (backward compatible)

# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS2 | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)  |    ![Not Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/error.png)   |    ![Not Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/error.png)    | 

# Configuration instructions

Once registered (Manage Extension with Server Manager), this extension need manual add UA analysis unit  to  process  gosu analysis.
![](https://github.com/CAST-Extend/com.castsoftware.labs.gosu/blob/master/gosuconfigpng.png)

* Save settings


# Operation instructions

## Source preparation and analysis configuration instructions
none.       
the extension will work both at analysis level (during UA analysis) as well as at application level (after all analyzers)


## Analysis processing
Gosu
Analysis will be conducted as follow:       
* The UA analyzer will run on the selected source code, and Gosu extension will be called to process the basic Gosu language types.
  * 
## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described above:
  * Errors should be fixed.
  * Warning messages should be explained or fixed        
Following Warning message is harmless (and expected): you should ignore them         
> Warning	MODULMSG ; Job execution	<a message ...>         

* Check Analysis Unit content
  * Objects created will be reported in the log. The AU content will also reflect this.
    
Sample AU content:
![](https://github.com/CAST-Extend/com.castsoftware.labs.gosu/blob/master/gosudeploy.png)

# What results can you expect?

Custom objects will be created in Analysis Service as follow:

## List of custom objects
| ID              | icon     | Custom object type                | 
| ----------------|:--------:|:----------------------------------|
| _**2077004**_   |          | Gosu Package                      |
| _**2077005**_   |          | Gosu uses                         |
| _**2077006**_   |          | Gosu class                        |
| _**2077007**_   |          | Gosu interface                    |
| _**2077008**_   |          | Gosu constructors method          |
| _**2077009**_   |          | Gosu function                     |
| _**2077010**_   |          | Gosu property                     |
| _**2077011**_   |          | Gosu variable                     |
                      


## List of links between custom objects
| link type       | Caller type     | Callee type     | Comment                                                         | 
| ----------------|:----------------|:----------------|:----------------------------------------------------------------|
| calllink        | Gosu Package    |  Gosu uses        |                       |
| calllink        | Gosu Package    |  Gosu class       |                       |
| calllink        | Gosu Package    |  Gosu interface   |                       |
| calllink        | Gosu class      |  Gosu method      |                       |
| calllink        | Gosu class      |  Gosu function    |                       |



## Sample graphical view in Enlighten

![](https://github.com/CAST-Extend/com.castsoftware.labs.gosu/blob/master/Gosuenpic.png)


## List of quality rules 

none


# Known issues

- none reported


# Limitations and potential enhancements

Limitation  Gosu *.gs file only

Below Gosu file extension are not supported by current extension.

•	Program (.gsp files)
•	Enhancement (*.gsx files)
•	Template (*.gst files)


# Versions

## Version 1.0.0 Release Notes
*  First public version


Edit message
Write a small message here explaining this change. (Optional)
© 2021 GitHub, Inc.
Terms
Privacy
Security
Status
Docs
Contact GitHub
Pricing
API
Training
Blog
About
