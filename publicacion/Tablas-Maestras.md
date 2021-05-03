Estos *endpoints* devuelven la información sobre los tipos de datos que pueden conformar el evento.

#### Tipos de Baliza

- Method: GET

- URL: {baseUrl}/masterTables/v1/**beaconTypes**

- Devuelve lista de elementos (id, name)
  
  ```json
  [
      {
          "id": 1,
          "name": "Vehiculo grandes dimensiones"
      }
  ]
  ```

#### Tipos de Evento

- Method: GET

- URL: {baseUrl}/masterTables/v1/**eventTypes**

- Devuelve lista de elementos (id, name)
  
  ```json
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

- URL: {baseUrl}/masterTables/v1/**informationQualities**

- Devuelve lista de elementos (id, name)
  
  ```json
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

- URL: {baseUrl}/masterTables/v1/**changeTables**

- Devuelve lista de elementos (id, name, changedTimestamp)
  
  ```json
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
