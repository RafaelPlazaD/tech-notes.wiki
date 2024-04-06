
# Guia Docker

En esta sección de la wiki, cubriremos los conceptos básicos de Docker y cómo utilizarlo de manera efectiva. Aprenderemos a instalar Docker, a crear y administrar contenedores, a trabajar con imágenes personalizadas.

## Installation

Ejecutar el siguiene comando.

```bash
 sudo pacman -S docker -y
```
verificar la versión de docker instalada.

```bash
 docker --version
 ```

 ## Poner en marcha el proceso de docker.

Ejecutar el siguiene comando.

```bash
 sudo systemctl start docker\nsudo systemctl enable docker
```
el comando :

```bash
sudo systemctl enable docker
```
habililita el inicio automatico de docker cada vez que se encienda el ordenador.
## Descargar una imagen de docker.



```bash
 sudo docker pull debian:latest
```

## Poner en marcha un contenedor.



```bash
sudo docker run -it debian:latest bash

```
Este comando creara un contenedor de debian en su última version y nos proporcionara un shell interactivo dentro(bash) del contenedor.

## Conocer las imagenes que tenemos descargadas.



```bash
sudo docker image

```
## Mirar los contendores que se estan ejecutando.



```bash
sudo docker ps

```
## Detener un contenedor.



```bash
sudo docker stop id_del_contendor

```
