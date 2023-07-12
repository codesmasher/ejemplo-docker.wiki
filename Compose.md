# Archivo Compose

El archivo `compose.yaml` o `compose.yml` debe estar almacenado en la raíz del directorio del proyecto. Por cuestiones de retro-compatibilidad este archivo puede llamarse también `docker-compose.yaml`si existiesen dos archivos de configuración con estos nombres, `compose` optaría por ejecutar el archivo `compose.yaml`.

-- TODO: redactar sobre como extender en multiples archivo las configuraciones de compose -- 

Fuentes: [The Compose File](https://docs.docker.com/compose/compose-file/03-compose-file/)

## Elementos Version y Name

Al inicio de un archivo de especificaciones de ***Compose*** es posible encontrar el elemento `version`, este dato es unicamente informativo y no es necesario, puede ser definido por motivos de retro-compatibilidad.

-- TODO: redactar sobre el elemento name --

Fuentes: [Version and name top-level element](https://docs.docker.com/compose/compose-file/04-version-and-name/)

## Elemento Services

Service es una definición abstracta de un recurso computacional dentro de una aplicación que puede ser escalada o reemplazada de manera independiente de otros componentes. 

El archivo compose debe contener obligatoriamente un elemento `services` donde se declaran imagenes de ***Docker*** y sus respectivas configuración. Cada servicio es autonombrado en una sección del documento seguido de atributos que definen la configuración de cada imagen. A continuación un ejemplo:
```
services:
  web:
    build: .
    depends_on:
      - db
      - redis
  redis:
    image: redis
  db:
    image: postgres
```
En el ejemplo se declara 3 servicios, `web`, `redis` y `db`dentro de cada uno de ellos se incluye información sobre ellos.

-- TODO: agregar más información sobre los atributos del elemento `services` --

Fuentes: [Services top-level element](https://docs.docker.com/compose/compose-file/05-services/)

