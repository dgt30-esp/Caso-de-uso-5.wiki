Estos *endpoints* devuelven la información sobre los tipos de datos que pueden conformar el evento.

#### Tipos de Baliza

- Method: GET

- URL: {baseUrl}/masterTables/v1/**beaconTypes**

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
      },
      {
          "id": 3,
          "name": "Intermediate"
      },
      {
          "id": 4,
          "name": "Unique"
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
          "name": "Activation"
      },
      {
          "id": 2,
          "name": "Actived"
      },
      {
          "id": 3,
          "name": "Deactivation"
      }
  ]
  ```

#### Tipos de Dispositivos

- Method: GET

- URL: {baseUrl}/masterTables/v1/**deviceTypes**

- Devuelve lista de elementos (id, name)
  
  ```json
  [
      {
          "id": 1,
          "name": "V2"
      },
      {
          "id": 2,
          "name": "Aspa-Flecha"
      }
  ]
  ```