# Paso de mensajes Servidor-Cliente

## Requisitos de los mensajes

* Se requiere paso de mensajes para establecer las coordenadas de los espacios (pintar polígonos en Leaflet).
* Se requiere paso de mensajes para pedir información de un espacio concreto.
* Se requiere paso de mensajes para actualizar la información de un espacio con la entrada del usuario.

***

## Versión 0

Los mensajes se pasarán en formato JSON. Cada mensaje del cliente tendrá un código identificador del tipo de mensaje que es. En concreto, para pintar polígonos en Leaflet se utilizará el código 0, para pedir información de un espacio el código 1 y para actualizar la información de un espacio el código 2.

* Pintar espacios en Leaflet

___Cliente___

    { "operacion" : 0,
      "edificio" : "AdaByron|TorresQuevedo|Betancourt",
      "planta" : 0|1|2|3
    }

___Servidor___

    { "espacios" : [

      { "id" : "idEspacio",
        "coordenadas" : [
             [x, y],
             [a, b]
        ]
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


***

# Versión 1

Se utilizarán varios servlets para atender las distintas peticiones. En concetro, se utilizará un servlet para devolver las coordenadas de los espacios (los centroides de los espacios o las coordenadas de los polígonos), otro servlet para devolver la información específica de un espacio y un último servlet para actualizar la información de un espacio.

* Pintar espacios en leaflet

___Cliente___

El cliente enviará las peticiones (GET o POST) a "/espacios" con los siguientes parámetros:

    tipo: de tipo String, podrá ser WC, LAB, AULA o DESPACHO.

    edificio: de tipo String, podrá ser TQ, ADA o BETAN.

    planta: de tipo int, podrá ser 0, 1, 2 o 3.

Un ejemplo de petición del cliente podría ser: `smartcampus-smartcampus.rhcloud.com/espacios?tipo=LAB&edificio=ADA&planta=0`

___Servidor___

El servidor devolverá un JSON con la siguiente estructura:

     {
       espacios : [
        {
          id : string,
          coordenadas : [ x, y]
        },
        { ...}
       ]
     }

* Pedir información de un espacio:

___Cliente___

El cliente enviará las peticiones (GET o POST) a "/identificacion" con los siguientes parámetros:

    id: de tipo String.

Un ejemplo de petición del cliente podría ser: `smartcampus-smartcampus.rhcloud.com/identificacion?id=XXX`

___Servidor___

El servidor devolverá un JSON con la siguiente estructura:

     {
       id : string,
       luz : true|false,
       temperatura : entero,
       calefaccion : entero
     }

* Actualizar la información de un espacio

___Cliente___

El cliente enviará las peticiones (GET o POST) a "/actualizacion" con los siguientes parámetros:

    id: de tipo String.
    luz : 0|1.
    temperatura : entero.
    calefaccion : entero.

Los parámetros luz, temperatura y calefacción son opcionales, mandándose solo los que se han actualizado. Un ejemplo de petición del cliente podría ser: `smartcampus-smartcampus.rhcloud.com/actualizacion?id=XXX&luz=0&temperatura=30&calefaccion=20`

___Servidor___

El servidor devolverá un JSON con la siguiente estructura:

     {
       id : string,
       luz : true|false,
       temperatura : entero,
       calefaccion : entero
     }

Tendrá la información actualizada del espacio.