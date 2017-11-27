# **WEATHER STATION**
![Estacion meteorologica](https://image.ibb.co/kBMBTR/estacion.png)
## Introducción
Este proyecto tiene como finalidad medir y permitir el control de diferentes variables físicas: temperatura, presión, humedad. Con la finalidad de hacer un sistema que permita prever las condiciones meteorológicas para el uso en diferentes ámbitos como lo son: la agricultura, meteorología, entre otros. La principal diferencia con los sistemas actuales esta en la posibilidad de subir estos datos a un servidor en el cual ya no sea necesario pasar a recoger los datos manualmente.
## Comunicación
Gracias al chip OMEGA2 con el que cuenta la estación, es posible el intercambio de información con la red ya que este dispositivo cuenta con un módulo wifi que permite crear un hosting para almacenar información y acceder a esta desde cualquier lugar del mundo con una conexión a internet.

## Funcionamiento

![](https://image.ibb.co/kRtVNm/sta_Funcionamiento.png)

### Descripción
 Los diferentes sensores se comunican con el STM32 el cual recibe la información o los datos de las diferentes variables medidas (Temperatura, humedad, presión, radiación y velocidad del viento). Por medio de comunicación serial, el STM32 envía los datos recolectados al chip OMEGA2 donde son organizados y enviados a un servidos para ser mostrados a los usuarios.