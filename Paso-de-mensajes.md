# Paso de mensajes Servidor-Cliente

## Requisitos de los mensajes

* Se requiere paso de mensajes para establecer las coordenadas de los espacios (pintar polígonos en Leaflet).
* Se requiere paso de mensajes para pedir información de un espacio concreto.
* Se requiere paso de mensajes para actualizar la información de un espacio con la entrada del usuario.

## Versión 0

Los mensajes se pasarán en formato JSON. Cada mensaje del cliente tendrá un código identificador del tipo de mensaje que es. En concreto, para pintar polígonos en Leaflet se utilizará el código 0, para pedir información de un espacio el código 1 y para actualizar la información de un espacio el código 2.

* Pintar polígonos en Leaflet

___Cliente___

    { "operacion" : 0,
      "edificio" : "AdaByron|TorresQuevedo|Betancourt",
      "planta" : 0|1|2|3
    }

___Servidor___

    { "espacios" : [

      { "id" : "idEspacio",
        "coordenadas" : [[
             [x, y],
             [a, b]
        ]]
      },
      ... (repetir esta estructura para cada espacio)

    }

* Pedir información de un espacio

___Cliente___

    { "operacion" : 1,
      "id" : "idEspacio"
    }

___Servidor___

    { "id" : "idEspacio",
      "luz" : true|false,
      "temperatura" : entero,
      "calefaccion" : entero
    }

* Actualizar la información de un espacio

___Cliente___

    { "operacion" : 2,
      "id" : "idEspacio",
      "luz" : true|false, <- si se ha modificado la luz
      "calefaccion" : entero <- si se ha modificado la calefacción
    }

___Servidor___

    { "id" : "idEspacio",
      "luz" : true|false,
      "temperatura" : entero,
      "calefaccion" : entero
    }
