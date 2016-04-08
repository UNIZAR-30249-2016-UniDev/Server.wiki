# Antes de nada
Por favor, leer el tutorial entero antes de empezar. Para instalar las client tools y demás, mirad el primer enlace de Referencias, ahí lo explican más detalladamente y con capturas de pantalla. Tener en cuenta la versión de ruby que instalamos; a día 21/03/2016 la última versión de ruby no funciona bien para Openshift. En lugar de esa, se utilizará la versión de Ruby 1.9.3.p551.

# Client tools de OpenShift
Antes de empezar con la instalación de las client tools de OpenShift, se ha de crear una cuenta en [OpenShift](https://www.openshift.com/).

1. Instalar **ruby** (la versión 1.9.3.p551, que se encuentra en los archivos de ruby): 

  Es **muy importante** chequear 
    > Add ruby executables to your path

  Se ha instalado bien si se puede ejecutar el comando `ruby -v`

2. Instalar **git**:
  Si estamos en Windows, chequear
    > Run Git from the Windows Command Link Prompt

    > Checkout Windows-style, commit Unix-style line endings

  Se ha instalado bien si se puede ejecutar el comando `git --version`

3. Instalar **rhc**:
  Desde la consola, ejecutar: `gem install rhc`

# Configuración de `rhc`

Ejecutar en la consola el comando `rhc setup`. Dejamos el nombre del servidor a `default` (pulsando Intro), introducimos nuestro usuario y contraseña y creamos las claves SSH (responder `yes` a las dos preguntas).

# Manejando Eclipse IDE
Descargar e instalar la última versión de Eclipse IDE (Java IDE for developers, versión Mars). Después, abrir Eclipse en el directorio donde queramos crear el proyecto y entrar en Menu > Help > Market. Buscar e instalar `jboss tools` (el primer resultado, actualmente).

Para crear un proyecto en Eclipse, entrar en File > New Project... > Openshift project. La clave SSH ya debería estar si hemos realizado con éxito la instalación de las client tools de OpenShift. Se puede crear una nueva aplicación en el servidor de OpenShift o descargar una ya creada para trabajar en ella.

# Referencias

- Para la instalación y configuración de las client tools de OpenShift: [instrucciones](https://developers.openshift.com/en/managing-client-tools.html)

- Un ejemplo de cómo crear una aplicación simple y subirla a OpenShift: [ejemplo](http://www.slideshare.net/janvosecky/how-to-build-deploy-a-helloworld-api-function-using-java-on-openshiftin-8-steps)