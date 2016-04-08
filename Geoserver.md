# Cómo agregar Geoserver a nuestra aplicación de Openshift

## Paso 1: crear la aplicación

El primer paso es, obviamente, crear la aplicación. Tiene que ser una aplicación con Tomcat 7 y adicionalmente, PostgreSQL. Esto puede tardar un tiempo. Se puede hacer desde línea de comandos o desde la web.

## Paso 2: descargar Geoserver

El segundo paso es descargar Geoserver. Primero, vamos a descargarnos en nuestra máquina local la nueva aplicación. Después, dentro de la aplicación abrimos una terminal (terminal Git Bash a ser posible - no sé si es realmente necesario que sea Git Bash o puede ser también la terminal de Windows) y copiamos:

`git remote add github -m master https://github.com/thesteve0/geoserver-on-openshift.git`

`git pull -s recursive -X theirs github master`

## Paso 3: configuración

A continuación, entramos desde el sistema de archivos a web-apps/ y cambiamos el nombre de ROOT.war a geoserver.war. Después, en .openshift/action_hooks/ creamos un fichero llamado `deploy` y copiamos dentro:

\#!/bin/bash

echo "Deploying Geoserver application..." 

cp ${OPENSHIFT_REPO_DIR}webapps/geoserver.war ${OPENSHIFT_JBOSSEWS_DIR}webapps/

touch ${OPENSHIFT_JBOSSEWS_DIR}webapps/geoserver.war

Después, guardamos el fichero. Volvemos a la terminal y escribimos:

`git add -A .`

`git update-index --chmod=+x .openshift/action_hooks/*`

A continuación, nos conectamos a la aplicación por medio de `ssh` y escribimos:

`mkdir $OPENSHIFT_DATA_DIR/geoserver_data`

## Paso 4: subir a la nube

Lo último que hay que hacer es subir todo esto que hemos hecho a la nube. Para ello:

`git commit -am "Mensaje"`

`git push origin`

Le costará mucho rato subirlo, pues geoserver.war pesa más de 60 MBs. De todas formas, cuando haya terminado, comprobamos que todo está bien metiéndonos desde el navegador web a la página inicial de nuestra aplicación (para comprobar que no se ha roto) y a \<página inicial\>/geoserver/web. Puede que le cueste mucho cargar, es normal.

## Si no funciona

Si no funciona, [este enlace](http://stackoverflow.com/questions/36162719/how-to-deploy-a-war-and-an-application-on-openshift) podría serte de utilidad.