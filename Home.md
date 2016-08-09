# This will be updated soon with all options

### Installation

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

*Note*: We need textblob 0.11.1 as the next version use sqlite3 module that is not supported by jython as of July 29th 2016. See bug report here: [Jython Issue 1682864](http://bugs.jython.org/issue1682864)