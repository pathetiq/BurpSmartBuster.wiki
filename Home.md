# This will be updated soon with all options

## Installation

Prerequisite:

 - Install Jython 2.7
 
Inside Jython (using pip from jython bin folder) install:

 - git clone https://github.com/sloria/TextBlob.git 
    - git branch tag/0.11.1
 - apt-get install python-beautifulsoup
 - apt-get install python-request
 - pip install tld

Make sure to adjust the system path in the code to load the module:

    sys.path.append("/usr/local/lib/python2.7/site-packages")
    sys.path.append("/home/USERNAME/Documents/Apps/TextBlob")
    sys.path.append("/home/USERNAME/Documents/Apps/nltk") 

### Installation steps OS kali linux

- java -jar jython_installer-2.7.0.jar
- cd /root/jython2.7.0/bin
- ./pip install beautifulsoup4 requests tld textblob
- verify that textblob version is 0.11.1 if it's not, install this version: 
  - git clone https://github.com/sloria/TextBlob.git 
    - git branch tag/0.11.1

#### changes -> BurpSmartBuster.py

- sys.path.append("/root/jython2.7.0/Lib/site-packages/")
- sys.path.append("/root/jython2.7.0/Lib/site-packages/textblob")
- sys.path.append("/root/jython2.7.0/Lib/site-packages/nltk")

#### BurpSuite extender 

- Tab Extender -> Tab Options -> Python Environment : path /root/jython2.7.0/jpython.jar

*Note*: We need textblob 0.11.1 as the next version use sqlite3 module that is not supported by jython as of July 29th 2016. See bug report here: [Jython Issue 1682864](http://bugs.jython.org/issue1682864)