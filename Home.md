# **ESTACIÓN METEOROLÓGICA**

![Logo](https://image.ibb.co/gigj2w/Logo.jpg)
## Descripción del producto
![Estacion meteorologica](https://image.ibb.co/gD8dvG/1.png)

Esta estación meteorológica de bajo costo permite al usuario estar enterado sobre las condiciones climáticas del ambiente en una determinada zona geográfica en tiempo real. Está desarrollada principalmente para la instalación en cultivos agrícola y así monitorizar las condiciones climáticas para tomar decisiones sobre el cultivo.

![](https://image.ibb.co/hhFzXm/overview1.png)

## Visualización de los datos

Se ofrece al usuario una interfaz de visualización por medio de gráficas de las variables de temperatura, humedad relativa del ambiente y radiación. Los datos que se visualizan en la plataforma están actualizados en tiempo real para permitir a los usuarios conocer las condiciones actuales y de estas variables climáticas, al igual que conocer el historial de las mismas.
### Temperatura
![T](https://image.ibb.co/cgmhpb/temp.png)
## Humedad
![hum](https://image.ibb.co/kDov9b/humedad.png)
### Irradiancia
![irr](https://image.ibb.co/iKpVaG/irradi.png)

## Introducción

Con el avance de la tecnología y  la necesidad de las personas de conocer el comportamiento de muchas variables físicas  permitan tomar decisiones sobre algún tema de su interés.  Se ha desarrollado este proyecto inicialmente con fines agrícolas para que las personas interesadas en este campo, puedan conocer no solo las condiciones  climáticas actuales, si no que a partir de los registros que se encuentran disponibles en la plataforma, se puedan desarrollar patrones climáticos que permitan a los usuarios obtener ventajas de estos.

Este proyecto tiene como finalidad medir  variables físicas (temperatura, humedad y radiación) para desarrollar un sistema que permita prever las condiciones meteorológicas para el uso en diferentes ámbitos como la agricultura, la meteorología, entre otros. La principal ventaja frente a otros sistemas actuales del mercado es el bajo costo ya que los estaciones meteorólogas actuales  tienen un alto costo comercial.

# Datos Técnicos

En esta sesión se describe el funcionamiento técnico del la estación meteorológica, con los respectivos diagramas, comunicación utilizada y descripción del proceso de desarrollo.
## Componentes utilizados

Para el desarrollo de este proyecto se desarrollo un placa para comunicar el sistema embebido con un procesador alterno, los componentes utilizados para el desarrollo del proyecto son:
*  Un chip omega2++
*  Un procesador STM32
*  Senor de temperatura y humeda DTH11
*  Una celda fotovoltaica  como sensor de irradiancia
*  La programación se realizó en ChibiOS
 

## Descripción del funcionamiento

![](https://image.ibb.co/iu8ghw/DIAGRAM.png)


 Los sensores se comunican con el STM32 por medio de un protocolo de comunicación,  este recibe la información o los datos de las diferentes variables medidas (Temperatura, humedad e irradiancia). Por medio de comunicación serial, el STM32 envía los datos recolectados al chip Omega2 donde son organizados y enviados a un servidos para ser mostrados a los usuarios.

### Comunicación

Gracias al chip OMEGA2 con el que cuenta la estación, es posible el intercambio de información con la red ya que este dispositivo cuenta con un módulo wifi que permite crear un hosting para almacenar información y acceder a esta desde cualquier lugar del mundo con una conexión a internet. 

La siguiente figura muestra la un diagrama general de la comunicación entre los sensores y el STM32.

![](https://image.ibb.co/g9Wnpb/sensores.png)

### Sensor DTH11 

![DTH11](https://image.ibb.co/cQdQ9b/DHT11_Sensor1.jpg)

Este sensor no utiliza una interfaz serial estándar como I2C, SPI o OneWire, si no que requiere su propio protocolo para comunicarse a través de un solo hilo. Es un protocolo es simple que puede ser implementado usando los pines de I/O en un 
 en cualquier dispositivo.

 Se inicia la comunicación con el DHT11 manteniendo la linea de datos en estado bajo durante al menos 18 ms. Luego el DHT11 envía una respuesta con un pulso a nivel bajo de 80 uS y luego deja “flotar” la linea de datos por otros 80 uS. La siguiente figura, se aprecian tanto el pulso enviado por el STM (color rojo) y la respuesta del sensor (color azul).

![Protocolo](https://www.geekfactory.mx/wp-content/uploads/2013/07/dht11_sensor_protocolo_inicio.jpg)
Los datos binarios se codifican según la longitud del pulso alto. Todos los bits comienzan con un pulso bajo de 50 uS, luego viene un pulso alto que varía según el estado lógico o el valor del bit que el DHT11 desea transmitir. Se utilizan pulsos de 26-28 micro-segundos para un 0 y pulsos de 70 micro-segundos para un 1 y se repiten hasta un total de 40 bits.

Interpretación:
* Se transmiten 40 bits (5 bytes) en total
* El primer byte que recibimos es la parte entera de la humedad relativa (RH)
* El segundo byte es la parte decimal de la humedad relativa que para este sensor es 0.
* El tercer byte es la parte entera de la temperatura.
* El cuarto byte es la parte decimal de la temperatura, también es 0 en este sensor.
* El ultimo byte es la suma de comprobación (checksum), resultante de sumar todos los bytes anteriores

_[Aquí](http://embedded-lab.com/blog/measurement-of-temperature-and-relative-humidity-using-dht11-sensor-and-pic-microcontroller/) puede consultar más información sobre el sensor y el protocolo_

### Sensor de irradiancia
Dado que la idea principal del proyecto es hacer una estación meteorológica de bajo costo, pero actualmente en el mercado los sensores que permiten medir la irradiancia tienen altos costos. Se ha decidido utilizar una celda fotovoltaica como reeplazo a estos sensotes.
A partir de la corriente generada por la celda en corto circuito, se puede obtener una buena estimación de la radiación con un error inferior al 5% en comparación con los datos obtenidos con un piranometro. Para utilizar la celda como sensor, primero se realizó una caracterización de la celda midiendo la corriente de corto circuito y registrando simultaneamente los datos de irradiancia medidos por un piranometro. La siguiente figura muestra  los datos medidos en la calibración y la relación entre los dos valores.
![medicion](https://image.ibb.co/kxTvaG/relacion.png)
![relacion](https://image.ibb.co/i5yvaG/celda_Carac.png)


Para medir la corriente en corto circuito se utiliza una resistencia shunt, esta resistencia debe ser de precisión para obtener una medida de tensión y a partir de ese dato obtener la corriente que circula por el circuito. Dado que la medida sensada en analógica, se debe utilizar un convertidor ADC que se implementa por medio de hardware. Esta conversión consiste de declarar un pin como entrada para estar leyendo la señal constantemente. La señal medida se toma como referencia a una tensión cero Vref(-) y a una tensión máxima Vref(+), al tomar el valor de tensión en el pin se le asigna un número entre 0 y un valor máximo que se puede obtener con la cantidad de bits que se tienen disponibles por el conversor.

_[Aquí ](http://www.onmyphd.com/?p=analog.digital.converter) se puede consultar más información sobre la conversión ADC_

## Comunicación con el servidor

Para la comunicación desde la Onion con con el servidor se utiliza un conjunto de herramientas conocidas como ELK. Son herramientas de código abierto que se combinan para crear una herramienta de administración de registros permitiendo la monitorización, consolidación y análisis de logs generados en múltiples servidores, estas herramientas son: ElasticSearch, Logstash y Kibana. También pueden ser utilizadas como herramientas independientes, pero la unión de todas ellas hace una combinación perfecta para la gestión de registros.

ElasticSearch: Motor de búsquedas y análisis donde se almacenan los datos ya optimizados por la indexación, distribuido, tolerante a fallos y alta disponibilidad.

Logstash: Lee los datos de diferentes fuentes simultáneamente, tratarlos en la medida que necesitemos para luego finalmente poder almacenarlos en este caso en ElasticSearch.

Kibana: Permite Visualizar los datos que se encuentran almacenados en ElasticSearch, permitiendo dar forma a sus datos de manera personalizada, en pocas palabras, es la interfaz para la visualización y análisis de datos.

La siguiente figura muestra el flujo información desde. Logstash toma los logs y los transforma según lo especificado por el usuario para ser almacenado en ElasticSearch y luego ser mostrados por kibana.
 
![elk](https://dc722jrlp2zu8.cloudfront.net/media/django-summernote/2017-10-09/6d21d3cf-9676-41a6-9882-0d57db65ca14.jpg)


_[Aquí](https://logz.io/learn/complete-guide-elk-stack/) se puede obtener más información sobre estas herramientas._

## ChibiOS
ChibiOs es un sistema operativo en tiempo real ( RTOS ), destinado a atender las solicitudes de aplicaciones en tiempo real y por lo tanto debe ser capaz de procesar los datos de bucle y por lo general sin los retrasos o cuellos de botella.
Este OS está diseñada para aplicaciones profundamente arraigadas en tiempo real, donde la eficiencia y la ejecución de código compacto son requisitos importantes. Este RTOS se caracteriza por su alta potabilidad, tamaño compacto  sobre todo, por su arquitectura optimizada para la conmutación de contexto de procesos extremadamente eficiente.
![CHIBIO](https://image.ibb.co/jvfQaG/Capture.png)

### ICU DRIVER
Este módulo implementa un controlador genérico de UCI (unidad de captura de entrada. 
La siguiente figura muestra la máquina de estados del módulo.

![icu](http://chibios.sourceforge.net/html/dot_inline_dotgraph_11.png)

Este controlador abstrae una unidad de captura de entrada genérica compuesta por:
* Un preescalador de reloj.
* Un contador ascendente principal.
* Dos registros de captura activados por los bordes ascendentes y descendentes de la entrada muestreada.

Después de la activación, la unidad de la ICU puede estar en uno de los siguientes estados en cualquier momento:
* ICU_WAITING , esperando la primera señal de inicio.
* ICU_ACTIVE , después de una señal de inicio.
* ICU_IDLE , después de una señal de parada.
### ADC DRIVER
Este módulo implementa un controlador genérico ADC (convertidor analógico a digital) que admite una variedad de modos de búfer y conversión. La siguiente figura muestra la maquina de estados del módulo.

![ADC](http://chibios.sourceforge.net/html/dot_inline_dotgraph_6.png)

Modos de conversión ADC

El controlador admite varios modos de conversión:

* One Shot: el controlador realiza una conversión de grupo único y luego se detiene.
* Linear Buffer: el controlador realiza una serie de conversiones grupales y luego se detiene. Este modo es como una conversión de una toma repetida N veces, el puntero del búfer aumenta después de cada conversión. 
* Circular Buffer: al igual que el modo lineal, pero la operación no se detiene cuando se llena el buffer, se reinicia automáticamente con el puntero del buffer envolviendo la base del buffer.

### Posibilidades de fallo y comparacion con otros sitemas actuales

En el mercado existen diferentes soluciones para poder realizar medición variables físicas, con la finalidad de controlar de irrigación de plantas y la cantidad de luz que reciben entre otras cosas pero muchas están limitadas por el costo junto con la poca posibilidad de acceder las diferentes variables de manera remota, con esto en mente se propuso un sistema de recolección de datos de manera inalámbrica que le facilite al agricultor el acceso a la información. Sin embargo se tienen algunas  limitaciones como son: en campo son la dificultad para encontrar un punto de acceso a internet en el sitio de cultivo, otra limitante es la exposición del producto a diferentes condiciones ambientales lo cual puede afectar su funcionamiento.

###### diagrama de flujo del proyecto 
![](https://lh3.googleusercontent.com/mGm3P7IerrMCHrZt0VglvYEFsTJeu1gSVe86lyZsRq-cj8OuGkizTzZJdEXqU_PMKT1dgsxW3-7yIrjGvh7uf7RG8r_mXdCMZ448GhSXEtzVSxzmtk_lopsz1-0rWhP2qRARLb9zuW0AsP96mHUN48Veg4Az6LdSYGmRAgdyZJYOL2J3NjenbiMn7j5Sh-NIqmh84WfcLEmAG1ldU8GepAoW92vnVj9y0mLKxFcl3-_2lE2gdFYPpsZg7Fx-sxEdkKHebwKOWPJJlkvAczcZ9CzX0755pOdv9xREVOuwLT1oTtkGzQMPNDHpwkvtEfdc-XLq92OGqoOjbT7TZGvh11AIX0ZEH6w3IB0aBz71ymp9m9Kf4_P7pPE0Rdh7GKoYbXJI1-qYaSC02aEmeRYwiyR9WC6iCF_6BasbHqSDho6S__5uf_o57ydTeA8SH7a1w6PTvZyGlTaL57gkQgbvdJTsmDoPgB-gzW6YWNQM3uVRiWHC1Rje84m2IzRH6UxXYekvuXTQcSv-kDdRtM1otYGm7umT5c001J1YrN45VL0DBUKIUlPqQI5rPdm36oL7NaZb5OZHTyikF5kNipkE5uTXaq7KJtoZndBd6V0f8ildWVHgfe_oleTVblH4AC4ourr_soNxm5oP68y-0N7i_JqZ06w=w174-h339-no)

###### Conexion STM32

![](https://lh3.googleusercontent.com/dyP0pdG7flRqYFfqrzqDMXkBBK-X4I64PbjEkIZoPZQaE5R5wIRZzkJfZnD_CTl-kzmjtW4mWxnyjCvizbzxt1FhhH6DGxkJ4qrxT6BssP8PpNZc5vMpBH037nSxl3i6sbUSEeBWwXu4YHaoiVthIBt-zv-ms3PuhBfcQx7nkzozyMmVp3MzCAltj_Tt77PFKIEypEVRmxvqtW1OVOuzR_nT9ovOjMigah7Ea4MSiYI6zkSoX7i0Sddfhtbx8zQAOXK0_kMeFya_673MRL90_A92TdqNOce-JuzplegDLJwSXM7IBxngc4d-kKLhqjNuq_09HQjK0pKba18K5USaB9Cd3xwkSGcUuJTbmMuBh77FIxrApP2ObZs6rV4LUNIKRPilQDcDCO74O-XqFwuFEIjgot8t9Jqoggz7YVKp99s8AgCNphsB4UtWneZnpfa9NT7sQWAcJY6T30_GhPm9HlphHudKWtn3acN3Zc1jY12C-LHo2b05O-rcKvMD3r-uMNX5PSKSRcTHtrIdq6mnPXkiT-A19Y8g3cvGXtTuxJoGZosRU9BTUEwACOP6FoxR1D2uBnpOy0kq9IvY1nVoRY5gxa8xEs4QMA=w618-h323-no)