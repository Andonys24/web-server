# Web Server

Servidor web básico multihilo desarrollado en Java que maneja solicitudes HTTP GET y POST utilizando hilos virtuales para atender múltiples clientes simultáneamente.

## 📋 Descripción

Web Server es un servidor HTTP educativo que implementa las funcionalidades básicas de un servidor web moderno. Incluye sistema de logging histórico, detección de tipos MIME, procesamiento de formularios y servicio de archivos estáticos.

### Características Principales

- ✅ **Puerto Específico**: Servidor en puerto 8089
- ✅ **Hilos Virtuales**: Manejo concurrente eficiente (Java 17+)
- ✅ **5 Páginas HTML**: Sitio web completo con navegación
- ✅ **3 Formularios POST**: Contacto, Registro y Galería
- ✅ **Sistema de Logging**: Histórico con archivos diarios
- ✅ **Detección MIME**: Soporte para HTML, CSS, JS e imágenes
- ✅ **Descarga de Archivos**: Mediante formularios

## 🛠️ Requisitos del Sistema

- **Java**: JDK 17+ (para hilos virtuales)
- **Maven**: 3.6+
- **SO**: Windows/Linux/macOS
- **Navegador**: Cualquier navegador web moderno
- **RAM**: Mínimo 512 MB disponible

## 🚀 Instalación y Ejecución

### Compilación

```bash
# Clonar el repositorio
git clone https://github.com/Andonys24/web-server.git
cd web-server

# Compilar con Maven
mvn clean compile
```

### Ejecución

```bash
# Iniciar el servidor
mvn exec:java -Dexec.mainClass="com.webserver.Main"
```

### Acceso al Servidor

Una vez iniciado, el servidor estará disponible en:

```
http://localhost:8089
http://[IP-LOCAL]:8089
```

El servidor mostrará la IP local en la consola al iniciar.

### Detener el Servidor

En la consola del servidor, escribir:

```
exit
```

El servidor se cerrará ordenadamente guardando todos los logs.

## 💡 Funcionalidades Implementadas

### Configuración del Servidor

- ✅ ServerSocket en puerto 8089
- ✅ Hilos virtuales para múltiples solicitudes simultáneas
- ✅ Nombres descriptivos de hilos (`client-001`, `client-002`, etc.)

### Manejo de Solicitudes GET

- ✅ Lectura y parsing de solicitudes GET
- ✅ Servicio de 5 archivos HTML estáticos
- ✅ Servicio de CSS, JavaScript e imágenes
- ✅ Respuestas 404 para archivos no encontrados

### Manejo de Solicitudes POST

- ✅ Lectura y parsing de solicitudes POST
- ✅ Procesamiento de datos de formularios
- ✅ Guardado en archivos con timestamp
- ✅ 3 formularios funcionales:
  - **Contacto** (`/procesar-contacto`)
  - **Registro** (`/procesar-registro`)
  - **Galería** (`/procesar-galeria`) - con solicitud de recursos
- ✅ Descarga forzosa de archivos solicitados
- ✅ Respuestas 404 para recursos no encontrados

### Funcionalidad Adicional

- ✅ Sistema de logging histórico con archivos diarios
- ✅ Detección automática de tipos MIME para:
  - HTML, CSS, JavaScript
  - Imágenes: JPG, PNG, GIF, WEBP, AVIF

## 📝 Formularios Disponibles

### 1. Formulario de Contacto

- **URL**: `http://localhost:8089/contacto.html`
- **Campos**: nombre, email, mensaje
- **Procesamiento**: `/procesar-contacto`

### 2. Formulario de Registro

- **URL**: `http://localhost:8089/registro.html`
- **Campos**: usuario, email, password, edad, país
- **Procesamiento**: `/procesar-registro`

### 3. Formulario de Galería

- **URL**: `http://localhost:8089/galeria.html`
- **Campos**: recurso (nombre de archivo)
- **Procesamiento**: `/procesar-galeria`
- **Funcionalidad especial**: Descarga el archivo solicitado si existe

#### Archivos de Prueba Disponibles

```
banner.avif, blog1.avif, blog2.avif, blog3.avif
curso1.avif, curso2.avif, curso3.avif
contacto.avif, nosotros.avif
```

