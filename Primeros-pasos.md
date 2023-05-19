# Primeros pasos

Después de haber instalado _**Docker**_ podemos utilizar cualquiera de las imágenes disponibles en [su libreria](https://hub.docker.com). Para hacerlo se debe usar el comando `docker run` acompañado por el nombre de la imagen, la sintaxis del comando es la siguiente:
```
$ docker run [OPTIONS] IMAGE[:TAG|@DIGEST] [COMMAND] [ARG...]
``` 
Cuando la imagen no está disponible en el disco de la computadora, _**Docker**_ procederá a descargarla antes de iniciarla. El ejemplo clásico para probar _**Docker**_ después de su instalación es correr la imagen `hello-world`:
```
$ docker run hello-world
```

contenido en desarrollo
