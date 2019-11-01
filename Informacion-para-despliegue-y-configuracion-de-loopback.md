Dependencias que se necesitan instalar para el funcionamiento correcto del api:

* Loopback cli = npm install -g loopback-cli
* Automigracion = npm install --save loopback-component-auto-migrate

Es necesario tener estas dos instalaciones para el despliegue del api.

1. ** Si se quiere especificar el nombre y el puerto del api:**
* En el archivo **/server/config.json**, se encuentran las caracteristicas principales para el despliegue del aplicativo, se puede configurar los campos:

* {
  **"restApiRoot": "/api",**   //se puede cambiar como inicia la api en los endpoints
  **"host": "0.0.0.0",**       //el host si se tiene
  **"port": 3000,**            //el puerto en el cual despliega la aplicacion
  "remoting": {
    "context": false,
    "rest": {
      "handleErrors": false,
      "normalizeHttpPath": false,
      "xml": false
    },
    "json": {
      "strict": false,
      "limit": "100kb"
    },
    "urlencoded": {
      "extended": true,
      "limit": "100kb"
    },
    "cors": false
  },
  "logoutSessionsOnSensitiveChanges": true
}

