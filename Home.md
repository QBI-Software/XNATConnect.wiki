# Welcome to the XNATConnect scripts

## Introduction

This collection of scripts were designed for automating and simplifying data upload to XNAT in two ways:

1. General MRI scans (any project)
   1. Organize scans into correct structure for upload to XNAT
   2. Batch upload via the XnatUploadScans script OR
   3. Single subject upload via the XNAT Assistant (downloaded from the XNAT site)

1. OPEX project specific (Bartlett group) 
   1. OPEXUploader: Run via the commandline with various options (--help for usage)
   1. OPEXUploaderGUI: A user-friendly interface for running the OPEXUploader script (see releases)
   1. OPEXReportApp: A dashboard style report for displaying data from OPEX project


## General MRI scans

### MRI Scan organize and upload

For first time use, please follow the instructions in the [setup](setup) section.

#### INPUT files

Input directory structure must be of the following format:

`data/SUBJECTID/scans/series/*.IMA (or *.DCM)`

If not, they can be reorganized with the **XnatOrganizeFiles.py** script which expects the following format:

`SUBJECTID/group/*.IMA (or *.DCM)` 

where the files may be grouped in mixed series

Run the script with the following command:

`>python XnatOrganizeFiles.py SUBJECTID`

(where SUBJECTID is the foldername of the top level directory - don't include the end slash)

This should create a folder called "**sortedscans**" which can be used in the next step.

### Uploading scans

Run the script with the following command:

`>python XnatUploadScans.py [config-server] [project-id] --u <inputdir>`

where **config-server** corresponds to the login config in ~/.xnat.cfg
and **project-id** is the ID of your XNAT project (which you have owner permissions for)
and **inputdir** is the directory containing sorted scans (eg "sortedscans" dir from previous step)

`eg python XnatUploadScans.py myxnat TEST_PJ00 --u <fullpath>/sortedscans`

If all goes well - you should see some output indicating the files have been moved to a new directory called "done".  
You should get an email from XNAT once the upload is complete for each subject.
Login to XNAT and you should see the scans listed on the project page. 

## If there are errors:

1. There is a log file called "**xnatuploadscans.log**" which will contain information about most errors.
1. check the input directory structure as above
2. check that all the files are MR scans (DICOM or Siemens IMA)
3. check permissions for everything! 

## OPEX Data upload

The OPEX project (Bartlett group) contains a number of specific data modules which have been incorporated into a custom version of XNAT (these are in [QBI-Software XNAT Modules -> opex-plugins](https://github.com/QBI-Software/XNAT_modules/opex-plugins).

### OPEX Uploader GUI

A user friendly application has been provided to run the OPEX Uploader scripts.  Please see [setup](setup) for installation and setup instructions.

### User Guide