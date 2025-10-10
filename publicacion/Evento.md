El evento es la parte principal de esta API de ingesta de datos. En este elemento es donde se va a enviar a la plataforma la información del evento generado por cada uno de los dispositivos en tiempo real.

- Method: POST

- URL: {baseUrl}/v1/**events**

- Body:
  
  ```json
  {
      "actionId": "CLI_235",
      "beaconId": "cff92179-dc0a-47da-bd9e-5e9c5b14d251",
      "beaconTypeId": 1,
      "deviceTypeId": 1,
      "timestamp": "2021-03-15T13:34:00.000Z",
      "lon": -3.45368,
      "lat": 40.36586,
      "eventTypeId": 1,
      "hdop": 1,
      "speed": 120
  }
  ```
  
  **\* = Campo requerido**
  
  - actionId * (texto): Identificador único del evento
  
  - beaconId * (texto): identificador único de la baliza (por ejemplo, la MAC)
  
  - beaconTypeId * (número entero): identificador del tipo de baliza. Posibles valores en /beaconTypes. 1 = Start, 2 = End, 3 = Intermediate, 4 = Unique

  - deviceTypeId * (número entero): identificador del tipo de dispositivo. Posibles valores en /deviceTypes. 1 = V2, 2 = Aspa-Flecha
  
  - timestamp * (fecha UTC): fecha y hora en formato UTC del momento en el que el evento se ha generado. Es necesario que sea de un máximo de 30 segundos de antiguedad con respecto a la hora UTC. La fecha debe finalizar con el caracter 'Z' que marca que está en UTC
  
  - lon * (número decimal): longitud de coordenadas de tipo WGS 84 donde se ha generado el evento
  
  - lat * (número decimal): latitud de coordenadas de tipo WGS 84 donde se ha generado el evento
  
  - eventTypeId * (número entero): identificador del tipo de evento. Posibles valores en /eventTypes. 1 = Activation, 2 = Actived, 3 = Deactivation
  
  - hdop * (número entero): valor DOP para determinar la calidad de la información del GPS. Más información [aquí](https://en.wikipedia.org/wiki/Dilution_of_precision_(navigation))
  
  - speed * (número decimal): velocidad en kilómetros por hora a la que se encuentra el elemento en el momento que envía el evento

#### Requisitos

Con objeto de mantener la calidad de los mensajes se aplicarán los siguientes requisitos al contenido de los mensajes:

- La posición geográfica debe estar contenida en el territorio español

- Se establece una frecuencia de envío de mensajes máxima de un mensaje cada 10 segundos

- La posición proporcionada por el GPS no debe tener un error mayor a 5 metros

- Se requiere una antigüedad máxima de 15 segundos con respecto a la hora UTC para todo tipo de vehículos

- Se establece a continuación el orden y cantidad de los mensajes:
  1. Eventos de tipo **Activation**, un único mensaje (opcional).
  2. Eventos de tipo **Actived**, tantos mensajes cómo dure la actividad.
  3. Eventos de tipo **Deactivation**, un único mensaje.