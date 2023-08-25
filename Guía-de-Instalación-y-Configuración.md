Para el desarrollo y acceso del proyecto es necesario instalar y configurar el entorno. A continuación están los pasos a seguir:

# 1. El sistema operativo y navegador:
Para poder correr la aplicación necesitarás de un computador de 64x, con el sistema operativo Windows 10 instalado, y un navegador de tu preferencia, la recomendación es Google Chrome, [Descarga Google Chrome aquí](https://www.google.com/intl/es-419/chrome/)

# 2. Instalación de Visual Studio Code:
Descarga e instala Visual Studio Code desde su sitio web oficial: [Descarga Visual Studio Code aquí]( https://code.visualstudio.com/ ) en la opción Download for Windows, abre el archivo ejecutable una vez descargado y prosigue con la instalación.

# 3. Instalación de Git:
Descarga e instala Git desde su sitio web oficial: [Descarga Git aquí](https://git-scm.com/) en la opción Download for Windows, abre el archivo ejecutable una vez descargado y prosigue con la instalación.

# 4. Creación de una cuenta en GitHub:
Regístrate en GitHub si aún no tienes una cuenta: [Abre una cuenta en github aquí](https://github.com/) en la opción Sign Up si aún no tienes una cuenta, si ya la tienes, entra dando click en Sign in.

# 5. Instalación de Node.js y npm:
Node.js incluye npm, el gestor de dependencias del proyecto, por lo que solo necesitas instalar Node.js desde su sitio web oficial: [Descarga Node aquí](https://nodejs.org/) en la opción Descargar para Windows x64 en la versión 18.71.1 LTS, abre el archivo ejecutable una vez descargado y prosigue con la instalación.

# 6. Instalación de MongoDBCompass:
MongoDB es el gestor de bases de datos del proyecto, es necesario que descargues la versión community, la encontrarás en el siguiente link: [Descarga MongoDBCompass aquí](https://www.mongodb.com/try/download/community), baja un poco y dale click en el botón verde que dice Download para iniciar la descarga, asegúrate que sea la versión 7.0.0 o current, abre el archivo ejecutable una vez descargado y prosigue con la instalación.

MongoDBCompass se abrirá una vez termine la instalación, puedes dejarlo abierto ya que en próximos pasos se usará.

# 7. Creación de carpeta, Visual Studio Code y terminal
El siguiente paso es dirigirte a tu escritorio y crear una nueva carpeta con el nombre de tu preferencia, se recomienda nombrarlo App. Luego abre la aplicación de Visual Studio Code, en la parte superior izquierda encontrarás un menú de opciones, clickea en la opción "File" - "Open folder", luego se te abrirá tu explorador de archivos, busca la carpeta recién creada y selecciónala. Luego de abierta la carpeta dirígete nuevamente al menú en la parte superior derecha y clickea en la opción "Terminal" - "New terminal", esto abrirá una terminal en la parte de abajo del Visual Studio Code.

* ![image](https://github.com/PaulinaMS2/gestion-de-la-configuracion/assets/81493031/4736fbf1-d8ec-49bf-a0cc-e007705cb60f)

* ![image](https://github.com/PaulinaMS2/gestion-de-la-configuracion/assets/81493031/78d14cd0-8250-496c-b9fb-83b651729871)

# 8. Clonar el repositorio
Una vez tengas la terminal abierta, da click después de la dirección de la carpeta para situar tu cursor en la terminal, la dirección debe parecerse a lo siguiente: `C:\Users\jeron\OneDrive\Escritorio\App>` una vez hecho esto copia y pega el siguiente comando: `git clone https://github.com/PaulinaMS2/gestion-de-la-configuracion.git`, en el explorador de Visual Studio Code te aparecerá una carpeta llamada "gestion-de-la-configuracion". 

Cuando hayas realizado lo anterior, deberás cambiar tu dirección en la terminal a la nueva carpeta, para ello copia y pega el siguiente comando en la terminal: `cd .\gestion-de-la-configuracion\`, luego, necesitas cambiar a la rama de desarrollo donde está el código de la aplicación, para ello, copia y pega en la terminal el siguiente comando: `git checkout Jerónimo_Bedoya_Bedoya-Paulina_Muñoz_Saldarriaga`, luego de esto, verás que en el editor de archivos, si das click en la carpeta "gestion-de-la-configuracion" aparecerán nuevos archivos.

![image](https://github.com/PaulinaMS2/gestion-de-la-configuracion/assets/81493031/01527331-7cb0-42c1-9ea6-537645ffcc69)

# 9. Instalación de dependencias.
El siguiente paso será instalar las dependencias, para ello entonces, primero copia y pega el siguiente comando en la terminal: `npm init -y`, una vez hagas esto, verás que en la consola saldrá algo como lo siguiente: 

![image](https://github.com/PaulinaMS2/gestion-de-la-configuracion/assets/81493031/9eadbe05-8fe2-4d43-b648-02ebe813bd8d)

Y en los archivos de la carpeta, aparecerá dos nuevos archivo llamado "package.json" y "package-lock.json":

![image](https://github.com/PaulinaMS2/gestion-de-la-configuracion/assets/81493031/2f6419e8-0162-4fca-8ea3-342577900175)

Ahora, para instalar las dependencias usadas en el proyecto copia y pega el siguiente comando en la terminal:
`npm install express express-session mongoose nodemon method-override joi connect-flash ejs ejs-mate passport-local passport-local-mongoose`

Podrás visualizar que en la carpeta aparecerá un nuevo archivo llamado "node_modules":

![image](https://github.com/PaulinaMS2/gestion-de-la-configuracion/assets/81493031/25ce9ced-846c-4507-949e-75421bc01f7f)

# 10. Conectar la base de datos

Ahora es tiempo de conectar la base de datos del proyecto, para ello simplemente tendrás que abrir MongoDBCompass en tu computador, cuando abras la aplicación te aparecerá en pantalla lo siguiente:

![image](https://github.com/PaulinaMS2/gestion-de-la-configuracion/assets/81493031/e2ff5403-142e-43e3-aa94-89f1d45397b7)

Da click en el botón verde que dice "Connect" para conectarte a la base de datos, luego, puedes minimizar la pestaña de MongoDBCompass.

# 11. Como generar el archivo Build.
Para generar el archivo build, copia y pega el siguiente comando en la terminal: `npm install -g express-generator`. Luego, para crear la carpeta copia y pega el siguiente comando en la terminal: `express --view=pug NaturalPlaces`. Podras visualizar que aparecerá una nueva carpeta en el explorador de archivos de la izquierda, dentro estará la carpeta bin.

Posteriormente, para la etapa de despliegue, se pasaran o se copiaran los archivos necesarios de la app Express a esta carpeta, para poder implementar el aplicativo en un servidor de producción.

![image](https://github.com/PaulinaMS2/gestion-de-la-configuracion/assets/81493031/1721d718-f46d-4afe-babe-775567a89b43)

## NOTA:

En caso de que no te deje, o te aparezca un error parecido al siguiente en la terminal: `Running scripts is disabled on this system” o en español: "La ejecución de scripts está deshabilitada", tendrás que abrir la terminal Windows Powershell con permisos de administrador.

![image](https://github.com/PaulinaMS2/gestion-de-la-configuracion/assets/81493031/f77dbeb4-20a9-4e61-8cb8-35c0e636f1fc)

Luego copia y pega el siguiente comando: `Set-ExecutionPolicy Unrestricted`, te aparecerá un mensaje sobre el cambio de directiva de ejecución, copia en la terminal la palabra S o Y si el lenguaje es inglés. Luego vuelve y ejecuta el comando que generó el error en la terminal de Visual Studio Code que tenías abierta.

![image](https://github.com/PaulinaMS2/gestion-de-la-configuracion/assets/81493031/e3fb9159-ed5a-4f81-956c-ac5af350e2ea)

# 12. Ejecución de la aplicación

Por último, tendremos que ejecutar la conexión a la base de datos, para ello, copia y pega el siguiente comando en la terminal: `node .\seeds\index.js`, luego, te aparecerá en la terminal el mensaje: "Database Connected", esto significa que la base de datos fue conectada con éxito.

Ahora, ejecutaremos en un servidor local la aplicación, para ello copia y pega el siguiente comando en la terminal: `npm run dev`, te aparecerá lo siguiente en la terminal:

![image](https://github.com/PaulinaMS2/gestion-de-la-configuracion/assets/81493031/5a377c4e-e1bc-4144-bcbf-9b89d5384af1)

Pon tu cursor encima de "http://localhost:3000/campamentos" en la terminal y presiona "ctrl + click derecho", esto abrirá en tu navegador la aplicación:

![image](https://github.com/PaulinaMS2/gestion-de-la-configuracion/assets/81493031/b0005ccd-734f-40df-b7d2-9292b297229d)


# Para desarrollares:
## ¡Comienza a desarrollar!
Con todas las configuraciones e instalaciones realizadas, ya estás listo para empezar a desarrollar.

Esta guía te proporciona los pasos iniciales para configurar el entorno y las herramientas necesarias para el desarrollo. Puedes seguir expandiendo el proyecto, creando rutas, modelos de base de datos y más vistas utilizando EJS.

Recuerda hacer uso del repositorio y desarrollar tus debidas tareas asignadas.

Recuerda que, a medida que desarrollas, siempre es importante documentar tu código, mantener un flujo de trabajo ordenado con Git y realizar confirmaciones periódicas para mantener un control de versiones efectivo en GitHub. ¡Buena suerte!
