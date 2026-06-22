# Aplicación Backend Java Gestión de Productos

## Descripción

Esta aplicación implementa servicios REST para la administración de Productos mediante SpringBoot (Java).

## Requisitos

### Software (Windows)

* Eclipse IDE for Enterprise Java and Web Developers (includes Incubating components)
* Java

---

## Artefactos incluidos

| Archivo                    | Descripción                  				|
| -------------------------- | ---------------------------- 				|
| BackendProduct.zip         | Fuente sin compilar de API backend simulado  |
| README_BACK.md                  | Documentación de instalación 			|

---

## Instalación

### 1. Abrir entorno de trabajo

Abrir la Aplicacion con permisos de administrador:

```text
Eclipse IDE for Enterprise Java and Web Developers - 2025-09
```
Seleccionar un directorio de workspace "C:\workspacebackend" y darle launch

### 2. Importar Recursos

Copiar el zip "BackendProduct.zip" de la ruta descargada en el directorio del workspace "C:\workspacebackend".

Descomprimir el contenido del zip. 

Proceder con la opcion File, Import:

Seleccionar General, "Exisiting Projects Into Workspace" y "Next".

Seleccionar Browse y darle click y luego "Seleccionar Carpeta.

Finalmente "Finish".

### 3. Ejecutar aplicacion .

Dirigirse a la ruta "product/src/main/java y darle click derecho a "ProductApplication" y darle "Run As" y la opcion 2 "Java Application".

### 4. Verificar Corrida de Backend.

En la pestaña "Console" del Eclipse debe salir algo asi:

```text
.   ____          _            __ _ _
 /\\ / ___'_ __ _ _(_)_ __  __ _ \ \ \ \
( ( )\___ | '_ | '_| | '_ \/ _` | \ \ \ \
 \\/  ___)| |_)| | | | | || (_| |  ) ) ) )
  '  |____| .__|_| |_|_| |_\__, | / / / /
 =========|_|==============|___/=/_/_/_/

 :: Spring Boot ::                (v4.1.0)

2026-06-21T21:52:39.770-05:00  INFO 29776 --- [product] [           main] com.backend.product.ProductApplication   : Starting ProductApplication using Java 21.0.11 with PID 29776 (C:\workspacebackend\BackendProduct\product\target\classes started by Fredy Martinez Ch in C:\workspacebackend\BackendProduct\product)
2026-06-21T21:52:39.774-05:00  INFO 29776 --- [product] [           main] com.backend.product.ProductApplication   : No active profile set, falling back to 1 default profile: "default"
2026-06-21T21:52:40.860-05:00  INFO 29776 --- [product] [           main] o.s.boot.tomcat.TomcatWebServer          : Tomcat initialized with port 8080 (http)
2026-06-21T21:52:40.878-05:00  INFO 29776 --- [product] [           main] o.apache.catalina.core.StandardService   : Starting service [Tomcat]
2026-06-21T21:52:40.878-05:00  INFO 29776 --- [product] [           main] o.apache.catalina.core.StandardEngine    : Starting Servlet engine: [Apache Tomcat/11.0.22]
2026-06-21T21:52:40.938-05:00  INFO 29776 --- [product] [           main] b.w.c.s.WebApplicationContextInitializer : Root WebApplicationContext: initialization completed in 1099 ms
2026-06-21T21:52:41.343-05:00  INFO 29776 --- [product] [           main] o.s.boot.tomcat.TomcatWebServer          : Tomcat started on port 8080 (http) with context path '/'
2026-06-21T21:52:41.348-05:00  INFO 29776 --- [product] [           main] com.backend.product.ProductApplication   : Started ProductApplication in 2.048 seconds (process running for 2.418)
```

como se puede ver levanto el servicio backend por el puerto 8080

## Contacto

Fredy Martinez

Correo: [chamaru@gmail.com](mailto:chamaru@gmail.com)

Versión: 1.0.0
Fecha: 2026-06-21