## 📊 Sistema de Logging

### Logging en Consola

- Mensajes de hilos con formato: `"Hilo [client-001] - mensaje"`
- Estados del servidor y conexiones
- Información de debugging en tiempo real

### Logging Histórico

- Archivos diarios en carpeta `log/` (formato: `DD-MM-YYYY.log`)
- Niveles: INFO, DEBUG, WARN, ERROR
- IDs únicos para cada entrada
- Registro de solicitudes HTTP, conexiones y errores

### Datos de Formularios

- Archivos individuales en `form_submissions/`
- Formato: `form_data_TIMESTAMP.txt`
- Incluye información del hilo y timestamp

## 🏗️ Arquitectura Técnica

### Hilos Virtuales

- Reemplazan thread pools tradicionales
- Más eficientes y escalables
- Nombres descriptivos: `client-001`, `client-002`, etc.
- Sin límite artificial de conexiones

### Routing de Solicitudes

- **GET**: Archivos estáticos y navegación
- **POST**: Procesamiento de formularios
- Normalización automática de rutas
- Detección de tipos de archivo por extensión

### Gestión de Recursos

- `FileManager` para operaciones de archivos
- Detección automática de tipos MIME
- Servicio de imágenes con headers apropiados
- `Content-Disposition: attachment` para descargas

## 🔧 Troubleshooting

### Puerto en Uso

**Error**: `Address already in use`  
**Solución**: Verificar que no haya otro proceso usando el puerto 8089

### Archivo No Encontrado

**Error**: 404 en navegador  
**Solución**: Verificar que el archivo existe en `src/main/resources/`

### Formulario No Procesa

**Error**: Datos no se guardan  
**Solución**: Verificar permisos de escritura en el directorio del proyecto

### Servidor No Cierra

**Error**: Programa no termina con `exit`  
**Solución**: Usar `Ctrl+C` como alternativa

## 📚 Conceptos Educativos

Este proyecto enseña:

- **Hilos Virtuales (Java 17+)**: Concurrencia moderna y eficiente
- **Protocolo HTTP**: Manejo de solicitudes GET y POST
- **Sockets TCP**: Comunicación de red con `ServerSocket`
- **Tipos MIME**: Detección y servicio de diferentes tipos de archivos
- **Logging Estructurado**: Sistema de logs con niveles y timestamps
- **Manejo de Recursos**: Gestión segura con try-with-resources
- **Patrones de Diseño**: Singleton, Factory, Strategy

### Clases Principales

#### [`com.webserver.Main`](src/main/java/com/webserver/Main.java)
Punto de entrada que inicia el servidor y gestiona el ciclo de vida.

#### [`com.webserver.ClientHandler`](src/main/java/com/webserver/ClientHandler.java)
Maneja las conexiones individuales de clientes en hilos virtuales.

#### [`com.webserver.RequestHandler`](src/main/java/com/webserver/RequestHandler.java)
Procesa solicitudes HTTP GET y POST, enruta y genera respuestas.

#### [`com.webserver.FileManager`](src/main/java/com/webserver/FileManager.java)
Gestiona operaciones de archivos de forma segura.

#### [`com.webserver.MimeTypesDetector`](src/main/java/com/webserver/MimeTypesDetector.java)
Detecta tipos MIME basándose en extensiones de archivo.

#### [`com.webserver.Logger`](src/main/java/com/webserver/Logger.java)
Sistema de logging con soporte para consola y archivos históricos.

## 👥 Autores

- **Diego Cuellar**
- **Johan Cuellar**
- **Andoni Hernández** - [@Andonys24](https://github.com/Andonys24)

## 🔗 Repositorio Principal

- [Java Core Concepts](https://github.com/Andonys24/java-core-concepts.git): índice con referencias a todos los módulos y proyectos de la serie.

## 🤝 Contribuciones

Las mejoras y sugerencias son bienvenidas.

## 📄 Licencia

Este proyecto es de uso educativo.

---

**Fecha de desarrollo**: Agosto 2025  
**Versión**: 1.0  
**Estado**: Completado y documentado
