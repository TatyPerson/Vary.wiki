## Creación de un proyecto

**1.**  En primer lugar se debe abrir la versión de Eclipse con el plugin integrado.

**2.** Posteriormente, se hará click derecho y se seleccionará new y seguidamente other (véase la figura que se muestra a continuación).

![Creación del proyecto, primer paso](https://www.assembla.com//spaces/cplie/documents/bU43kovmyr5yldacwqjQXA/download/bU43kovmyr5yldacwqjQXA)

**3.** Seguidamente, se mostrarán las posibles opciones que proporciona el asistente de creación del proyecto. En primer lugar, elegiremos el proyecto en español o en inglés, definiendo el idioma de la gramática (véase la figura que se muestra a continuación). 

![Creación del proyecto, segundo paso](https://www.assembla.com//spaces/cplie/documents/ac-LrGvmCr5ARddmr6CpXy/download/ac-LrGvmCr5ARddmr6CpXy)

**4.**  En la primera página del asistente de creación del proyecto se añadirá el nombre del nuevo proyecto y se hará click en next (véase la figura que se muestra a continuación). 

![Seleccionar nombre del proyecto](https://www.assembla.com//spaces/cplie/documents/aZ9W7CvmCr5zRcacwqEsg8/download/aZ9W7CvmCr5zRcacwqEsg8)

**5.**  En la siguiente página se seleccionará el lenguaje de programación al que se desea realizar la transformación del pseudocódigo (véase la figura que se muestra a continuación).

![Seleccionar lenguaje de programación destino](https://www.assembla.com//spaces/cplie/documents/cqGUPEvmCr5BHuacwqjQXA/download/cqGUPEvmCr5BHuacwqjQXA)

**6.**  En la última página se elegirán características especificas en función del lenguaje seleccionado. En el caso de C/C++, se elegirá si se desea o no generar el fichero de cabeceras (.h). Finalmente, se hará click en finish (véase la figura que se muestra a continuación). \\

![Opción para generar fichero de cabecera o no](https://www.assembla.com//spaces/cplie/documents/dUpITYvmCr5ArracwqEsg8/download/dUpITYvmCr5ArracwqEsg8)

**7.**  Posteriormente, se abrirá en el editor el fichero main.p o main.ep (en función del idioma seleccionado para el proyecto), el cual al inicio contendrá la estructura de un algoritmo vacía (véase la figura que se muestra a continuación). 

![Archivo inicial vacío](https://www.assembla.com//spaces/cplie/documents/baK_AqvmGr5yoZdmr6CpXy/download/baK_AqvmGr5yoZdmr6CpXy)

**8.**  Para ver el resultado de la conversión del algoritmo escrito en pseudocódigo a C o C++, se hará click en el directorio principal del proyecto y se seleccionará el directorio src-gen. 

**9.** Dentro del directorio src-gen se encontrará el fichero main.c o main.cpp, donde se podrá observar la conversión realizada a C o C++, además del fichero main.h. Éste último aparecerá si se eligió generarlo en el asistente de creación del proyecto (véase la figura que se muestra a continuación). 

![Archivo procedente de la conversión](https://www.assembla.com//spaces/cplie/documents/cyQ0GgvmGr5AqFdmr6bg7m/download/cyQ0GgvmGr5AqFdmr6bg7m)


## Edición del proyecto


### **1.** Plantillas


Para hacer uso de las plantillas proporcionadas se debe teclear SPACE + CTRL y seleccionar la plantilla deseada. Posteriormente, se añadirá el nuevo fragmento de pseudocódigo automáticamente y se deberá completar la plantilla con los valores deseados (véanse las figuras que se muestran a continuación). 

![Plantillas ofrecidas por la aplicación](https://www.assembla.com//spaces/cplie/documents/dR2qluvmGr5yoZdmr6CpXy/download/dR2qluvmGr5yoZdmr6CpXy)

![Plantillas ofrecidas por la aplicación 2](https://www.assembla.com//spaces/cplie/documents/acfL1ovmKr5yoLdmr6bg7m/download/acfL1ovmKr5yoLdmr6bg7m)


Algunas de las funcionalidades de las plantillas disponibles son:


* Creación de tipos (vector, matriz, registro, subrango, enumerado o archivo).

* Creación de la estructura vacía de un subproceso (función o procedimiento).

* Creación de variables.

* Creación de la estructura vacía de las estructuras selectivas (si o según).

* Creación de la estructura vacía de las estructuras repetitivas (repetir, desde o mientras).

* Creación de la estructura vacía de un algoritmo o módulo.



### **2.** Asistente de ayuda


**1.** Autocompletado:


Para hacer uso del autocompletado se debe teclear SPACE + CTRL, al igual que para el uso de las plantillas. Por ejemplo, para crear una nueva variable podremos hacer uso de esta utilidad y utilizar el tipo vector creado anteriormente (véanse las figuras que se muestran a continuación).

![Opción de autocompletado](https://www.assembla.com//spaces/cplie/documents/crVg0ivmKr5y4-acwqEsg8/download/crVg0ivmKr5y4-acwqEsg8)

![Autocompletado 2](https://www.assembla.com//spaces/cplie/documents/cHlBS-vmKr5Am9acwqjQXA/download/cHlBS-vmKr5Am9acwqjQXA)

Algunas las funciones de autocompletado disponibles son:

* Autocompletado en la creación de una variable.

* Autocompletado en los parámetros de un subproceso.

* Autocompletado de los campos de un registro.

* Autocompletado de las llamadas a subprocesos.

* Autocompletado de los módulos disponibles para importar.
  

**2.** Corrección rápida de errores:

Tal y como se mostrará en la sección posterior, la aplicación realizará validaciones del algoritmo antes de transformarlo a código C o C++. En algunas de las validaciones la aplicación aportará una solución rápida para corregir el problema. Por ejemplo, si se utiliza una constante para definir la dimensión de un vector y ésta no ha sido definida con anterioridad, la aplicación aportará una solución rápida para crear dicha constante (véanse las figuras que se muestran a continuación).

![Quick fix 1](https://www.assembla.com//spaces/cplie/documents/aZqQ2UvmOr5Ahddmr6CpXy/download/aZqQ2UvmOr5Ahddmr6CpXy)

![Quick fix 2](https://www.assembla.com//spaces/cplie/documents/bfjw6avmOr5B7ddmr6CpXy/download/bfjw6avmOr5B7ddmr6CpXy)

## Outline

Durante la realización del algoritmo, se podrá observar en la sección outline una versión en forma de árbol del algoritmo que esta siendo definido (véase la figura que se muestra a continuación).

![Outline](https://www.assembla.com//spaces/cplie/documents/ccNAsOvmOr5Ahddmr6CpXy/download/ccNAsOvmOr5Ahddmr6CpXy)

## Creación de un nuevo módulo o algoritmo

Haciendo uso de las opciones proporcionadas en el asistente se puede crear nuevos módulos o algoritmos vacíos o con un ejemplo. (véanse las figuras que se muestran a continuación).

![Creación 1](https://www.assembla.com//spaces/cplie/documents/daDHdKvmOr5yKiacwqjQYw/download/daDHdKvmOr5yKiacwqjQYw)

![Creación 2](https://www.assembla.com//spaces/cplie/documents/dmevCUvmOr5A4CacwqjQXA/download/dmevCUvmOr5A4CacwqjQXA)

![Creación 3](https://www.assembla.com//spaces/cplie/documents/dMPxhevmOr5A0HacwqjQYw/download/dMPxhevmOr5A0HacwqjQYw)

## Importación de un módulo o algoritmo existente


Por otro lado, desde el asistente de creación también existirá la posibilidad de importar ficheros al proyecto (véanse las figuras que se muestran a continuación).

![Importar 1](https://www.assembla.com//spaces/cplie/documents/aratQovmSr5B7ddmr6CpXy/download/aratQovmSr5B7ddmr6CpXy)

![Importar 2](https://www.assembla.com//spaces/cplie/documents/aJKIvUvmSr5yKiacwqjQYw/download/aJKIvUvmSr5yKiacwqjQYw)

![Importar 3](https://www.assembla.com//spaces/cplie/documents/a4dlAOvmSr5BBcdmr6CpXy/download/a4dlAOvmSr5BBcdmr6CpXy)

![Importar 4](https://www.assembla.com//spaces/cplie/documents/b45TJEvmSr5yKiacwqjQYw/download/b45TJEvmSr5yKiacwqjQYw)

## Validar proyecto


A medida que se va escribiendo, el programa notificará de los errores o avisos (warnings) que se cometan (véanse las figuras que se muestran a continuación).


![Validación 1](https://www.assembla.com//spaces/cplie/documents/cLQF5qvmSr5yNcacwqjQXA/download/cLQF5qvmSr5yNcacwqjQXA)

![Validación 2](https://www.assembla.com//spaces/cplie/documents/c4H7VEvmSr5yNcacwqjQXA/download/c4H7VEvmSr5yNcacwqjQXA)


## Ejecutar proyecto


Para ejecutar el proyecto se debe hacer click derecho sobre el directorio del proyecto y se elegirán las opciones Build Project y posteriormente, Run as > Local C/C++ Application (véanse las figuras que se muestran a continuación).

![Ejecución 1](https://www.assembla.com//spaces/cplie/documents/dIEMgEvmSr5yFcdmr6bg7m/download/dIEMgEvmSr5yFcdmr6bg7m)

![Ejecución 2](https://www.assembla.com//spaces/cplie/documents/dXjmOevmSr5AJcdmr6bg7m/download/dXjmOevmSr5AJcdmr6bg7m)

![Ejecución 3](https://www.assembla.com//spaces/cplie/documents/aag6sivmWr5yKiacwqjQYw/download/aag6sivmWr5yKiacwqjQYw)

## Medir calidad con SonarQube


Para medir la calidad de los recursos del proyecto se debe ejecutar la siguiente orden desde consola en el directorio raíz del proyecto a analizar:

`sonar-runner`

A continuación, se accede a la URL donde se haya configurado el servidor (por defecto la URL será localhost:9000) de SonarQube y se podrá visualizar la lista de proyectos que se hayan analizado con SonarQube Runner siguiendo el proceso anteriormente mencionado (véase la figura que se muestra a continuación).

![SonarQube 1](https://www.assembla.com//spaces/cplie/documents/b7visOvmWr5BC7dmr6CpXy/download/b7visOvmWr5BC7dmr6CpXy)

Finalmente, accediendo al análisis de cada proyecto se podrá visualizar los datos más relevantes del proyecto y el resultado de la aplicación de las métricas, mostrando los avisos correspondientes (véase la figura que se muestra a continuación).

![SonarQube 2](https://www.assembla.com//spaces/cplie/documents/dT5VdQvpar5yjgdmr6CpXy/download/dT5VdQvpar5yjgdmr6CpXy)


El conjunto de métricas disponibles es:

* Métrica que determina si el nombre de una variable es demasiado extenso.

* Métrica que determina si se hace un uso excesivo de las variables globales.  

* Métrica que determina si el programa principal contiene demasiada funcionalidad.

* Métrica que determina si se hace uso de la especificación (comentarios descriptivos previos a cada subproceso) correctamente.