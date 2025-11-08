# Introducción

**Carpeta Ciudadana**: Sistema nacional de gestión de documentos digitales para Colombia.

**Principio fundamental:** "El ciudadano no debe ser el mensajero del estado"

Esto significa que los ciudadanos no deberían tener que estar llevando físicamente documentos de una entidad a otra. En su lugar, el sistema permite compartir documentos digitalmente de forma segura.

**Por ejemplo:**
Imagina que actualmente necesitas llevar tu diploma físico a 5 lugares diferentes. Con Carpeta Ciudadana, subes el diploma una vez y lo compartes electrónicamente con quien necesites, sin moverte de tu casa.

## Propósito Educativo

Este proyecto es desarrollado con **fines exclusivamente educativos** como parte del curso **Arquitecturas Avanzadas de Software** de la **Universidad EAFIT**.

- **Institución:** Universidad EAFIT
- **Curso:** Arquitecturas Avanzadas de Software
- **Programa:** Ingeniería de Sistemas / Posgrado
- **Objetivo:** Análisis y diseño arquitectónico de un sistema distribuido a escala nacional

## Integrantes

- Edward Alejandro Rayo Cortes
- Pascual Gomez Londoño
- Sebastian Restrepo Ortiz
- Esteban Vergara Giraldo

## Repositorio

- https://github.com/edwaraco/carpetaCiudadana
- Draft Docs: https://github.com/edwaraco/carpetaCiudadana/tree/main/docs

# Contenido de la entrega

## Historias de Usuario

Backlog:
  - https://github.com/users/edwaraco/projects/2/views/2

> Todo se manejó como PRs directamente, en sus decripciones está toda la información pertinente a la funcionalidad que aportaban

Algunas definiciones de las funcionalidades se hicieron directamente en los ADR también, junto a sus respectivos diagramas y flujos.
- https://github.com/edwaraco/carpetaCiudadana/tree/main/docs/ADR

## Diagrama de Componentes (Logicos y Tecnicos)

