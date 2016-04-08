# ¿Qué es Openshift?

Openshift es una plataforma para poner servidores en la nube. Funciona con un sistema de **gears** o engranajes y cartuchos o **cartridges**. Cada cartucho puede ocupar 0-X engranajes; por ejemplo, uestro proyecto en Openshift tiene un cartucho de Tomcat 7 que ocupa un engranaje, junto a un cartucho (cartridge) de PostgreSQL 9.2 que no ocupa ningún engranaje.

Openshift tiene asociado un repositorio privado de Github para cada aplicación desplegada. Este repositorio solo es accesible si hacemos `ssh` a la aplicación y no se registra de ninguna manera en la página de Github, así que necesitamos sincronizarlo con un repositorio en Github para que quede constancia de nuestros cambios en Github.

Además, Openshift cuenta con un sistema de scripts (las máquinas que alojarán nuestros servidores tienen Sistema Operativo Redhat, Linux), los **action hooks*. Estos scripts se ejecutan en diversos momentos del despliegue: por ejemplo, el script __pre_start__ se ejecuta antes de comenzar el proceso de despliegue. Conviene no tocar estos scripts si no se tiene mucha idea de lo que se está haciendo.

# Nuestra aplicación en Openshift

Nuestra aplicación consta de dos servidores: el **servidor Java** que vamos a desarrollar y el **servidor de Geoserver** en el que tenemos que apoyarnos. Por un lado, el servidor Java se compilará con el pom.xml de Maven, que lanzará también los tests si es necesario, etc. Por el otro lado, se desplegará el servidor de Geoserver gracias a los action hooks mencionados antes.

## ¡Importante! Tutorial para comenzar a trabajar en la aplicación con Openshift

Antes de nada, para empezar a trabajar en Openshift es necesario que tengamos instaladas las client tools de Openshift (mirar el tutorial de setup de Openshift). Dado que vamos a trabajar con Eclipse, es más que recomendable descargarse el plugin mencionado en el tutorial (JBoss).

Entonces, una vez tengamos las client tools instaladas y configuradas y JBoss en el programa Eclipse que vayamos a utilizar, podemos continuar al siguiente paso: **Descargarnos el repositorio de Openshift y realizar las últimas tareas de configuración**.

   Para descargarnos el repositorio de Openshift, tendremos que abrir Eclipse. Crearemos un nuevo proyecto con New > Other..., y seleccionaremos la Openshift Application. Introduciremos nuestro e-mail y la contraseña y seleccionaremos la opción de utilizar una aplicación Openshift ya existente.

   Seleccionamos la aplicación que nos corresponde en el menú emergente y en la siguiente pestaña, decimos dónde queremos alojar localmente la aplicación. Por último, finalizamos y la aplicación se descargará. Es posible que tarde un tiempo en descargarse, pues hay un archivo (el WAR que contiene el servidor de Geoserver) que pesa más de 60 MBs.

   Una vez con la aplicación descargada, tendremos que abrir desde el explorador de Windows la carpeta donde se descargó dicha aplicación y hacer doble clic en el archivo `init.bat`.

   El archivo `init.bat` solo debe ejecutarse una vez, cuando se descarga por primera vez la aplicación. Este archivo añadirá a __origin__ el repositorio de Github, de forma que cuando realicemos la operación `git push origin`, los cambios se suban a Openshift y Github. Es importante remarcar también que a día 25/03/2016 se puede subir a ambos repositorios con la aplicación de escritorio de Github y con el comando commit and push, o push a secas, de Eclipse. No obstante, desde la aplicación de escritorio de Github no se muestran los mensajes de feedback de Openshift, por lo que no recomiendo utilizar la aplicación de Github para esto. Desde Eclipse sí que se muestran estos mensajes, tanto los de Openshift como los de Github.

   Otra cuestión que merece ser nombrada es que **NO** se debe borrar nada de la carpeta geoserver_data o los archivos de Geoserver que hay en la raíz del repositorio. Además, es imprescindible que no toquéis el WAR de web-apps/ de ninguna manera, porque Github guarda cada cambio en cada objeto, y este en particular pesa 60 MBs, y solo podemos utilizar 1 GB de espacio de disco duro por aplicación en Openshift.