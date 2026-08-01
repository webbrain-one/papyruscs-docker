

Imagen de contenedor de PapyrusCS
=========================

[![Build status](https://img.shields.io/docker/cloud/build/achton/papyruscs-docker.svg)](https://hub.docker.com/r/achton/papyruscs-docker) [![Docker pulls](https://img.shields.io/docker/pulls/achton/papyruscs-docker.svg)](https://hub.docker.com/r/achton/papyruscs-docker)

Esta imagen empaqueta en un contenedor el generador de mapas de Minecraft [PapyrusCS](https://github.com/mjungnickel18/papyruscs) para que pueda utilizarse de manera eficiente a fin de renderizar mundos en mapas HTML.

Esta imagen *no*:
- proporciona un mecanismo para obtener los datos de tu mundo (deberás montarlos en el contenedor)
- realiza acciones complejas para entregarte la salida generada (también deberás montar un volumen para esto)
- sirve el HTML generado (puedes usar cualquier imagen de contenedor HTTP básica para ello)

Esta imagen *sí*:
- contiene una versión reciente del código fuente de PapyrusCS
- incluye un binario compilado para .NET Core 3.1
- utiliza el último paquete de texturas Vanilla
- te permite pasar opciones arbitrarias a PapyrusCS a través del entorno de ejecución de Docker
- incluye un archivo `docker-compose.yaml` para facilitar su uso local

## Puntos de montaje

Deberás montar en la imagen del contenedor los mundos que necesites y la carpeta de salida, para que PapyrusCS pueda hacer referencia a ellos. Consulta los ejemplos a continuación.

## Ejemplos

### Ejecutar PapyrusCS a través de Docker
```
$ docker run \
    -it \
    --rm \
    --name papyruscs-docker \
    -v "$(pwd)"/worlds:/app/worlds \
    -v "$(pwd)"/output:/app/output \
    achton/papyruscs-docker \
    <options>
```

### Ejecutar PapyrusCS a través de docker-compose
```
$ docker-compose run \
    --rm \
    papyruscs \
    <options>
```

### Generar un mapa básico de Overworld
```
$ docker-compose run \
    --rm \
    papyruscs \
    -w ./worlds/survival \
    -o ./output \
    --dim 0
```

### Generar un mapa con el perfil Underground
```
$ docker-compose run \
    --rm \
    papyruscs \
    -w ./worlds/survival \
    -o ./output \
    --dim 0 \
    --profile underground
```

Consulta [uso de PapyrusCS](https://github.com/mjungnickel18/papyruscs#usage) para ver una lista de todas las opciones disponibles.

[![MIT license](https://img.shields.io/badge/License-MIT-blue.svg)](https://lbesson.mit-license.org/)
