# Aplicación ACE API Gestión de Productos

## Descripción

Esta aplicación implementa servicios REST para la administración de Productos mediante IBM App Connect Enterprise (ACE).

## Requisitos

### Software (Windows)

* IBM App Connect Enterprise 12 o superior
* IBM App Connect Enterprise Toolkit 12 o superior
* IBM App Connect Enterprise Console 12 o superior
* IBM MQ
* Acceso al Integration Server destino

### Verificación de instalación


Ejecutar IBM App Connect Enterprise Toolkit 12.x.x.x con permisos de administrador:

---

## Artefactos incluidos

| Archivo                    | Descripción                  				|
| -------------------------- | ---------------------------- 				|
| Fuentes.zip           	 | Fuente sin compilar de API y consumidor	    |
| README_ACE.md                  | Documentación de instalación 				|
| overrides/node.conf.yaml   | Configuración nodo       					|
| overrides/server.conf.yaml | Configuración integration server  			|

---

## Instalación

### 1. Generar Gestor de Colas

Abrir la Aplicacion con permisos de Administador.

```text
IBM MQ Explorer 
```
Dar click derecho a "Gestor de Colas" Saldra la opcion "Nuevo" y seguidamente "Gestor de Colas" y click izquierdo.

Diligenciar "Nombre del Gestor de colas" y colocar "DEMOQM" y le damos siguiente hasta finalizar.

### 2. Generar Cola MQ

Luego de ver creado el Gestor de Colas llamado "DEMOQM" le damos click izquierdo para ver las opciones donde vamos a seleccionar con click derecho la opcion "Colas".

Con el menu se desplegara la opcion "Nuevo" y se despliega la opcion "Nueva Cola local" y le damos click.

En la casilla de texto "nombre" vamos a digitar "EventApi" y darle Finalizar.

### 3. Importar Fuentes.

Abrir la aplicacion con permisos de administrador:

```text
IBM App Connect Enterprise Toolkit
```

En el destino de la carpeta Workspace podemos diligenciar el siguiente directorio: "C:\Workspace" y darle "Launch".

Cerrar la ventana "Welcome".

Ir a la opcion File, Import.
Seleccionar la opcion "Browse" de "From Zip File" y seleccionar la carpeta donde descargaste los fuentes y seleccionar el zip llamado "Fuentes.zip" y darle Finish.

### 4. Generar Integration Node y Integration Server.

Abrir con permisos de administrador

```text
IBM App Connect Enterprise Console
```
diligenciar el siguiente comando: 

```text
mqsicreatebroker DEMONODE

```

Volver a "IBM App Connect Enterprise Toolkit" y verificar que el nodo "DEMONODE" este creado y detenido.

ir a la siguiente ruta "C:\ProgramData\IBM\MQSI\components\DEMONODE" y remplace el archivo node.conf.yaml con el archivo de overrides/node.conf.yaml

Volver a "IBM App Connect Enterprise Toolkit" e iniciar el nodo "DEMONODE" dandole click derecho "start".

Desde la misma ventana ir al panel llamado "Integration Explorer", darle click derecho al "Integration Node" llamado "DEMONODE" y seleccionar "New Integration Server".

En la caja de texto "Name" diligenciamos "DEMO_IS" y click en el boton "OK".

Verificar que el Integration Server este corriente y tenga una flecha verde.

### 4. Configurar Integration Server.

Copiar el archivo "server.conf.yaml" de la ruta origen de los fuentes y pegarla en el directorio "C:\ProgramData\IBM\MQSI\components\DEMONODE\servers\DEMO_IS" (remplazando el archivo actual).

Ahora procedemos a reiniciar el Integration Server, procederemos a darle click derecho a "DEMO_IS" y click en Stop seguidamente un click derecho a DEMO_IS y click en start.

---

### 5. Desplegar aplicaciones apiProductos y Consumidor


Desde el IBM App Connect Enterprise Toolkit:

Click derecho sobre "apiProductos" opcion "Deploy" y seleccionar "DEMO_IS" y click "Finish", dejamos que termine la instalacion y le damos ok.

Click derecho sobre "Consumidor" opcion "Deploy" y seleccionar "DEMO_IS" y click "Finish", dejamos que termine la instalacion y le damos ok.


## Contacto

Fredy Martinez

Correo: [chamaru@gmail.com](mailto:chamaru@gmail.com)

Versión: 1.0.0
Fecha: 2026-06-21
