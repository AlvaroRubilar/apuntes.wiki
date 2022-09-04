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


## ¿Qué es un comando?
Un comando es un mensaje enviado al ordenador que provoca una respuesta en este sistema y se comporta como una orden, pues informa al dispositivo informático que debe ejecutar una acción según la indicación que pueda enviarse.

Cada sistema operativo incorpora un determinado número de comandos básicos, que permiten ejecutar las tareas más simples con órdenes directas. A continuación conocerás todo lo relacionado con sistemas operativos basados en UNIX y sus comandos básicos en la terminal.

Un comando pueden significar cuatro cosas:

* Un programa ejecutable
* Un comando de utilidad de la shell. Esto es un programa en sí mismo, que puede tener funciones. Ejemplo `cd`
* Una función de shell. Son funciones de shell externas al comando de utilidad. Ejemplo `mkdir`
* Un alias. Un ejemplo es `ls`

#### Ejemplos de comandos básicos de la terminal
Ahora conocerás varios tipos de comandos que puedes aplicar en el proyecto que estás realizando.

`type <comando>`: Nos permite conocer que tipo de comando es 🤔.

`alias l="<secuencia de comandos>"`: Nos permite crear comandos. Son temporales, se borran al cerrar la terminal 👶🏼.

`help <comando>`: Nos permite consultar un poco de documentación de un comando 📄.

`man <comando>`: De manual, nos permite conocer mucha más información de un comando.

`info <comando>`: Similar al anterior, pero un poco resumido y con otro formato.

`whatis <comando>`: Describe un comando en una sola línea ☺️. No funciona con todos.

#### ¿Cómo puedo saber qué comando estoy utilizando?
Puedes introducir `type ls `para ver qué tipo de comando es `ls`.

Ahora, podemos crear nuestro propio comando con un alias llamado l:

`alias l="ls -lh"`

Podemos invocar a nuestro nuevo comando `l` cada vez que lo necesitemos y se ejecutará lo que está entre comillas, ¿cuál es el problema?

Si cerramos y volvemos a abrir la terminal, este alias se pierde.

Puedes implementar `zsh`, y pues ni el comando `hel`p ni `man` con `cd`, pero el comando `man` sí me funciona con `git` y otros comandos.

Un que se menciona en este recurso es:

`whatis ls` el cual nos dirá qué tipo de comando y qué hace `ls`.




