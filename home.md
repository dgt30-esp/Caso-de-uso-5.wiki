El **caso de uso 5** está dedicado a la información relativa a eventos dinámicos como vehículos especiales.

El objetivo de este caso de uso es recopilar y publicar información en tiempo real de la localización de transportes especiales que previamente han sido autorizados por DGT.

Se persigue remitir a la plataforma las coordenadas x,y por parte del vehículo especial para permitir que sea detectado por otros vehículos más allá de la línea de visión directa.

La plataforma cuenta con dos funcionalidades diferenciadas para la **publicación (envío)** y para la **suscripción (recepción)** de información. La primera es a través de una API REST ~~y la segunda a través de un servicio MQTT en tiempo real~~. 

Tanto la funcionalidad de publicación como de suscripción requieren de certificados de acceso distintos que deben ser solicitados y suministrados por DGT 3.0. Estos certificados, de no haber sido solicitados ya, se deberán solicitar a *soporte@cmobility30.es*. 

**Todo lo relacionado con MQTT está temporalmente deshabilitado.**

A continuación se muestran las URLs con las que se accede a cada funcionalidad:

| Modo        | URL                                   | Descripción                                                         |
| ----------- | ------------------------------------- | ------------------------------------------------------------------- |
| Publicación | https://pre.cmobility30.es/use-case-5 | Endpoint del entorno de integración de clientes para la publicación |
| ~~Suscripción~~ | ~~mqtt://mqtt.pre.cmobility30.es:8883~~   | ~~Endpoint del entorno de integración para la suscripción~~             |

A continuación se describen las dos funcionalidades.

## Publicación

Este caso de uso dispone de una API REST para la publicación (envío) de los datos por parte de las empresas que así lo deseen. En los siguientes apartados se pueden encontrar los detalles de esta:

- Los detalles generales para realizar una petición:

> [General · (cmobility30.es)](https://github.com/dgt30-esp/General/wiki)

- Los detalles de las tablas maestras y datos que pueden componer el evento:

> [Tablas Maestras](https://github.com/dgt30-esp/Caso-de-uso-5/wiki/Tablas-Maestras)

- Información relativa al evento que se debe enviar:

> [Evento](https://github.com/dgt30-esp/Caso-de-uso-5/wiki/Evento)

## Suscripción

~~Este caso de uso también dispone de un servicio de suscripción (recepción) de datos por parte de las empresas que así lo deseen mediante el protocolo MQTT. A continuación se pueden encontrar los detalles de esta:~~

**~~MQTT (MQ Telemetry Transport)~~** ~~es un protocolo de mensajería que se usa como un método simple y liviano para transferir datos hacia/desde dispositivos de baja potencia.~~

~~El protocolo admite un único patrón de mensajería, el patrón **Publicar-Suscribir** y cada mensaje es publicado en un tópico al que se debe suscribir para recibir la información.~~

~~La suscripción al servicio de este caso de uso deberá ser al tópico:~~

> ~~usecase5/events~~

~~En el tópico se publican los eventos en formato JSON. Aquí se puede ver un ejemplo:~~

```json
​​​​​​​​{
 "actionId": "CLI_235",
 "beaconId": "cff92179-dc0a-47da-bd9e-5e9c5b14d251",
 "beaconTypeId": 1,
 "timestamp": "2021-06-02T13:34:56.747Z",
 "lon": -4.304818,
 "lat": 41.312456,
 "eventTypeId": 1,
 "speed": 85,
 "provinceId": 40,
 "road": "A-601",
 "pk": 64.73,
 "direction": "UP"
}​​​​​​​​
```

- ~~actionId (texto): Identificador único del evento~~

- ~~beaconId (texto): identificador único de la baliza (por ejemplo, la MAC)~~

- ~~beaconTypeId (número entero): identificador del tipo de baliza. 1 = Start, 2 = End, 3 = Intermediate, 4 = Unique~~

- ~~timestamp (fecha UTC): fecha y hora en formato UTC del momento en el que el evento se ha generado. Es necesario que sea de un máximo de 30 segundos de antiguedad con respecto a la hora UTC. La fecha debe finalizar con el caracter 'Z' que marca que está en UTC~~

- ~~lon (número decimal): longitud de coordenadas de tipo WGS 84 donde se ha generado el evento~~

- ~~lat (número decimal): latitud de coordenadas de tipo WGS 84 donde se ha generado el evento~~

- ~~eventTypeId (número entero): identificador del tipo de evento. 1 = Activation, 2 = Actived, 3 = Deactivation, 4 = Forced deactivation~~

- ~~speed (número decimal): velocidad en kilómetros por hora a la que se encuentra el elemento en el momento que envía el evento~~

- ~~provinceId (número entero): identificador de la provincia donde se genera el evento según el [INE](https://www.ine.es/daco/daco42/codmun/cod_provincia_estandar.htm)~~

- ~~road (número entero): nombre oficial de la carretera donde se genera el evento~~

- ~~pk (número entero): punto kilométrico donde se genera el evento~~

- ~~direction (texto): dirección de la carretera donde se genera el evento. UP = Sentido ascendente, DOWN = Sentido descendente, UNKNOWN = Desconocido~~

~~Se puede encontrar más información y un ejemplo de conexión [aquí](https://github.com/dgt30-esp/General/wiki/MQTT).~~

**Nota:** *La información que se está publicando en el entorno de desarrollo es una simulación con información no real que va cambiando a lo largo del día, de forma que se pueda probar la interface de consumo.*

## Errores

Como se ha indicado anteriormente, todas las respuestas HTTP que no sean **200 – OK**, se pueden considerar **inválidas**. El formato de la respuesta de error es como el siguiente ejemplo:

```json
{
    "status": 401,
    "code": 1,
    "message": "User not found or valid"
}
```

*Esto no aplica para el **Caso de Uso 9 - Grúas**. La información relativa a los errores en ese caso se puede encontrar aquí.

Estos errores tendrán tres categorías principales:

#### Error de Autentificación

- HTTP Status: **401 - Unauthorized**
  
  | Code | Message                 |
  | ---- | ----------------------- |
  | 1    | User not found or valid |

#### Error de Cliente

- HTTP Status: **400 - Bad Request**
  
  | Code | Message                                                             |
  | ---- | ------------------------------------------------------------------- |
  | 0    | Authenticate                                                        |
  | 2    | Entity ID not found                                                 |
  | 3    | Missing required property                                           |
  | 4    | The entity received cannot be proccessed                            |
  | 5    | Incorrect token received                                            |
  | 6    | Expired token received                                              |
  | 7    | There is an error with the token provided. Please request a new one |
  | 8    | No token received                                                   |
  | 9    | Required request body is missing                                    |
  | 10   | Event is marked as expired by timestamp                             |
  | 11   | Missing request header                                              |
  | 12   | Access denied role                                                  |

En el caso de obtener un *error 3 - Missing required property* la respuesta obtenida tendrá un valor en el *message* que nos indicará los campos que faltan por enviar:

```json
{
    "status": 400,
    "code": 3,
    "message": "[deviceTypeId: must not be null, deviceUseTypeId: must not be null, informationQualityId: must not be null]"
}
```

#### Error de Servidor

- HTTP Status: **500 - Internal Server Error**
  
  | Code | Message        |
  | ---- | -------------- |
  | 13   | Internal error |
