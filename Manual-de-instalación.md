
## **1. Descargar e instalar JDK 8 (Java Development Kit).**


Para descargar el JDK 8 podemos acceder a la web oficial de Oracle:


[http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)


## **2. Descargar e instalar un compilador de C/C++.**


Para que el plugin funcione correctamente se debe instalar un compilador de C/C++ en su sistema operativo preferido.


### **2.1. Windows**


En este caso, la aplicación que se debe instalar será Cygwin 2.1.0: 

Para realizar la instalación se debe seguir la guía de instalación oficial de Cygwin:

https://cygwin.com/install.html


Por otro lado, los paquetes que deben ser instalados son: 

`gcc-core (Devel - gcc-core: GNU Compiler Collection)`

`make (Devel - make: The GNU version of the 'make' utility)`


Finalmente, cuando se haya completado la instalación se debe exportar en la variable Path del sistema el siguiente directorio: 

`C:\textbackslash cygwin64\textbackslash bin`


### **2.2. Linux**

En este caso, se han realizado las pruebas en una distribución Ubuntu, pero para las demás distribuciones el procedimiento es el mismo o muy similar. 

Para instalar el GNU C/C++ compiler (GCC) 5.2 se deben realizar las siguientes órdenes en la terminal: 

`sudo apt-get update `

`sudo apt-get upgrade`

`sudo apt-get install build-essential`

`gcc -v (orden para verificar que se ha instalado correctamente)`

`make -v (orden para verificar que se ha instalado correctamente)`


### **2.3. MacOS**

En MacOS bastará con instalar Xcode 6.4. 

La cual, es una aplicación de desarrollo gratuita que se puede descargar desde la tienda oficial de aplicaciones de Apple (App Store): 

https://itunes.apple.com/es/app/xcode/id497799835?mt=12

Esta aplicación incorpora un compilador de C/C++, entre otras muchas utilidades.


## **3.   Descargar e instalar Eclipse IDE for C/C++ Developers.**


Para descargar Eclipse IDE for C/C++ Developers se puede acceder a la web oficial
 de Eclipse:

https://www.eclipse.org/downloads/packages/eclipse-ide-cc-developers/marsr


## **4. Descargar e instalar los plugins de la aplicación (Vary).**


En primer lugar, se debe instalar el plugin de Xtext en Eclipse. Para ello se descargará desde la opción Install new software (véase la figura que se muestra a continuación).

![Opción para instalar nuevas extensiones desde Eclipse](https://www.assembla.com//spaces/cplie/documents/c0c4Lmvm8r5ykgacwqEsg8/download/c0c4Lmvm8r5ykgacwqEsg8)

Para descargar el plugin de Xtext, se elegirá All Available Sites para trabajar con todos los repositorios (Work with) y se introducirá Xtext como filtro de búsqueda. Al finalizar la búsqueda en el directorio Modeling se seleccionará Xtext Complete SDK (véase la figura que se muestra a continuación).

![Instalación Xtext SDK](https://www.assembla.com//spaces/cplie/documents/agAROEvnar5A_dacwqjQYw/download/agAROEvnar5A_dacwqjQYw)

Finalmente, se deben copiar todos los ficheros .jar relacionados con el plugin Vary en el directorio plugins. Éste directorio se encuentra dentro del directorio de Eclipse que se obtiene tras su instalación (véase la figura que se muestra a continuación).

![Directorio plugins para la instalación en Eclipse](https://www.assembla.com//spaces/cplie/documents/aZH8xWvnar5BHtdmr6bg7m/download/aZH8xWvnar5BHtdmr6bg7m)      

## **5. Configuración para poder medir la calidad de los algoritmos desde SonarQube.**


En primer lugar, se debe realizar la configuración del servidor de SonarQube desde el que se podrán observar los resultados de las mediciones.

http://docs.sonarqube.org/display/SONAR/Installing


Posteriormente, se debe copiar el fichero sonar-vary-plugin-1.0.0.jar en el directorio plugins del servidor de SonarQube. En este caso, el directorio plugins se encuentra en:

`/usr/local/Cellar/sonar/5.1/libexec/extensions/plugins`


Además, para realizar el análisis desde fuera de Eclipse se debe instalar la aplicación SonarQube Runner.


http://docs.sonarqube.org/display/SONAR/Installing+and+Configuring+SonarQube+Runner