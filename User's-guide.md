## Creating a project

**1.**  First, you must open the Eclipse version with Vary plugin integrated.

**2.** Subsequently, it will right click and select _New_ and then _Other_ (see figure below).

![Creación del proyecto, primer paso](https://www.assembla.com//spaces/cplie/documents/bU43kovmyr5yldacwqjQXA/download/bU43kovmyr5yldacwqjQXA)

**3.** Next, the options provided by the project creation wizard will appear. First, we choose the project in Spanish or English, defining the language grammar (see figure below).

![Creación del proyecto, segundo paso](https://www.assembla.com//spaces/cplie/documents/ac-LrGvmCr5ARddmr6CpXy/download/ac-LrGvmCr5ARddmr6CpXy)

**4.**  On the first page of the project creation wizard the name of the new project will be added and click _Next_ (see figure below).

![Seleccionar nombre del proyecto](https://www.assembla.com//spaces/cplie/documents/aZ9W7CvmCr5zRcacwqEsg8/download/aZ9W7CvmCr5zRcacwqEsg8)

**5.**  On the next page the programming language that is desired transforming the pseudocode is selected (see figure below).

![Seleccionar lenguaje de programación destino](https://www.assembla.com//spaces/cplie/documents/cqGUPEvmCr5BHuacwqjQXA/download/cqGUPEvmCr5BHuacwqjQXA)

**6.**  On the last page specific characteristics will be chosen based on the selected language. In the case of C/C++, will be chosen if desired or not generate the header file (.h). Finally, you must click _Finish_ (see figure below).

![Opción para generar fichero de cabecera o no](https://www.assembla.com//spaces/cplie/documents/dUpITYvmCr5ArracwqEsg8/download/dUpITYvmCr5ArracwqEsg8)

**7.**  Subsequently, the editor will open the file main.p or main.ep (depending on the language selected for the project), which contain, in the first moment, an empty structure algorithm (see figure below).

![Archivo inicial vacío](https://www.assembla.com//spaces/cplie/documents/baK_AqvmGr5yoZdmr6CpXy/download/baK_AqvmGr5yoZdmr6CpXy)

**8.**  To see the result of the conversion of the algorithm written in pseudocode to C or C ++, you must click on the main project directory and src-gen directory is selected.

**9.** In src-gen directory you will find the main.c or file main.cpp file, where you can observe the conversion done in C or C ++, you will find also main.h file. The latter will appear if you was chosen to generate it in the project creation wizard (see figure below).


![Archivo procedente de la conversión](https://www.assembla.com//spaces/cplie/documents/cyQ0GgvmGr5AqFdmr6bg7m/download/cyQ0GgvmGr5AqFdmr6bg7m)


## Project edition


### **1.** Templates


To use the templates provided must enter _CTRL + SPACE_ and select the desired template. Subsequently, the new piece of pseudocode it automatically added and should complete the template with the desired values (see figures below).

![Plantillas ofrecidas por la aplicación](https://www.assembla.com//spaces/cplie/documents/dR2qluvmGr5yoZdmr6CpXy/download/dR2qluvmGr5yoZdmr6CpXy)

![Plantillas ofrecidas por la aplicación 2](https://www.assembla.com//spaces/cplie/documents/acfL1ovmKr5yoLdmr6bg7m/download/acfL1ovmKr5yoLdmr6bg7m)


Some of the features available templates are:


* Creating types (vector, matrix, registry, subrange, enumerated or file).

* Creating the empty structure of a subprocess (function or procedure).

* Creating variables.

* Creating the empty structure of selective structures (if or according to).

* Creating the empty structure of repetitive structures (repeat, for or while).

* Creating the empty structure of an algorithm or module.



### **2.** Content assistant


**1.** Autocomplete:


To use the autocomplete you enter CTRL + SPACE, as well as for the use of templates. For example, we can use this utility to create a new variable and use the vector type created earlier (see figures below).

![Opción de autocompletado](https://www.assembla.com//spaces/cplie/documents/crVg0ivmKr5y4-acwqEsg8/download/crVg0ivmKr5y4-acwqEsg8)

![Autocompletado 2](https://www.assembla.com//spaces/cplie/documents/cHlBS-vmKr5Am9acwqjQXA/download/cHlBS-vmKr5Am9acwqjQXA)

Some of the autocomplete functions available are:

* Autocompletion in the creation of a variable.

* Autocompletion in the parameters of a subprocess.

* Autocomplete the fields of a registry.

* Autocomplete the calls of the subprocess.

* Autocomplete the available modules for import.
  

**2.** Quick Fix:

As shown in the subsequent section, the application performs validations before transforming algorithm to C or C ++ code. The application will provide a quick fix to correct the problem for some validations. For example, if a constant is used to define the dimension of a vector and it has not been previously defined, the application will provide a quick solution for creating said constant (see figures below).

![Quick fix 1](https://www.assembla.com//spaces/cplie/documents/aZqQ2UvmOr5Ahddmr6CpXy/download/aZqQ2UvmOr5Ahddmr6CpXy)

![Quick fix 2](https://www.assembla.com//spaces/cplie/documents/bfjw6avmOr5B7ddmr6CpXy/download/bfjw6avmOr5B7ddmr6CpXy)

## Outline

During the making of the algorithm, you can see a tree version that describes the algorithm in the outline section.

![Outline](https://www.assembla.com//spaces/cplie/documents/ccNAsOvmOr5Ahddmr6CpXy/download/ccNAsOvmOr5Ahddmr6CpXy)

## Creating a new module or algorithm

When you use the options provided in the wizard you can create new  empty modules or empty algorithms or with an example. (see figures below).

![Creación 1](https://www.assembla.com//spaces/cplie/documents/daDHdKvmOr5yKiacwqjQYw/download/daDHdKvmOr5yKiacwqjQYw)

![Creación 2](https://www.assembla.com//spaces/cplie/documents/dmevCUvmOr5A4CacwqjQXA/download/dmevCUvmOr5A4CacwqjQXA)

![Creación 3](https://www.assembla.com//spaces/cplie/documents/dMPxhevmOr5A0HacwqjQYw/download/dMPxhevmOr5A0HacwqjQYw)

## Importing an existing module or algorithm


On the other hand, from the creation wizard will also be possible to import files to the project (see figures below).

![Importar 1](https://www.assembla.com//spaces/cplie/documents/aratQovmSr5B7ddmr6CpXy/download/aratQovmSr5B7ddmr6CpXy)

![Importar 2](https://www.assembla.com//spaces/cplie/documents/aJKIvUvmSr5yKiacwqjQYw/download/aJKIvUvmSr5yKiacwqjQYw)

![Importar 3](https://www.assembla.com//spaces/cplie/documents/a4dlAOvmSr5BBcdmr6CpXy/download/a4dlAOvmSr5BBcdmr6CpXy)

![Importar 4](https://www.assembla.com//spaces/cplie/documents/b45TJEvmSr5yKiacwqjQYw/download/b45TJEvmSr5yKiacwqjQYw)

## Validate project


When you are writing, the program will notify you of any errors or warnings committed (see figures below).


![Validación 1](https://www.assembla.com//spaces/cplie/documents/cLQF5qvmSr5yNcacwqjQXA/download/cLQF5qvmSr5yNcacwqjQXA)

![Validación 2](https://www.assembla.com//spaces/cplie/documents/c4H7VEvmSr5yNcacwqjQXA/download/c4H7VEvmSr5yNcacwqjQXA)


## Run Project


To run the project should right click on the project directory and the options _Build Project_ and then _Run as> Local C / C ++ Application_ are selected (see figures below).

![Ejecución 1](https://www.assembla.com//spaces/cplie/documents/dIEMgEvmSr5yFcdmr6bg7m/download/dIEMgEvmSr5yFcdmr6bg7m)

![Ejecución 2](https://www.assembla.com//spaces/cplie/documents/dXjmOevmSr5AJcdmr6bg7m/download/dXjmOevmSr5AJcdmr6bg7m)

![Ejecución 3](https://www.assembla.com//spaces/cplie/documents/aag6sivmWr5yKiacwqjQYw/download/aag6sivmWr5yKiacwqjQYw)

## Measuring quality with SonarQube


To measure the quality of project resources you must execute the following command from the console to the root directory of the project to analyze:

`sonar-runner`

Then you can access the URL where you have configured the server (the default URL will be localhost: 9000) of SonarQube and can view the list of analyzed projects with "SonarQube Runner" through the above mentioned process (see figure shown below).

![SonarQube 1](https://www.assembla.com//spaces/cplie/documents/b7visOvmWr5BC7dmr6CpXy/download/b7visOvmWr5BC7dmr6CpXy)

Finally, if you access to analysis of each project, you will can to see the most relevant project data and the result of the application of the metrics showing the relevant notices (see figure below).

![SonarQube 2](https://www.assembla.com//spaces/cplie/documents/dT5VdQvpar5yjgdmr6CpXy/download/dT5VdQvpar5yjgdmr6CpXy)


The available metrics set is:

* Metric that determines if the variable name is too long.

* Metric that determines if an excessive use of global variables is made.

* Metric that determines whether the main program contains too much functionality.

* Metric that determines whether use of the specification (descriptive comments before every subprocess) is done correctly.