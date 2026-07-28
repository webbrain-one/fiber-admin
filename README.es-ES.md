# Fiber Admin

Fiber Admin es una plataforma de desarrollo rápido para la construcción de sistemas de gestión basados en Fiber + MongoDB + Redis, proporcionando un conjunto de características comunes como gestión de usuarios, gestión de roles, gestión de documentación, etc.

## Estructura del Proyecto

```
.
├── main.go             # Punto de entrada
├── docs                # Documentación de la API de Swagger
├── cmd                 # Interfaz de línea de comandos
├── configs             # Archivos de configuración
├── internal            # Código fuente
│   ├── app             # Aplicación
│   └── pkg             # Paquetes internos
│       ├── api         # Capa de API
│       ├── config      # Configuración
│       ├── dao         # Objeto de acceso a datos (DAO)
│       ├── domain      # Capa de Dominio
│       │   ├── entity  # Estructuras de Entidad
│       │   └── vo      # Estructuras de Objeto de Valor (VO)
│       ├── errors      # Manejo de errores
│       ├── middleware  # Middleware
│       ├── router      # Capa de Router
│       ├── service     # Capa de Lógica de Negocio
│       ├── tasks       # Tareas programadas
│       ├── validator   # Validación de solicitudes
│       └── wire        # Inyección de Dependencias
├── pkg                 # Paquetes comunes
│   ├── cron            # Encapsulación de Cron
│   ├── errors          # Errores personalizados
│   ├── jwt             # Encapsulación de JWT
│   ├── mongo           # Encapsulación de MongoDB
│   ├── prometheus      # Encapsulación de Prometheus
│   ├── redis           # Encapsulación de Redis
│   ├── utils           # Utilidades comunes
│   └── zap             # Encapsulación de Zap
└── test                # Archivos de prueba
```

## Características

* **Fiber:** Proporciona un framework web minimalista y de alto rendimiento para la construcción de APIs RESTful.
* **MongoDB:** Utilizado como base de datos principal para almacenar y recuperar datos.
* **Redis:** Proporciona capacidades de almacenamiento en caché.
* **Casbin:** Control de Acceso Basado en Roles (RBAC) para gestionar los permisos de usuario, proporcionando un modelo de control de acceso flexible.
* **Zap:** Una librería de registro (logging) estructurada y rápida para un registro detallado y eficiente.
* **Viper:** Utilizado para la gestión de configuración, permitiendo un manejo sencillo de la misma.
* **Wire:** Framework de inyección de dependencias.
* **Swagger:** Integrado para la documentación de la API, permitiendo la generación automática de documentos de la API.
* **Cron:** Librería de programación para la ejecución de tareas programadas.
* **Cobra:** Framework para la creación de aplicaciones CLI modernas y potentes.
* **Prometheus:** Kit de herramientas de monitoreo y alerta para rastrear el rendimiento y la salud de la aplicación.
* **RESTful API:** Proporciona una API RESTful para interactuar con el sistema.

## Instalación

### Clonar el repositorio

```bash
git clone https://github.com/6ixGODD/fiber-admin.git
cd fiber-admin
```

### Instalar dependencias

```bash
go mod tidy
```

## Uso

### Generar documentación de la API de Swagger

Para generar, ejecuta:

```bash
swag init
```

### Generar Dependencias de Wire

Para generar, ejecuta:

```bash
wire gen ./internal/pkg/wire
```

### Ejecutar la aplicación

Para ejecutar la aplicación, ejecuta:

```bash
go run main.go
```

Aquí están los parámetros de línea de comandos disponibles:

* `--config`: Especificar el archivo de configuración
* `--port`, `-p`: Especificar el puerto en el que escuchar (por defecto es 8080)
* `--host`, `-H`: Especificar el host en el que escuchar (por defecto es localhost)
* `--log-level`, `-l`: Especificar el nivel de log (por defecto es info)
* `--tls`: Habilitar TLS (por defecto es false)
* `--tls-cert-file`: Especificar la ruta del archivo del certificado TLS (por defecto está vacío)
* `--tls-key-file`: Especificar la ruta del archivo de la clave TLS (por defecto está vacío)

ej.:

```bash
go run main.go --config config.yaml --port 8080 --host 127.0.0.1 --log-level debug --tls --tls-cert-file cert.pem --tls-key-file key.pem
```

## Licencia

[Apache Lincense 2.0](LICENSE)
