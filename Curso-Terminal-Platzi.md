# Curso Terminal Platzi

## 1. Comandos Básicos de la terminal
###  Listar archivos

 `ls`
### Lista Archivos hacia abajo con más detalle
`ls -l`
###  Listar archivos para ver su peso de una manera  más legible

 `ls -lh`

### Listar archivos ocultos

`ls -a`

### Listar archivos por orden de peso

`ls -lS`

### Listar en orden contrario
`ls -lr`
### Identificar la ruta en la que estamos en nuestro sistema

`pwd`
### Movernos entre directorios

`cd`

### Ruta Relativa

`cd ./ruta_relativa`

### Ver características de un archivo
`file nombre_archivo`

### Crear un directorio

`mkdir "mi Directorio"`

### Crear archivo
`touch nombre_archivo`
### Copiar un archivo:

`cp`
### Borrar un archivo

`rm`

### Borrar archivo con previa consulta

`rm -i`

### Borrar directorio con su contenido
`rm -ri `

### Mover un archivo

`mv`

### Mover archivo con otro nombre
`mv nombre_orginal nuevo_nombre`
### Borrar un directorio

`rmdir`
### Limpiar la terminal

`clear`

### Ver directorios (se debe instalar)
´tree´

### Ver directorios hasta cierto nivel

`tree -L 2`

## 2. Explorando nuestros archivos

### Ver cabecera archivo

`head archivo`

### Ver cabecera archivo hasta cierta línea

`head -n 15 archivo`

### Ver las últimas líneas de un archivo

`tail nombre_archivo`

### Ver las últimas líneas hasta cierta cantidad

`tail -n 20 nombre_archivo`

### Ver archivo completo
`less nombre_archivo`

Para hacer búsquedas

`/palabra_a_buscar`

### Abrir archivo con aplicación predeterminada

* Mac 
`open nombre_archivo`

* linux
`xdg-open nombre_archivo` 

Para cerrar un proceso en la terminal presionar `CTRL + C`

### Abrir un explorador de directorios

`nautilus nombre_directorio/`

En el caso de KDE 

`dolphin nombre_directorio/`
