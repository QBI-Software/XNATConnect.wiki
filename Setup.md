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
    1. Create the configuration file in a plain text editor such as nano, jedit, notepad (not Microsoft Word)  or use the provided file called 'xnat.cfg' in the XNATConnect directory

`nano xnat.cfg`
 
 - Replace XXXX with your username and password for XNAT 
 
 - ensure the URL is also correct
 
 - logins for other XNAT servers can be added
 
     1. Save this file in your home directory as `.xnat.cfg` and change the permissions to prevent others from seeing your login details 

`chmod 600 .xnat.cfg`

gives

` -rw------- .xnat.cfg`
 
## Test

To check that everything is working, type

`python XnatUploadScans.py --help`

## Errors

If problems, check your script has execute permission (+x) and that the python libraries have been installed as above

## Updates

Ensure you have the latest version with:

`git pull`