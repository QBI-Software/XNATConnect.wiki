# Setup Instructions

## Installation (first time use)

_These instructions are for linux or a MacOSX terminal but it is similar in Window DOS._

1. Check Python v2.7 has been installed (this version is due to pyxnat)
1. Create a virtual (separate) python environment
In your home directory (~/.), type the following commands at the prompt ('>') where 'dev' is the name of a directory but you can use something else:

```
cd ~
mkdir dev
cd dev
virtualenv --python=/usr/bin/python2 py2venv

```

1. Activate your python environment before running the scripts

`source py2venv/bin/activate`

2. Download the scripts - these are under version control on Github (git must be installed) and install required libraries (requirements.txt)

```
cd ~/dev
git clone https://github.com/QBI-Software/XNATConnect.git
cd XNATConnect
pip install requirements.txt
```

3. Set up your connection to the XNAT server (you must have an XNAT user login already)
    1. In a plain text editor such as nano, jedit, notepad or atom (not Microsoft Word), create the configuration file   or use the provided file called 'xnat.cfg' in the XNATConnect directory. Eg,

`nano xnat.cfg`
 
 - Replace XXXX with your username and password for XNAT 
 
 - ensure the URL is also correct
 
 - logins for other XNAT servers can be added
 
     1. Save this file in your home directory as `.xnat.cfg` and change the permissions to prevent others from seeing your login details. _This file should NOT be added to github._

`chmod 600 .xnat.cfg`

gives

` -rw------- .xnat.cfg`
 
## Test

To check that everything is working, type

`python XnatUploadScans.py --help`

## Errors

If problems, check your script has execute permission (+x) and that the python libraries have been installed as above

## Updates

Ensure you have the latest version of all the scripts with:

`git pull`

## OPEX Uploader GUI

To install the GUI application, go to releases and download the msi file (Windows).  This is a self-extracting file.  You will still need to provide the XNAT login details as described above in 'Set up your connection to the XNAT server'.

Follow the user guide provided.

## OPEX Uploader scripts

The scripts for the OPEX uploader can also be run from the command line and the following information assumes you are familiar with running unix/linux commands.  Each one can be individually run, but ensure appropriate options are set according to the usage ('--help').  The main script is called 'OPEXUploader' and groups all the different options together so check the individual modules for what is required.  In all cases, the following is required:
1. input directory  (--inputdir OR --filedir)
2. database connection 
3. project code

## OPEX Report App

This is a mini-dashboard app, run on Dash (a Python appserver).  You can run it locally with information pulled from XNAT but it is also installed on the opex server and updated via git.  It requires it's own configuration file in the user's home directory by default (.opex.cfg), but with the following information:

* DATABASE=
* PROJECT=
* CACHEDIR=
* RESOURCES=
* DBCONFIG=
* LOGS=

where the DBCONFIG refers to the XNAT connection file above - see the defaults in the code for more guidance.  _This file should NOT be added to github._
