Welcome to the com.castsoftware.uc.nsdk.ua wiki!

>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#AIPcompatibility)
- [Supported DBMS servers](#SupportedDBMS)
- [Supported NS-DK versions](#SupportedNSL)
- [Supported Use cases](#usecases)
- [Configuration instructions](#Configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#Analysis)
   - [Checks to be performed upon analysis](#Checks)
- [What results can you expect?](#expect)
   - [List of object types](#objects)
   - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#Limitations)
- [Release Notes](#RNs)

<a name="introduction"></a>
# Introduction 
This extension provides all tools (extractor, processor, UA Profile, UI configuration and custom quality model) for **Nat System's language NS-DK**.   


<a name="situation"></a>
# In what situation should you install this extension?    
* When your application uses **NCL (**N**at System’s **C**ommand **L**anguage)** and built by **NS-DK** IDE.       
  

<a name="AIPcompatibility"></a>
# CAST AIP versions compatibility

Releases 1.0 to 1.1 are compatible with **AIP versions 6.0.0 to 6.3.x**    
They are **_not compatible_** with AIP versions 6.4.0 and above.   
 
Release 1.2.0 and above are compatible with **all AIP versions from 8.3.3** and above.    

<a name="SupportedDBMS"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS3 and CSS4 | Oracle | Microsoft |
| -----------------------|:-------------:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)  |    ![Not Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/error.png)   |    ![Not Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/error.png)    | 

<a name="SupportedNSL"></a>
# Supported NS-DK versions
| NS-DK Version              | Supported   | Comment             |
| -------------------------- | ----------- |  ------------------ |
| NS-DK 12.0                 | Likely*     |                     |
| NS-DK 11.0                 | Likely*     |                     |
| NS-DK 10.0                 | Likely*     |                     |
| NS-DK 8.0                  | Likely*     |                     |
| NS-DK 7.00                 | Yes         |                     |
| NS-DK 6.00                 | Yes         |                     |
| NS-DK 5.2.1 (5.0 SP2)      | Yes         |                     |
| NS-DK 3.02                 | Yes         |                     |
| NS-DK 1.60                 | Yes         |                     |
| NS-DK 1.53                 | Yes         |                     |

*Likely: given the stability of NSL language, the new releases of NS-DK are likely supported for the current scope of the UC extension. Only new syntaxes won't be supported.


<a name="usecases"></a>
# Use cases

This extension provides the following support:
* **Knowledge Discovery** : a green tick indicates that Impact Analysis within Enlighten &and KB with Imaging are supported, as far as links accuracy permit
* **Function Points (transactions)**: a green tick indicates that OMG Function Point counting and Transaction Risk Index are supported
* **Sizing**: a green tick indicates that the quality model can measure technical sizes
* **Quality**: a green tick indicates that a minimum set of Quality Rules exists

| Knowledge Discovery | FP count  | Sizing | Quality |
|:-------------------:|:---------:|:------:|:-------:|
| ![](https://github.com/CAST-Extend/resourceALT/blob/master/check.png) | ![](https://github.com/CAST-Extend/resourceALT/blob/master/check.png) | ![](https://github.com/CAST-Extend/resourceALT/blob/master/error.png) | ![](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)| 

<a name="Configuration"></a>
# Configuration instructions

none. This extension brings the UA Analyzer configuration required to analyse NSL source code.    


<a name="Operation"></a>
# Operation instructions

**Manage** the extension (ServMan) or **INCLUDE** the extension (AIP Console)     

The extension to download from **Extension Downloader** is the following:    
![Extension Downloader](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.nsdk.ua/main/ExtDownloader.png)  

The extension to manage in **Server Manager** is the following:    
![Server Manager NS-DK](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.nsdk.ua/main/ServerManagerNS-DK.png)  

<a name="preparation"></a>
## Source preparation and analysis configuration instructions

### Source code delivery instructions    

Provide the following source files with ASCII or UTF-8 encoding:  

|Source Code Type   | Required Extension |  Mandatory/Optional | Comments      |
| ----------------- | ------------------ |  ------------------ | ------------- |
| Nat System’s Command Language  | *.ncl   | Mandatory     | Can contain Function, Segment, Constant,...  |
| NS-DK Report                   | *.rep   | Mandatory     | Reports layout definition      | 
| NS-DK Variables                | *.var   | Mandatory     |                                | 
| NS-DK Screen                   | *.screen   | Optional   | Screen layout and code         | 
| Other source files             | any other extension| Optional | Ignored                  | 


### Source code preparation instructions
 
Run the preprocessor manually : 
* Ensure Perl runtime is accessible in the PATH, if not install it from [ActiveState web site](https://www.activestate.com/products/perl/)   
* Go to pre-processor subfolder (or copy that folders structure in a temp folder)   
* copy original source code in pre-processor\input folder   
* run go.bat   
* check log as well as pre-processor\output folder content   

Source code delivery and analysis configuration :
* Deliver source code (from pre-processor\output folder)  
* Create an Analysis Unit with language 'NSDK'

<Copy screen-shot of CAST MS and/or Console>


<a name="Analysis"></a>
## Analysis processing

Normal process : Run Analysis only or Take a snapshot 


<a name="Checks"></a>
## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described below:  
**Preprocessor log**       
**Universal Analyzer log**     

* Check the object inventory    
Using CAST-MS `View Analysis Unit content` feature, check that NDSK Program and other custom object types have been created and the number of ech type match the expectations.   

TODO : insert AU_content screen-shot from test env.   

<a name="expect"></a>
# What results can you expect?

## Enlighten Graphical View   
TODO : copy-paste a screen-shot of a Graphical View.   

## Dashboard results
Custom rules should have been enabled (provided the scope is not zero).   
At least all rules on main object types, NSDK Programs, NSDK Functions, NSDK Segment, ... should have been enabled.   

<a name="objects"></a>
## List of custom objects

| ID          | icon     | Custom object type    | ESQL |
| ------------|:--------:|:----------------------|:-----|
| 2800004 | <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.nsdk.ua/main/NSDK_NCLProgram.ICO" alt="NCL Program" width="32" height="32">          | NSDK_NCLProgram | Yes   |
| 2800005 |<img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.nsdk.ua/main/NSDK_NCLInstruction.ICO" alt="NCL Instruction" width="32" height="32"> |  NSDK_NCLInstruction |  Yes   | 
| 2800006 |<img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.nsdk.ua/main/NSDK_NCLFunction.ICO" alt="NCL Function" width="32" height="32"> |  NSDK_NCLFunction |  Yes   |
| 2800007 | <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.nsdk.ua/main/NSDK_NCLSegment.ICO" alt="NCL Segment" width="32" height="32"> |  NSDK_NCLSegment |    
| 2800008 | <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.nsdk.ua/main/NSDK_NCLSegmentField.ICO" alt="NCL Segment Field" width="32" height="32"> |  NSDK_NCLSegmentField |   |    
| 2800009 | <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.nsdk.ua/main/NSDK_NCLFunctionColumn.ICO" alt="NCL Function Column" width="32" height="32"> |  NSDK_NCLFunctionColumn |  |     
| 2800010 | <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.nsdk.ua/main/NSDK_Report.ICO" alt="NCL Report" width="32" height="32"> |  NSDK_Report |   |    
| 2800011 | <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.nsdk.ua/main/NSDK_ReportBanner.ICO" alt="NCL Report Banner" width="32" height="32"> |  NSDK_ReportBanner |   |    
| 2800012 | <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.nsdk.ua/main/NSDK_ReportBanner.ICO" alt="NCL Report Column" width="32" height="32"> |  NSDK_ReportColumn |   |  
| 2800020 | <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.nsdk.ua/main/NSDK_Screen.ICO" alt="NCL Screen" width="32" height="32"> |  NSDK_Screen | Yes |   
| 2800021 | <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.nsdk.ua/main/NSDK_ScreenEvents.ICO" alt="NCL Screen Events" width="32" height="32"> |  NSDK_ScreenEvents | Yes since 1.3.15  |    
| 2800022 | <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.nsdk.ua/main/NSDK_ScreenGroupBox.ICO" alt="NCL Screen GroupBox" width="32" height="32"> |  NSDK_ScreenGroupBox |   |    
| 2800023 | <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.nsdk.ua/main/NSDK_ScreenPushbutton.ICO" alt="NCL Screen Pushbutton" width="32" height="32"> |  NSDK_ScreenPushbutton |   |    
| 2800024 | <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.nsdk.ua/main/NSDK_ScreenBitmap.ICO" alt="NCL Screen Bitmap" width="32" height="32"> |  NSDK_ScreenBitmap |  |     
| 2800025 | <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.nsdk.ua/main/NSDK_ScreenCheckbox.ICO" alt="NCL Screen Checkbox" width="32" height="32"> |  NSDK_ScreenCheckbox |   |    
| 2800026 | <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.nsdk.ua/main/NSDK_ScreenListbox.ICO" alt="NCL Screen Listbox" width="32" height="32"> |  NSDK_ScreenListbox |   |    
| 2800027 | <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.nsdk.ua/main/NSDK_ScreenControl.ICO" alt="NCL Screen Control" width="32" height="32"> |  NSDK_ScreenControl |  |     
| 2800028 | <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.nsdk.ua/main/NSDK_ScreenRadioButton.ICO" alt="NCL Screen RadioButton" width="32" height="32"> |  NSDK_ScreenRadioButton |  |     
| 2800029 | <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.nsdk.ua/main/NSDK_ScreenEntryField.ICO" alt="NCL Screen EntryField" width="32" height="32"> |  NSDK_ScreenEntryField |  |     
| 2800030 | <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.nsdk.ua/main/NSDK_ScreenComboBox.ICO" alt="NCL Screen ComboBox" width="32" height="32"> |  NSDK_ScreenComboBox |   |    
| 2800031 | <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.nsdk.ua/main/NSDK_ScreenComboCheckBox.ICO" alt="NCL Screen ComboCheckBox" width="32" height="32"> |  NSDK_ScreenComboCheckBox |  |     
| 2800032 | <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.nsdk.ua/main/NSDK_ScreenIcon.ICO" alt="NCL Screen Icon" width="32" height="32"> |  NSDK_ScreenIcon |  |     
| 2800033 | <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.nsdk.ua/main/NSDK_ScreenMultiLineEntryField.ICO" alt="NCL Screen MultiLine EntryField" width="32" height="32"> |  NSDK_ScreenMultiLineEntryField |  |     
| 2800034 | <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.nsdk.ua/main/NSDK_ScreenVerticalScrollBar.ICO" alt="NCL Screen Vertical ScrollBar" width="32" height="32"> |  NSDK_ScreenVerticalScrollBar |  |     
| 2800035 | <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.nsdk.ua/main/NSDK_ScreenHorizontalScrollBar.ICO" alt="NCL Screen Horizontal ScrollBar" width="32" height="32"> |  NSDK_ScreenHorizontalScrollBar |  |     
| 2800040 | <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.nsdk.ua/main/NSDK_GlobalVar.ICO" alt="NCL Global Variable" width="32" height="32"> |  NSDK_GlobalVar |  |   

**Note**: the ESQL column depicts object types (artifacts) where UA Engine perform searches for SQL statements, according to the configuration of the `esql` tag in LanguagePattern XML file. When found, the External link engine creates Us, Ui, Uu, Ud and Call links to DB objects.   

<a name="rules"></a>
## List of quality rules
| ID             | Quality Rule name                                                                                       | 
| ---------------|:--------------------------------------------------------------------------------------------------------|
| 7001000	 | NSDK: Avoid Functions with High Cyclomatic Complexity |    
| 7001002	 | NSDK: Avoid Instructions with High Cyclomatic Complexity |    
| 7001004	 | NSDK: Avoid Programs with High Cyclomatic Complexity |    
| 7001006	 | NSDK: Avoid Screen Events with High Cyclomatic Complexity |    
| 7001008	 | NSDK: Avoid missing default Case handling in Switch Construct in Functions |    
| 7001010	 | NSDK: Avoid missing default Case handling in Switch Construct in Instructions |    
| 7001012	 | NSDK: Avoid Functions with a high Fan-out |    
| 7001014	 | NSDK: Avoid Functions with a high Fan-in |    
| 7001016	 | NSDK: Avoid Instructions with a high Fan-out |    
| 7001018	 | NSDK: Avoid Instructions with a high Fan-in |    
| 7001020	 | NSDK: Group box should be GB_% |    
| 7001022	 | NSDK: Entry Field should be EF_% |    
| 7001024	 | NSDK: Static Text should be ST_% |    
| 7001026	 | NSDK: Push Button should be PB_% |    
| 7001028	 | NSDK: Horizontal scroll bar should be HSB_% |    
| 7001030	 | NSDK: Vertical scroll bar should be VSB_% |    
| 7001032	 | NSDK: Radio Button should be RB_% |    
| 7001034	 | NSDK: Check box should be CK_% |    
| 7001036	 | NSDK: List box should be LB_% |    
| 7001038	 | NSDK: Combo box should be CB_% |    
| 7001040	 | NSDK: Check box Combo should be CBE_% |    
| 7001042	 | NSDK: Icon should be ICO_% |    
| 7001044	 | NSDK: Multiline entry Field should be MLE_% |    
| 7001046	 | NSDK: Bitmap should be BMP_% |    
| 7001048	 | NSDK: Avoid undocumented Functions |    
| 7001050	 | NSDK: Avoid Functions with a low comment/code ratio |    
| 7001052	 | NSDK: Avoid undocumented Instructions |    
| 7001054	 | NSDK: Avoid Instructions with a low comment/code ratio |    
| 7001056	 | NSDK: Avoid undocumented Screens |    
| 7001058	 | NSDK: Avoid Screens with a low comment/code ratio |    
| 7001060	 | NSDK: Avoid undocumented Reports |    
| 7001062	 | NSDK: Avoid Reports with a low comment/code ratio |    
| 7001064	 | NSDK: Avoid undocumented Segments |    
| 7001066	 | NSDK: Avoid Segments with a low comment/code ratio |    
| 7001068	 | NSDK: Avoid unreferenced Functions |    
| 7001070	 | NSDK: Avoid unreferenced Instructions |    
| 7001072	 | NSDK: Avoid unreferenced Segments |    
| 7001074	 | NSDK: Avoid unreferenced Segments Fields |    
| 7001076	 | NSDK: Avoid unreferenced Screens |    
| 7001078	 | NSDK: Avoid NCL Programs with more then 10 Functions or Instructions |    
| 7001080	 | NSDK: Avoid NCL Segment with more then XX Fields |    
| 7001082	 | NSDK: Avoid NCL Segment used in more then XX Programs |    
| 7001084	 | NSDK: Size of a NSDK file containing a NCL Program cannot exceed 64Kb |    
| 7001086	 | NSDK: Avoid NCL Functions using CALLH to call a  | NSDK screen |    
| 7001088	 | NSDK: Avoid Functions with more then 250 Lines of Code |    
| 7001090	 | NSDK: Avoid Instructions with more then 250 Lines of Code |    
| 7001092	 | NSDK: Avoid Programs with more then 500 Lines of Code |    
| 7001094	 | NSDK: Avoid code lines longer than 120 characters in Functions |    
| 7001096	 | NSDK: Avoid code lines longer than 120 characters in Instructions |    
| 7001098	 | NSDK: Avoid NCL Instructions using CALLH to call a NSDK screen |    
| 7001100	 | NSDK: Size of a NSDK file containing a NCL Screen cannot exceed 64Kb |    

<a name="KnownIssues"></a>
# Known issues

- none

<a name="Limitations"></a>
# Limitations and potential enhancements

- Preprocessor need Perl runtime env installation.   
- Preprocessor is not automated (no launch.bat in \preproc folder, nor preproc.exe executable, nor SDK preproc).   
- limited quality model:  51 custom rules, including 14 naming convention rules.
- limited link detection : using legacy UA profile, this extension does not detect dynamic calls. For a sharper detection, switch to Nat System Analyzers (coveraging NS-DK and NatStar technologies). Unfortunatelly, this extension is not yet available on AIP above 7.0.22.   
- Add Technical Size metrics, for each object type (like in the Nat System Analyzers extension). It would be computed and displayed in Health Dashboard. 
- Potential issue in Number of successfull checks for all 14 Naming convention rules: total is localSiteCountTotal="NSDK_SCREEN_TOTAL", while detail is on child objects...See also email on this subsubject.  
- Hard-coded prefixes in detail procedures for the 14 naming convention rules, like `AND T3.OBJECT_NAME NOT LIKE 'GB_%'`. A parameter could be desirable instead.   
- ID ranges not aligned : `<metaModel file_level="client" file_no="800">`, so [2800000-2800999], while quality model range is `[7001000-7001100]`, techno_filter being `2800000`.       
- COST model (COST_ConfigData.xml) not installed by default. Additional work required in InstallScripts\CastStorageService\COST folder.   Review NSDKScope (7000000 AND 7000999 is not correct).   

<a name="RNs"></a>
## Release Notes

## Version 1.0 Release Notes
* First release in 2008 for AIP 6.1.0 - Oracle

## Version 1.1 Release Notes
* Private release in 2009 for AIP 6.3.0 - Oracle

## Version 1.2.0 Release Notes
* Repackaging of V1.1 above as Nuget extension
* First Public release, for AIP 8.3.3+, CSS
* Migration to CSS
* Migration of Metamodel to AIP 6.4.0+, with UAObject and UAProject categories.
* Migration of InstallScripts to AIP 8.3.x
* Minimal tests

* IMPORTANT NOTICE : this release does not install correctly the quality model. A fix is a Work In Progress.   

## Version 1.2.1 Release Notes
* Still KO   

## Version 1.2.2 Release Notes
* Still KO . An Assessment model can be obtained with a manual Import from central followed by 3 alert fixes.   

## Version 1.2.3 Release Notes (INTERNAL only)
* Add missing DETAIL procedure for "NSDK: Static Text should be ST_%"  
* Assessment model fixed: installation is now automatic.   
* Add missing .ICO files for Enlighten - several types still missing, WIP...
* Fix NSDKLanguagePattern.xml for xA3 character instead of £, cause UA analyzer error "Failed to parse xml file:  (invalid byte 'Â£' at position 1 of a 1-byte sequence - ....NSDKLanguagePattern.xml (line=1, col=1))"

## Version 1.2.4 Release Notes (INTERNAL only)
* Fix (con't) NSDKLanguagePattern.xml for xA3 character instead of £, cause UA analyzer error "Failed to parse xml file:  (invalid byte 'Â£' at position 1 of a 1-byte sequence - ....NSDKLanguagePattern.xml (line=1, col=1))"

## Version 1.2.5 Release Notes (INTERNAL only)  
* Fixed automatic installation of metric tree in MNGT.  the scope import was worked previously, but in CENTRAL only.
* Installation in MNGT is now triggered, but it fails in XMLTODB : `[ERROR] XML Datatransfer error: XML data or another error occurred while reading file 'c:\programdata\cast\cast\extensions\com.castsoftware.uc.nsdk.ua.1.2.5\installscripts\common\adg\adgmetrics_nsdk125.xml': Could not convert '' to an integer..`   
   
## Version 1.2.6 Release Notes (INTERNAL only)  
* Fixed the metric tree for missing parameters. 
* Installation on AIP 8.3.55 with ServMan is OK.   

## Version 1.2.7 Release Notes (INTERNAL only)  
* Fixed the metric 7001024 for erroneus value for attribute `localSiteCountViolations`, leading to ServMan Exit value 3008 and message `Could not convert '' to an integer..`   

## Version 1.2.8 Release Notes (INTERNAL only)  
* Replace call to Nvl function by call to Coalesce.   The snapshot was failing because of this Oracle syntax, with following message: 
`Error: Child task on exception Error while executing Procedure ERROR: function nvl(integer, integer) does not exist Hint: No function matches the given name and argument types. You might need to add explicit type casts. Where: PL/pgSQL function nsdk_nclfunc_tec002(integer,integer,integer,integer) line 10 at SQL statement`
* Cleaning in tooling folders.   

## Version 1.2.9 Release Notes
* Replace call to Decode function by CASE structure.  The snapshot was failing because of this Oracle syntax, with following message:
`Error: Child task on exception Error while executing Procedure ERROR: function decode(integer, integer, integer, integer) does not exist Hint: No function matches the given name and argument types. You might need to add explicit type casts. Where: PL/pgSQL function nsdk_nclsegment_doc002(integer,integer,integer,integer) line 20 at SQL statement   ` 
Still KO for snapshot

## Version 1.2.10 Release Notes
* Fix same functions, missing parenthesis   
* Snapshot OK.   

## Version 1.3.0 Release Notes  
* Adding support for C/S links for SQL_EXEC, SQL_EXECSTR and SQL_EXEC_LONGSTR using esql tag in LanguagePattern
* test KO  (end of tag not found)

## Version 1.3.1 Release Notes  
* Fixing support for C/S links for SQL_EXEC using esql tag in LanguagePattern
* tests OK, but all links are Us, even for insert, update and delete statements        

## Version 1.3.2 Release Notes  
* Tuning esql tags in LanguagePattern for better C/S links accuracy, defining more patterns   
* Adding SQL_EXECSTR and SQL_EXEC_LONGSTR support  (with the specific variables' names)   
* Version tested with success : many valid C/S links with Us, Ui, Uu, Ud and Call links from NSL Function and NS-DK Screen to DB objects      

## Version 1.3.3 Release Notes  
* Tuning esql tag to capture lots of missing links for syntax 'SQL_EXEC	\\'   (the CRUD operation is not on the same line)
* Tuning esql tag to capture few missing links for syntax 'SQL_EXEC EXEC'        (the call of stored procedure was also made directly with ps_xxx)   
* Tuning esql tag to capture few missing links for variables holding SQL requests : [[:space:]]*=[[:space:]]* instead of [[:space:]]+=[[:space:]]+
* First release of default TCCsetup, defining NSDK_Screen as Transaction entry point   
* Version tested with success : more C/S links than any previous release   

## Version 1.3.4 Release Notes (kept internal)  
* Tuning esql tag to capture lots of missing links for syntax SQL_EXEC not followed by empty line of 0 length, but blanks before CrLf   
* Tentative fix for the Warning 'Unable to find the object end for type 'NSDK_NCLFunction'' happening for the last (often empty) function   
* TEST KO : Regression vs 1.3.3 : Fixed [WARNING] Unable to find the object end for type 'NSDK_NCLFunction', but issue moved to'NSDK_NCLProgram'  

## Version 1.3.5 Release Notes (kept internal)
* Objective : Fix now the [WARNING] Unable to find the object end for type 'NSDK_NCLProgram'  
* TEST KO : Regression vs 1.3.3. Still investigating   

## Version 1.3.6 Release Notes  
* Objective : Fix the regression in C/S links, regression introduced in last 2 releases ==> Partially done  
* Some glitches can be fixed, however this seems the **best release ever** in term of **transaction identification** 

## Version 1.3.7 Release Notes (kept internal)  
* Tuning esql tag to capture missing link  
* TESTS: This release is better than the previous ones   

## Version 1.3.8 Release Notes  
* Objective : Further enhance the regexp to the most impactful Warnings in UA analysis log     
* `[WARNING] unable to find end of ESQL section '\x18$'` and other ESQL termination patterns  
* `[WARNING] Unable to find the object end for type 'NSDK_NCLProgram'`   : now 0 occurence   
* Fixed the detection of Function column   
* TESTS: This release is better than the previous ones   

## Version 1.3.9 Release Notes  
* Objective 1 : Install/enable the standard rule for Copy/Paste detection  
* Objective 2 : Fix the rules computed by MAv2 : fixing the xxxCAstMetrics.xml file  
* TESTS: no metrics   

## Version 1.3.10 Release Notes  
* Objective 2 : Fix the rules computed by MAv2 : fixing the xxxCAstMetrics.xml file  
* TESTS: no metrics     

## Version 1.3.11 Release Notes  
* Objective 2 : Fix the rules computed by MAv2 : fixing the xxxCAstMetrics.xml file  
* TESTS: no metrics   

## Version 1.3.12 Release Notes  
* Objective 2 : Fix the rules computed by MAv2 : fixing the xxxCAstMetrics.xml file  
* TESTS: no metrics   

## Version 1.3.13 Release Notes  
* Objective 2 : Fix the rules computed by MAv2 : fixing the xxxCAstMetrics.xml file  
* TESTS: KO, invalid xxxCAstMetrics.xml file 

## Version 1.3.14 Release Notes   
* Objective 2 : Fix the rules computed by MAv2 : fixing the xxxCAstMetrics.xml file 

## Version 1.3.15 Release Notes   
* Added NSDK_ScreenEvents as ESQLsearchable. New C/S links will be created from this object typ (within .screen source files).   
  
## Version 1.4.0 Release Notes (Future)   
* Move to SQL Query new modelization : create NS-DK SQL Query objects from the SQL Query statements found in .ncl and .screen source files  
* Plan for preprocessing automation... or a switch to other UC with id `com.castsoftware.uc.natsystem` (after repair). Stay tuned.
