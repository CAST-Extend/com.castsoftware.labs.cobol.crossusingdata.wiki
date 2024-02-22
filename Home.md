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
   - [List of links](#links)
   - [Sample graphical view in Imaging Viewer](#graphical)
- [Release Notes](#RN)

<a name="introduction"></a>
# Introduction 
This extension helps track data sharing by creating links between shared Cobol Data items used in sub-programs called by the same main program.
It will create recursive REFER links between the matching sub-program Cobol Data items.   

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
"Run extensions after analysis" log : check for any syntax error (Python Traceback) and report on number of links created.

![Sample log with correct execution and links found](https://github.com/CAST-Extend/com.castsoftware.labs.cobol.crossusingdata/blob/c6d83f14f0f52aad165c875185adc019af0b54dc/LogOutput.png)

<a name="expect"></a>
# What results can you expect?
New links will be created.

<a name="links"></a>
## List of links
| link type       | Caller type     | Callee type     | Comment                                                         | 
| ----------------|:----------------|:----------------|:----------------------------------------------------------------|
| REFER           | COBOL Data      | COBOL Data      |  Recursive REFER links between same-name Cobol Data defined in the Linkage Section of the 2 sub-programs and only if the Cobol Data item is actually referenced inside the program |

<a name="graphical"></a>
## Sample graphical view in Imaging Viewer

The extension will create the recursive Refer links only if the Cobol Data is declared in the linkage section.
Also, it will not create the recursive Refer links if the Cobol Data is not used/referenced in its program (no ACCESS link): this behavior avoids creating useless Refer links.
The example below illustrates the results: 
- the DD data items are linked by the extension because they are part of the linkage section and are used/referenced (ACCESS link) in their respective programs, both call by the same PROGX main program 
- the D data items are not linked by the extension because they are not used/referenced (no ACCESS link)

![Sample graphical view showing the links created by the extension](https://github.com/CAST-Extend/com.castsoftware.labs.cobol.crossusingdata/blob/7019bff540f8c523fb0ffb9789f6725c5fff9c68/ImagingView.png)  

<a name="RN"></a>
# Release Notes

## Version 1.0.0 Release Notes
* Initial version