# API REST

La documentación de esta API ofrece una descripción detallada de los
métodos disponibles, con ejemplos de las respuestas obtenidas, así como
información acerca del uso.

Algunas consideraciones para tener en cuenta:

- La API utiliza JSON Web Tokens para la autentificación.

- Las peticiones de la API deben ser realizadas con peticiones GET o
  POST según el caso.

- Se pueden considerar todas las respuestas que no sean devueltas con
  un código HTTP 200 como un error.

- Todas las respuestas son devueltas en formato JSON excepto la
  autentificación por token que devuelve una cadena de texto plano.

Todas las peticiones que se realicen a la API deben ser enviadas a la
siguiente URL:

> Base URL: https://use-case-5-dev.cmobility30.es:8443/usecase5

## Versión

El versionado de la API se determina en la propia URL. Por ejemplo, para la
versión 1 obtendremos la siguiente URL:

> {baseUrl}/<mark>v1</mark>/XXXX

## Autentificación

- Para usar los métodos de la API, debes obtener un token de acceso válido. Una vez obtengas un token válido, deberás adjuntarlo en las cabeceras HTTP con cada petición que realices a la API y servirá para autentificarte en la API.

- Como paso previo a la obtención del token, se debe poseer el certificado y que la IP esté en la lista de permitidas.

- El **cn **del usuario registrado en el sistema debe ser enviado como parámetro.
  <u>{baseUrl}/v1/token?<mark>cn=prueba</mark></u>
  
  <img src="https://i.loli.net/2021/03/24/jAPwrbJnsd6e7zH.png" title="" alt="2021-03-24-13-25-45-image.png" data-align="center">

- Si la autentificación es válida, obtendrás un token valido que expirará en cierto tiempo. Cuando el token expire, se obtendrá un error **HTTP 400 – Bad Request** con la respuesta como en el siguiente ejemplo. Se deberá pedir un nuevo token para seguir realizando peticiones a la API.
  
  ```
  {
      "status": 400,
      "code": 6,
      "message": "Expired token received"
  }
  ```

- Para realizar peticiones a los métodos de la API, debes adjuntar en las cabeceras de tu petición una cabecera **Authorization **y su valor será Bearer (el tipo de token obtenido) más el valor del token que has obtenido separado por un espacio. Por ejemplo:
  
  ```
  Bearer eyJhbGciOiJIUzUxMiJ9.eyJqdGkiOiJDTW9iaWxpdHkzLjAiLCJzdWIiOiJwcnVlYmEiLCJhdXRob3JpdGllcyI6WyJST0xFX1VTRVIiXSwiaWF0IoxNjE2NDIxMDYyLCJleHAiOjE2MTY0MjQ2NjJ9.N8KimN9_IgtjXX2Wv-rXLKK929mavlkaakxY_NzHVFgN9DWT8bqRVeTaBgL5GbzDfZSPZXDutoVwjdbTEx3FbA
  ```
  
  <img title="" src="https://i.loli.net/2021/03/24/N759fRtgE2PWn8h.png" alt="2021-03-24-13-21-32-image.png" data-align="center">

## Errores

Como se ha indicado anteriormente, todas las respuestas HTTP que no sean 200 – OK, se pueden considerar inválidas. El formato de la respuesta de error es como el siguiente ejemplo:

```
{
    "status": 401,
    "code": 1,
    "message": "User not found or valid"
}
```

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

#### Error de Servidor

- HTTP Status: **500 - Internal Server Error**
  
  | Code | Message        |
  | ---- | -------------- |
  | 10   | Internal error |

## Tablas Maestras

Estos endpoints devuelven la información sobre los tipos de datos que pueden conformar el evento.

#### Tipos de Baliza

- Method: GET

- URL: {baseUrl}/v1/**beaconTypes**

- Devuelve lista de elementos (id, name)
  
  ```
  [
      {
          "id": 1,
          "name": "Vehiculo grandes dimensiones"
      }
  ]
  ```

#### Tipos de Evento

- Method: GET

- URL: {baseUrl}/v1/**eventTypes**

- Devuelve lista de elementos (id, name)
  
  ```
  [
      {
          "id": 1,
          "name": "Start"
      },
      {
          "id": 2,
          "name": "End"
      } 
  ]
  ```

#### Tipos de Calidad de Información

- Method: GET

- URL: {baseUrl}/v1/**informationQualities**

- Devuelve lista de elementos (id, name)
  
  ```
  [
      {
          "id": 1,
          "name": "Good"
      },
      {
          "id": 2,
          "name": "Bad"
      }
  ]
  ```

#### Tablas con cambios

- Aquí se puede encontrar el listado de tablas maestras que han sufrido cambios en sus datos y la fecha de su última modificación para tener un control de estos.

- Method: GET

- URL: {baseUrl}/v1/**changeTables**

- Devuelve lista de elementos (id, name, changedTimestamp)
  
  ```
  [
      {
          "id": 1,
          "name": "event_types",
          "changedTimestamp": "2021-03-23T10:48:20.429"
      },
      {
          "id": 2,
          "name": "information_qualities",
          "changedTimestamp": "2021-03-23T10:48:20.429"
      }
  ]
  ```

## Evento

El evento es la parte principal de esta API de ingesta de datos. En este elemento es donde se va a enviar a la plataforma la información del evento generado por cada uno de los dispositivos en tiempo real.

- Method: POST

- URL: {baseUrl}/v1/**events**

- Body (* requeridos):
  
  ```
  {
      "companyId": "v2client.acme.com",
      "actionId": "CLI_235",
      "dgtId": "DGT_10928",
      "dgtSecurityId": "DGT_SEC_18293",
      "beaconId": "cff92179-dc0a-47da-bd9e-5e9c5b14d251",
      "beaconTypeId": 1,
      "timestamp": "2021-03-15T13:34:00.000",
      "lon": -3.45368,
      "lat": 40.36586,
      "eventTypeId": 1,
      "informationQualityId": 1,
      "speed": 120
  }
  ```
  
  - companyId * (texto)
  
  - actionId * (texto)
  
  - dgtId (texto)
  
  - dgtSecurityId (texto)
  
  - beaconId * (texto): identificador de la baliza
  
  - beaconTypeId * (número entero): identificador del tipo de baliza. Posibles valores en /beaconTypes
  
  - timestamp * (fecha UTC): fecha y hora en formato UTC del momento en el que el evento se ha generado
  
  - lon * (número decimal): longitud de coordenadas donde se ha generado el evento
  
  - lat * (número decimal): latitud de coordenadas donde se ha generado el evento
  
  - eventTypeId * (número entero): identificador del tipo de evento. Posibles valores en /eventTypes
  
  - informationQualityId * (número entero): identificador del tipo de calidad de la información. Posibles valores en /informationQualities
  
  - speed (número decimal): velocidad a la que se encuentra el elemento en el momento que envía el evento