### Diagrama de Componenetes Lógico
![Imagen de WhatsApp 2025-11-08 a las 12 42 57_8e794762](https://github.com/user-attachments/assets/b25b26ff-3b17-4f60-ad28-040767e397cb)

### Diagrama de Componentes Técnico
![Imagen de WhatsApp 2025-11-08 a las 12 31 55_bd244ee2](https://github.com/user-attachments/assets/cb3d4d60-f5b0-4550-a4f4-bd4b225d67e2)

## Diagrama de Despliegue
Diagrama de despligue con las tecnologias, protocolos, formatos de mensajeria a usar por la solución
Tener en cuenta:
- Tecnologias
- Orquestador
- Servicios y protocoolos de comunicación


## Diagrama de Secuencia de los al menos 3 operaciones de la solución (Ajusutar los que tenemos actualmente)

### Registro de Documentos

**Descripción**

Proceso de subida de documentos en el sistema Carpeta Ciudadana. El ciudadano envía un archivo que se almacena en MinIO, se registran los metadatos en DynamoDB, y se publica un evento para procesamiento posterior.

**Diagrama de Secuencia**

```mermaid
sequenceDiagram
    autonumber
    participant C as Ciudadano
    participant API as carpeta-ciudadana-service
    participant DB as DynamoDB
    participant MinIO as MinIO Storage
    participant MQ as RabbitMQ

    C->>+API: POST /carpetas/{carpetaId}/documentos<br/>(archivo, titulo, tipoDocumento)
    
    API->>+DB: Verificar carpeta existe
    DB-->>-API: Carpeta encontrada
    
    API->>API: Generar documentoId (UUID)
    API->>API: Calcular hash SHA-256
    
    API->>+MinIO: Subir archivo<br/>Ruta: {cedula}/{nombreArchivo}
    MinIO-->>-API: URL almacenamiento
    
    API->>+DB: Guardar metadatos documento<br/>(estado: TEMPORAL)
    DB-->>-API: Documento guardado
    
    API->>+DB: Actualizar espacio utilizado carpeta
    DB-->>-API: Carpeta actualizada
    
    API->>+DB: Registrar historial acceso<br/>(tipo: SUBIDA)
    DB-->>-API: Historial guardado
    
    API->>+MQ: Publicar DocumentoSubidoEvent<br/>(exchange: carpeta-ciudadana.exchange)
    MQ-->>-API: Evento publicado
    
    API-->>-C: 201 Created<br/>{documentoId, titulo, estado: TEMPORAL}
```

### Crear Perfil de Ciudadano

```mermaid
sequenceDiagram
    actor C as Ciudadano
    participant AUTH as auth-service
    participant POSTG as AuthDB
    participant RABBIT as rabbitmq-service
    participant NOT as notifications-service
    participant CRS as ciudadano-registry-service
    participant CENT as GovCarpeta
    participant DDB as IdentityDB
    participant CCS as carpeta-ciudadana-service

    C->>AUTH: 1. Solicita crear perfil<br/>(cédula, datos personales) POST /auth/register
    AUTH->>RABBIT: 3. Publica evento de notificación de validación de usuario
    RABBIT->>NOT: 4. Consume evento de notificación
    NOT->>C: 5. Envía email de validación con token
    C->>AUTH: 6. Ingresa contraseña POST /auth/set-password
    AUTH->>CRS: 7. Solicita registro
    alt Ciudadano existe en otro operador
        CENT->>CRS: 8a. Sí, registrado con Operador X
        CRS->>AUTH: 8b. Error: Ya tiene cuenta en Operador X<br/>
        AUTH->>C: 8c. Usuario no puede ser registrado
    else Ciudadano SIN operador
        CENT-->>CRS: 9. No tiene operador
    CRS->>CCS: 10. Solicita creación de carpeta de ciudadano
    CCS->>CRS: 11. Crea carpeta y entrega id de la carpeta
    CRS->>DDB: 12. Almacena usuario
    CRS->>AUTH: 12. Responde con información del usuario
    AUTH->>POSTG: 13. Almacena usuario
    AUTH->>RABBITMQ: 14. Publica evento de notificación de registro exitoso
    AUTH->>C: 15. Perfil creado exitosamente
    RABBITMQ->>NOT: 16. Consume evento
    NOT->>C: 17. Envía correo de registro exitoso

        Note over C: Email es inmutable y permanente
    end
```

### Autenticar Usuario/Operadores

```mermaid
sequenceDiagram
    actor C as Ciudadano
    participant AUTH as auth-service
    participant AUTH_DB as AuthDB
    participant CRS as ciudadano-registry-service
    participant DDB as IdentityDB

    C->>AUTH: 1. Ingresa credenciales<br/>(número de documento de identidad, contraseña)
    AUTH->>AUTH_DB: 2. Valida credenciales<br/>
    AUTH_DB->>AUTH: 3. Entrega credenciales
    AUTH->>CRS: 3. Solicita info del usuario<br/>
    CRS->>DDB: 4. Hace petición del usuario
    DDB->>CRS: 5. Entrega el usuario
    CRS->>AUTH: 6. Retorna info del usuario
    AUTH-->>C: 7. Acceso concedido<br/>Retorna JWT token con info del usuario

    Note over C: Ciudadano autenticado<br/>Todas las peticiones incluyen:<br/>Authorization: Bearer JWT_TOKEN
```

**Componentes del sistema**

| Componente | Tecnología | Función |
|------------|-----------|---------|
| **carpeta-ciudadana-service** | Java/Spring Boot | API REST para gestión de documentos |
| **DynamoDB** | NoSQL Database | Almacena metadatos y auditoría |
| **MinIO** | Object Storage (S3) | Almacena archivos físicos |
| **RabbitMQ** | Message Broker | Publica eventos para procesamiento asíncrono |

### Autenticar documentos


```mermaid
sequenceDiagram
    participant U as Usuario
    participant CW as citizen-web
    participant DAS as document-authentication-service
    participant CCS as carpeta-ciudadana-service
    participant GC as Gov Carpeta API
    participant RMQ as RabbitMQ
    participant DB as DynamoDB

    U->>CW: Click en botón "Autenticar"<br/>del documento
    CW->>DAS: POST /api/v1/authenticateDocument<br/>{documentId, documentTitle}<br/>Bearer {jwt_token}
    DAS-->>CW: 202 Accepted
    CW-->>U: Mostrar: "Documento en<br/>proceso de autenticación"
    
    Note over DAS: Procesamiento en Background
    
    DAS->>GC: HEAD /apis/ (Health Check)
    
    alt Gov Carpeta Disponible
        DAS->>CCS: GET /api/v1/carpetas/{carpetaId}/documentos/{documentoId}/descargar<br/>Bearer {jwt_token}
        CCS-->>DAS: Presigned URL
        
        DAS->>GC: PUT /apis/authenticateDocument<br/>{idCitizen, UrlDocument, documentTitle}
        
        alt Autenticación Exitosa
            GC-->>DAS: 200 OK / 204 No Content
            DAS->>RMQ: Publish DocumentoAutenticadoEvent<br/>status_code: 200/204<br/>mensaje: "autenticado exitosamente"
        else Autenticación Fallida
            GC-->>DAS: 500 / 501 Error
            DAS->>RMQ: Publish DocumentoAutenticadoEvent<br/>status_code: 500/501<br/>mensaje: "authentication failed"
        end
    else Gov Carpeta No Disponible
        DAS->>RMQ: Publish DocumentoAutenticadoEvent<br/>status_code: 500<br/>mensaje: "Gov Carpeta service unavailable"
    end
    
    Note over CCS,RMQ: Consumidor RabbitMQ
    
    RMQ->>CCS: Consume DocumentoAutenticadoEvent
    CCS->>DB: Update Metadata del Documento<br/>authenticationStatus: "authenticated" | "authentication_failed"
    
    Note over U,CW: Usuario verifica estado
    
    U->>CW: Consultar documento
    CW->>CCS: GET /api/v1/carpetas/{carpetaId}/documentos/{documentoId}
    CCS->>DB: Query Metadata
    DB-->>CCS: Metadata con authenticationStatus
    CCS-->>CW: Documento con estado de autenticación
    CW-->>U: Mostrar: "Autenticado" ✓<br/>o "Autenticación Fallida" ✗
```

**Componentes del Sistema:**

| Componente | Tecnología | Función |
|------------|-----------|---------|
| **Usuario** | N/A | Ciudadano que solicita autenticación de documentos |
| **citizen-web** | React + Material-UI + Vite | Interfaz web para interacción con ciudadanos |
| **document-authentication-service** | Python + FastAPI | Orquesta proceso de autenticación de documentos |
| **carpeta-ciudadana-service** | Java + Spring Boot | API REST para gestión de carpetas y documentos |
| **Gov Carpeta API** | Servicio Externo | API gubernamental para validación de documentos |
| **RabbitMQ** | Message Broker (Quorum Queues) | Publica/consume eventos de autenticación |
| **DynamoDB** | NoSQL Database | Almacena metadatos de documentos (incluyendo authenticationStatus) |
| **MinIO** | Object Storage (S3-compatible) | Almacena archivos físicos de documentos |


## ADR

Los registros de toma de decisiones de Arquitectura quedaron guardados en https://github.com/edwaraco/carpetaCiudadana/tree/main/docs/ADR, este contiene tanto las asociadas para el despliegue como la selección de patrones de Arquitectura y Tecnologias implementadas.


## V1: Implementar para carpeta ciudadana:

- Registro de un ciudadano a la carpeta ciudadana
- Autenticacion en el operador por parte del Ciudadano (Login)
- Cargar Documentos en la Carpeta Ciudadana
- Autenticar Documentos atraves de Gov  Carpeta
