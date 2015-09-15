
### **1. Download and install JDK 8 (Java Development Kit).**


To download the JDK 8 you can access Oracle's official website:


[http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)


### **2. Download and install a C/C++ compiler.**


For the plugin works properly you must install a C/C++ compiler in your preferred operating system.


#### **2.1. Windows**


In this case, the application that you must install will be Cygwin 2.1.0: 

To perform the installation must follow the official installation guide of Cygwin:

https://cygwin.com/install.html


Furthermore, the packages to be installed are:

`gcc-core (Devel - gcc-core: GNU Compiler Collection)`

`make (Devel - make: The GNU version of the 'make' utility)`


Finally, when the installation is complete you must be exported in the PATH system variable the following directory: 

`C:\textbackslash cygwin64\textbackslash bin`


#### **2.2. Linux**

In this case, tests were performed in a Ubuntu distribution, but the procedure for other distributions is the same or very similar.

To install the GNU C/C++ compiler (GCC) 5.2 should perform the following commands in the terminal:

`sudo apt-get update `

`sudo apt-get upgrade`

`sudo apt-get install build-essential`

`gcc -v (orden para verificar que se ha instalado correctamente)`

`make -v (orden para verificar que se ha instalado correctamente)`


#### **2.3. Mac OS**

In Mac OS simply install Xcode 6.4.

Xcode is a free development application that can be downloaded from the official Apple application store (App Store):

https://itunes.apple.com/es/app/xcode/id497799835?mt=12

This application includes a compiler of C/C++, among many other utilities.


### **3. Download and install Eclipse IDE for C/C++ Developers.**


To download "Eclipse IDE for C/C++ Developers" can access the Eclipse official website:

https://www.eclipse.org/downloads/packages/eclipse-ide-cc-developers/marsr


### **4. Download and install the application plugins (Vary).**


First, install the Xtext plugin for Eclipse. For it is will be downloaded from the Install new software option (see figure below).

![Opción para instalar nuevas extensiones desde Eclipse](https://www.assembla.com//spaces/cplie/documents/c0c4Lmvm8r5ykgacwqEsg8/download/c0c4Lmvm8r5ykgacwqEsg8)

To download the Xtext plugin, All Available Sites will be chosen to work with all repositories (Work with) and Xtext will be introduced as search filter. After searching in the Modeling directory is selected Xtext Complete SDK (see figure below).

![Instalación Xtext SDK](https://www.assembla.com//spaces/cplie/documents/agAROEvnar5A_dacwqjQYw/download/agAROEvnar5A_dacwqjQYw)

Finally, you must copy all .jar files related to the plugin Vary in the plugins directory. This directory is within Eclipse directory that is obtained after installation (see figure below).

![Directorio plugins para la instalación en Eclipse](https://www.assembla.com//spaces/cplie/documents/aZH8xWvnar5BHtdmr6bg7m/download/aZH8xWvnar5BHtdmr6bg7m)      

### **5. Configuration to measure the quality of the algorithms from SonarQube.**


First, you must perform configuration SonarQube server from which you will see the results of the measurements.

http://docs.sonarqube.org/display/SONAR/Installing


Subsequently, the "sonar-vary-plugin-1.0.0.jar" file must be copied in the SonarQube server plugins directory. In this case, the plugins directory is in:

`/usr/local/Cellar/sonar/5.1/libexec/extensions/plugins`


In addition, for analysis from outside of Eclipse must be installed the SonarQube Runner application.


http://docs.sonarqube.org/display/SONAR/Installing+and+Configuring+SonarQube+Runner