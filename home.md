El **caso de uso 5** está dedicado a la información relativa a eventos dinámicos como vehículos especiales.

El objetivo de este caso de uso es recopilar y publicar información en tiempo real de la localización de transportes especiales que previamente han sido autorizados por DGT.

Se persigue remitir a la plataforma las coordenadas x,y por parte del vehículo especial para permitir que sea detectado por otros vehículos más allá de la línea de visión directa.

Todas las peticiones que se realicen a la API deben ser enviadas a la
siguiente URL (URL base):

> https://use-case-5-dev.cmobility30.es:8443

## Publicación

Para **publicar** información se dispone una API REST:

- Los detalles generales para realizar una petición:

> [General · (cmobility30.es)](https://gitlab.cmobility30.es/dgt3.0_esp/general/-/wikis/home)

- Los detalles de las tablas maestras y datos que pueden componer el evento:

> [Tablas Maestras](publicacion/Tablas-Maestras)

- Información relativa al evento que se debe enviar:

> [Evento](publicacion/Evento)

## Suscripción

La parte de suscripción al servicio del caso de uso 5 se hará mediante el protocolo MQTT.

**MQTT (MQ Telemetry Transport)** es un protocolo de mensajería que se usa como un método simple y liviano para transferir datos hacia/desde dispositivos de baja potencia.

El protocolo admite un único patrón de mensajería, el patrón **Publicar-Suscribir**: cada mensaje es publicado en un tópico al que se debe suscribir para recibir la información.

La suscripción al servicio de este caso de uso deberá ser mediante el tópico:

> usecase5/events

Ver más información y un ejemplo de conexión [aquí](https://gitlab.cmobility30.es/dgt3.0_esp/general/-/wikis/MQTT).

#### Información Disponible:

La información que se está publicando en el entorno de desarrollo es una simulación con información no real que va cambiando a lo largo del día. De forma que se pueda probar la interface de consumo.
