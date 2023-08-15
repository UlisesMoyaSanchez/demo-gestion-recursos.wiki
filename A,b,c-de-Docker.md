El término "Docker" se aplica a diferentes conceptos, entre los que se incluyen un proyecto de la comunidad open source y sus herramientas; Docker Inc., la principal empresa promotora del proyecto; y las herramientas que la empresa respalda formalmente. 

Con Docker, puede utilizar los contenedores como máquinas virtuales muy livianas y modulares, y obtiene la flexibilidad necesaria para crearlos, implementarlos, copiarlos y trasladarlos de un entorno a otro, lo cual le permite optimizar las aplicaciones para la nube. [Link para más información](https://www.redhat.com/es/topics/containers/what-is-docker).


![Image Linux Containers LXC](https://camo.githubusercontent.com/3abbd2b61fcb74805b2b48e41e2fead897322c39dab533de0231e13ac18e968b/68747470733a2f2f6c696e7578636f6e7461696e6572732e6f72672f7374617469632f696d672f636f6e7461696e6572732e706e67)
[Linux Containers LXC](https://linuxcontainers.org/)


## Límites de Docker

Docker, por sí solo, puede gestionar contenedores individuales. Si comienza a utilizar cada vez más contenedores y aplicaciones que se alojan en ellos con cientos de elementos, se dificultará su gestión y organización. En algún momento, deberá cambiar el enfoque y agrupar los contenedores para prestar los servicios, como las redes, la seguridad y la telemetría, entre otros, en todos los contenedores. Allí entra en juego **Kubernetes**.

## Qué es docker?
Docker permite crear aplicaciones, servicios y entornos de desarrollo, empaquetando todo el software necesario para estos fines, de forma confiable y automatizada, en ambientes auto-contenidos llamados contenedores.
- [Instrucciones para instalar `docker`](https://docs.docker.com/install/)

- [Instrucciones para usar `docker` con `sudo`](https://docs.docker.com/engine/install/linux-postinstall/)

## `Dockerfile`
Para crear un contenedor de docker, escribimos las instrucciones que especifican el entorno en un `Dockerfile`, por ejemplo, para crear un contenedor que ejecuta un script de python podemos usar el siguiente `Dockerfile`:
```docker
FROM python:3

WORKDIR /usr/src/app

COPY requirements.txt ./
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

CMD [ "python", "./your-daemon-or-script.py" ]
```
La referencia completa está en [Dockerfile reference](https://docs.docker.com/engine/reference/builder/)
## `docker-compose`
Algunas veces necesitamos crear servicios inter-conectados para nuestras aplicaciones. Es posible automatizar la creación de arquitecturas de contenedores complicadas, usando `docker-compose`. Por ejemplo, podemos crear una aplicación que consulte datos en una base de datos de `postgresql`:
```yml
version: '3'
services:
  postgres:
    image: postgres:10
    hostname: "postgres"
    restart: unless-stopped
    environment:
      POSTGRES_DB: datos
      POSTGRES_PASSWORD: mypassword
      POSTGRES_USER: myuser
    ports:
      - 5432:5432
    volumes:
      - postgres:/var/lib/postgresql/data
    networks:
      - dockercomposeexample


  http-server:
    image: my-python-http-server:latest
    hostname: "http-server"
    build: .
    ports:
      - '5858:5858'
    networks:
      - dockercomposeexample
    volumes:
      - .:/myapp
      - data:/data
    depends_on:
      - postgres

volumes:
  data:
  postgres:
    external: false
networks:
  dockercomposeexample:

```
El ejemplo completo está en [dockercomposeexample](https://gitlab.com/inteligencia-gubernamental-jalisco/aprendizaje/tree/master/dockercomposeexample). 

La referencia completa de `docker-compose`está en [Compose reference](https://docs.docker.com/compose/compose-file/)

## Comandos útiles
- Construir una imagen
```bash
docker build -t <image_name> .
```
- Correr un contenedor
```bash
docker run --name <container_name> <image_name>
```
- Entrar en modo interactivo a un contenedor
```bash
docker exec -it <container_name> /usr/bin/bash
```
- Apagar un contenedor
```bash
docker stop <container_name>
```
- Listar contenedores corriendo
```bash
docker ps
```
- Listar todos los contenedores
```bash
docker ps -a
```
- Listar todos las imágenes
```bash
docker image ls
```
- Listar todos los volúmenes
```bash
docker volume ls
```
- Listar todas las redes
```bash
docker network ls
```
- Inspeccionar una red
```bash
docker network inspect <nombre-de-la-red>
```
- Listar sólo los Id de los contenedores
```bash
docker ps -a -q
```
- Borrar un contenedor
```bash
docker rm <Id>
```
- Borrar una imagen
```bash
docker rmi <Id imagen>
```
- Borrar una red
```bash
docker network rm <Id de red>
```
- Borrar un volumen
```bash
docker volume rm <Id de volumen>
```
- Crear servicio con `docker-compose`
```
docker-compose up --build 
```
- Crear servicio con `docker-compose` en modo *detached*
```
docker-compose up --build -d
```
- Apagar servicio con `docker-compose`
```
docker-compose down
```
- Ver logs de servicio con `docker-compose`
```
docker-compose logs -f
```