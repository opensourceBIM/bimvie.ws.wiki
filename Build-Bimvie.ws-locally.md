This tutorial below will guide you on how to build Bimvie.ws locally. This has been tested in 02/2025.

## Prerequisites:
- [Node.js](https://nodejs.org/en/download/prebuilt-installer)
- [Python 3](https://www.python.org/downloads/)

# Directories setup:
Clone the BIMsurfer (old) and BIMserver Javascript API and put inside your Bimview.ws local folder.:
```bashd
git clone https://github.com/opensourceBIM/BIMsurfer-before2019.git
cd BIMsurfer-before2019
git checkout V1
cd ..
git clone https://github.com/opensourceBIM/BIMserver-JavaScript-API.git
````

Create a new folder called ``deps`` and subfolder ``bimserverjsapi`` and ``bimsurfer-v1``. Also, copy the files from BIMserver Javascript API and BIMsurfer to this subfolders respectively.
```bash
mkdir deps
mkdir deps/bimserverjsapi
mkdir deps/bimsurfer-v1
cp BIMserver-JavaScript-API/*.js deps/bimserverjsapi
cp -R BIMsurfer-before2019/api deps/bimsurfer-v1
cp -R BIMsurfer-before2019/lib deps/bimsurfer-v1
````

# Adjusting the paths:

We need to adjust ``index.html`` and ``settings.js`` for the locations of BIMsurfer and BIMserver Javascript API.  
**NOTE:** If you have chosen different folder names above other than ``deps/bimserverjsapi and deps/bimsurfer-v1``, please use those.  

Inside ``index.html``, replace the following lines:  
``../bimserverjavascriptapi/bimserverclient.js`` with ``../deps/bimserverjsapi/bimserverclient.js``
``../bimserverjavascriptapi/bimserverapipromise.js`` with ``../deps/bimserverjsapi/bimserverapipromise.js``


Inside ``settings.js``, replace the following lines:  
``"/apps/bimserverjavascriptapi";`` with ``"../deps/bimserverjsapi";``  
``"../bimsurfer";`` with ``"../deps/bimsurfer-v1"; ``  

**NOTE:**  
These should not be committed, as they are specific to a particular build or deployment.

# Deploy Bimvie.ws:
**Test on local machine:**  

You can easily test BIMvie.ws on your local machine, for example using ``python3 -m http.server``. With this setup, you have to tell BIMvie.ws the URL of the BIMserver through an URL parameter api_address.  

For example, if you run the BIMvie.ws on ``port 8000`` (python3 default) and BIMserver on ``port 8082`` (BIMserver default), you use the URL ``http://localhost:8000/?api_address=http://localhost:8082``. 
The URL is stored in a cookie and you don't have to enter it again as long as you don't delete the cookie.

**Build as a JAR file:**  
You can bake the Javascript into BIMserver plugin JAR and then install it into your local Maven repo.

```bash
npm install
node_modules/.bin/grunt
mvn install
```
As an alternative to ``mvn install`` you can just do ``mvn package`` and find the BIMvie.ws plugin JAR in the target directory. You can then install the plugin into BIMserver.
ith this setup, BIMvie.ws and BIMserver come from the same server and you do not have to cater for the URL parameter. Instead, you select the web module from the BIMserver UI.

