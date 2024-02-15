Welcome to the com.castsoftware.labs.cobol.crossusingdata wiki!
>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST Labs and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU Lesser General Public License v2.1.

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#AIPcompatibility)
- [Supported DBMS servers](#SupportedDBMS)
- [Configuration instructions](#Configuration)
- [Operation instructions](#Operation)
   - [Analysis processing](#Analysis)
   - [Checks to be performed upon analysis](#Checks)
- [What results can you expect?](#expect)
   - [List of links between custom objects](#links)
   - [Sample graphical view in Enlighten](#graphical)
- [Release Notes](#RN)

<a name="introduction"></a>
# Introduction 
This extension helps track data sharing by creating links between Cobol Data items used in multiple sub-programs called by the same main program.
It will create recursive REFER links between the matching Cobol Data items in the sub-programs.   

<a name="situation"></a>
# In what situation should you install this extension?
When your application contains COBOL programs executing CALL USING statements and in situations where you need to understand the data being shared in sub-programs.

<a name="AIPcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with all AIP versions 8.3.52 and above. And will be also in future versions.   
It has been tested with AIP 8.3.54.   
It requires com.castsoftware.mainframe extension version 1.2.2-funcrel or later.

It relies on Extension SDK.

<a name="SupportedDBMS"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS 3 | CSS 4| PostgreSQL 10+ on Linux|
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 


<a name="Configuration"></a>
# Configuration instructions

Once registered, this extension is integrated to the normal process of CAST Analysis.  

Configuration requirements: 
- The "Save data and links to sections and paragraphs" option has to be selected in the Mainframe Analysis Configuration as depicted below
- Note that "Save data found in copybooks" is not needed.

![Required analysis option "Data to generate"](https://github.com/joseartero/com.castsoftware.labs.cobol.callusingdata/blob/c09f81158b9a2f5cb6511419c502beb093f3671b/MainframeAnalysisOptions.png)

<a name="Operation"></a>
# Operation instructions

<a name="preparation"></a>
## Source preparation and analysis configuration instructions

Perform a normal Mainframe Analyzers analysis.   

<a name="Analysis"></a>
## Analysis processing

At End of the analysis, the Extension Point "End Application" is launched.   

<a name="Checks"></a>
## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described below:   
Application Extension log : check for any syntax error (Python Traceback) and report on number of links created.

![Sample log with correct execution and links found]
Running plugin com.castsoftware.labs.cobol.crossusingdata...
##################################################################
Populating work tables...
(1/5)
(2/5)
(3/5)
(4/5)
(5/5)
*******************************
About to create 26874 link(s)
*******************************
Creating links...
Done.
##################################################################
Done running plugin com.castsoftware.labs.cobol.crossusingdata.

<a name="expect"></a>
# What results can you expect?
New links will be created.

<a name="links"></a>
## List of links between custom objects
| link type       | Caller type     | Callee type     | Comment                                                         | 
| ----------------|:----------------|:----------------|:----------------------------------------------------------------|
| REFER           | COBOL Data      | COBOL Data      |  Recursive REFER link between the matching Cobol Data defined in the Linkage Section of the sub-programs |

<a name="graphical"></a>
## Sample graphical view in Enlighten

![Sample graphical view showing the referencing and referenced data](https://github.com/CAST-Extend/com.castsoftware.labs.cobol.callusingdata/blob/c2426cd191d903e40c3cadf647b4f84a5c13c3ed/LinksCreatedView.png)  

<a name="RN"></a>
# Release Notes

## Version 1.0.0 Release Notes
* Initial version