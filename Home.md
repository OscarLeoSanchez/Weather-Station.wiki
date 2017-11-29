# **ESTACIÓN METEOROLÓGICA**

![Logo](https://image.ibb.co/gigj2w/Logo.jpg)
## Descripción del producto
![Estacion meteorologica](https://image.ibb.co/kBMBTR/estacion.png)

![](https://image.ibb.co/hhFzXm/overview1.png)
Esta estación meteorológica de bajo costo para permite al usuario estar enterado sobre las condiciones climáticas del ambiente en una determinada zona geográfica en tiempo real. Está desarrollada principalmente para la instalación en cultivos agrícola y así monitorizar las condiciones climáticas para tomar decisiones sobre el cultivo.
### Visualización de los datos
Se ofrece al usuario una interfaz de visualización por medio de gráficas de las variables de temperatura, humedad relativa del ambiente y radiación. Los datos que se visualizan en la plataforma están actualizados en tiempo real para permitir a los usuarios conocer las condiciones actuales y de estas variables climáticas, al igual que conocer el historial de las mismas.
## Introducción
Con el avance de la tecnología y  la necesidad de las personas de conocer el comportamiento de muchas variables físicas  permitan tomar decisiones sobre algún tema de su interés.  Se ha desarrollado este proyecto inicialmente con fines agrícolas para que las personas interesadas en este campo, puedan conocer no solo las condiciones  climáticas actuales, si no que a partir de los registros que se encuentran disponibles en la plataforma, se puedan desarrollar patrones climáticos que permitan a los usuarios obtener ventajas de estos.

Este proyecto tiene como finalidad medir  variables físicas (temperatura, humedad y radiación) para desarrollar un sistema que permita prever las condiciones meteorológicas para el uso en diferentes ámbitos como la agricultura, la meteorología, entre otros. La principal ventaja frente a otros sistemas actuales del mercado es el bajo costo ya que los estaciones meteorólogas actuales  tienen un alto costo comercial.

# Datos Técnicos
En esta sesión se describe el funcionamiento técnico del la estación meteorológica, con los respectivos diagramas, comunicación utilizada y descripción del proceso de desarrollo.
## Comunicación
Gracias al chip OMEGA2 con el que cuenta la estación, es posible el intercambio de información con la red ya que este dispositivo cuenta con un módulo wifi que permite crear un hosting para almacenar información y acceder a esta desde cualquier lugar del mundo con una conexión a internet.

## Funcionamiento

![](https://image.ibb.co/kRtVNm/sta_Funcionamiento.png)

### Descripción
 Los diferentes sensores se comunican con el STM32 el cual recibe la información o los datos de las diferentes variables medidas (Temperatura, humedad, presión, radiación y velocidad del viento). Por medio de comunicación serial, el STM32 envía los datos recolectados al chip OMEGA2 donde son organizados y enviados a un servidos para ser mostrados a los usuarios.
### Funcionamiento de los sensores
La estación meteorológica utiliza una serie de sensores para tomar datos de las diferentes variables.
- Temperatura: Se utiliza el sensor BME280, este sensor funciona con protocolo SPI e I2C y mide tanto la temperatura, humedad y presión atmosférica.
- Radiación: Dado que la idea principal del proyecto es hacer una estación meteorológica de bajo costo, pero debido a los altos costos en los sensores que miden la radiación, se va a utilizar una celda fotovoltaica. A partir de la corriente generada por la celda en corto circuito, se puede obtener una buena estimación de la radiación con un error inferior al 5% en comparación con los datos obtenidos con un piranometro.
- Velocidad del viento: La velocidad del viento se mide con un encoder conectado por medio de un eje a una veleta que gira con el viento. Con el encoder se cuentan los pulsos y a partir de este dato se obtiene la velocidad a la cual gira el eje para posteriormente hacer una conversión a velocidad lineal y obtener el nuestra variable deseada.
### Comunicación con el servidor
![](https://image.ibb.co/bXnUXm/how_ELKworks.png)
- Logstash: Un agente de recogida de logs en nuestras aplicaciones.

- Elasticsearch: Una base de datos donde almacenar, indexar y buscar los eventos de log de las aplicaciones.

- Kibana: Una aplicación frontend donde los usuarios puedan consultar los eventos más interesantes y estar informados de cualquier incidencia.
### Comunicación con los sensores
![](https://image.ibb.co/iZ2rdR/SPI.png)
