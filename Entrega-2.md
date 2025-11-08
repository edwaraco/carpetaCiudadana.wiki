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

```mermaid
graph TB
    subgraph "Servicios Externos"
        GovCarpeta["🌐 GovCarpeta API<br/>Heroku<br/>https://govcarpeta-apis-4905ff3c005b.herokuapp.com<br/>Protocol: HTTPS"]
        SendGrid["📧 SendGrid API<br/>Email Service<br/>Protocol: HTTPS"]
    end

    subgraph "Local - User PC"
        subgraph "OS (Any)"
            subgraph "Docker Server"
                subgraph "Kubernetes Cluster (Minikube, Docker Driver)"
                    subgraph "Frontend Layer"
            CitizenWeb["🖥️ citizen-web<br/>React + TypeScript + Vite<br/>Nginx<br/>Port: 80 (internal: 8080)<br/>NodePort: -<br/>Service: LoadBalancer"]
        end

        subgraph "Application Services"
            AuthService["🔐 auth-service<br/>Go 1.23 + Echo<br/>Port: 8080<br/>NodePort: 30080<br/>JWT Authentication<br/>Service: ClusterIP + NodePort"]
            
            CarpetaService["📂 carpeta-ciudadana-service<br/>Spring Boot 3.2 + Java 21<br/>Port: 8080<br/>NodePort: 30081<br/>Document Management<br/>Service: LoadBalancer + NodePort"]
            
            CiudadanoRegistry["👤 ciudadano-registry-service<br/>Spring Boot 3.2 + Java 17<br/>Port: 8081<br/>NodePort: -<br/>Citizen Registration<br/>Service: ClusterIP"]
            
            DocAuthService["✅ document-authentication-service<br/>Python 3.13 + FastAPI<br/>Port: 8083<br/>NodePort: 30093<br/>Document Verification<br/>Service: ClusterIP + NodePort"]
            
            NotifService["📨 notifications-service<br/>Go 1.23 + Echo<br/>Port: 8080<br/>NodePort: 30090<br/>Email Notifications<br/>Service: ClusterIP + NodePort"]
        end

        subgraph "Message Broker"
            RabbitMQ["🐰 RabbitMQ Cluster<br/>RabbitMQ 3.13-management<br/>3 Nodes (StatefulSet)<br/>───────────────<br/>carpeta-rabbitmq-server-0 (seed)<br/>carpeta-rabbitmq-server-1<br/>carpeta-rabbitmq-server-2<br/>───────────────<br/>AMQP Port: 5672<br/>Management UI: 15672<br/>Prometheus: 15692<br/>───────────────<br/>Quorum Queues:<br/>- document_verification_request<br/>- document_verified_response<br/>- document_authenticated_response<br/>- notifications.email.queue<br/>───────────────<br/>Exchanges:<br/>- microservices.topic (topic)<br/>- carpeta.events (topic)<br/>───────────────<br/>Storage: 10Gi x 3 (PVC)<br/>Service: LoadBalancer"]
        end

        subgraph "Data Layer"
            AuthPostgres["🗄️ auth-postgres<br/>PostgreSQL 15-alpine<br/>Port: 5432<br/>Database: auth_service_db<br/>Tables:<br/>- users<br/>- audit_logs<br/>Service: ClusterIP"]
            
            DynamoDB["📊 DynamoDB Local<br/>amazon/dynamodb-local<br/>Port: 8000<br/>Tables:<br/>- CarpetaCiudadano<br/>- Documento<br/>- HistorialAcceso<br/>Service: ClusterIP"]
            
                        MinIO["📦 MinIO<br/>minio/minio:latest<br/>API Port: 9000<br/>Console Port: 9001<br/>NodePort Console: 30901<br/>Bucket: carpeta-ciudadana-docs<br/>Storage:<br/>- Documentos PDF/JPEG/PNG<br/>- Presigned URLs (15min)<br/>Service: ClusterIP + NodePort (console)"]
                    end
                end
            end
        end
    end

    %% Frontend to Services
    CitizenWeb -->|"HTTP/REST<br/>Port 8080"| AuthService
    CitizenWeb -->|"HTTP/REST<br/>Port 8080"| CarpetaService
    CitizenWeb -->|"HTTP/REST<br/>Port 8083<br/>authenticateDocument"| DocAuthService
    
    %% Auth Service connections
    AuthService -->|"HTTP/REST<br/>Port 8081<br/>validate/register citizen"| CiudadanoRegistry
    AuthService -->|"AMQP<br/>Port 5672<br/>user.registration.email<br/>user.registration.complete"| RabbitMQ
    AuthService -->|"SQL<br/>Port 5432<br/>Store users & audit"| AuthPostgres
    
    %% Carpeta Service connections
    CarpetaService -->|"HTTP/REST<br/>Port 9000<br/>Upload/Download docs"| MinIO
    CarpetaService -->|"HTTP<br/>Port 8000<br/>Store metadata"| DynamoDB
    CarpetaService -->|"AMQP<br/>Port 5672<br/>document events"| RabbitMQ
    
    %% Ciudadano Registry connections
    CiudadanoRegistry -->|"HTTPS<br/>validateCitizen<br/>registerCitizen<br/>unregisterCitizen"| GovCarpeta
    CiudadanoRegistry -->|"HTTP/REST<br/>Port 8080<br/>create folder"| CarpetaService
    CiudadanoRegistry -->|"HTTP<br/>Port 8000<br/>Store registry"| DynamoDB
    
    %% Document Auth Service connections
    DocAuthService -->|"HTTP/REST<br/>Port 8080<br/>get presigned URL"| CarpetaService
    DocAuthService -->|"HTTPS<br/>authenticateDocument"| GovCarpeta
    DocAuthService -->|"AMQP<br/>Port 5672<br/>publish auth result"| RabbitMQ
    
    %% Notifications Service connections
    RabbitMQ -->|"AMQP<br/>Port 5672<br/>consume events"| NotifService
    NotifService -->|"HTTPS<br/>Send emails"| SendGrid
    
    %% Styling
    classDef frontend fill:#e1f5ff,stroke:#01579b,stroke-width:3px,color:#000
    classDef service fill:#fff3e0,stroke:#e65100,stroke-width:2px,color:#000
    classDef messaging fill:#f3e5f5,stroke:#4a148c,stroke-width:3px,color:#000
    classDef database fill:#e8f5e9,stroke:#1b5e20,stroke-width:2px,color:#000
    classDef external fill:#ffebee,stroke:#b71c1c,stroke-width:2px,color:#000
    
    class CitizenWeb frontend
    class AuthService,CarpetaService,CiudadanoRegistry,DocAuthService,NotifService service
    class RabbitMQ messaging
    class AuthPostgres,DynamoDB,MinIO database
    class GovCarpeta,SendGrid external
```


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



## Implementación Final

### Tecnologías por Componente

---

**Frontend**

| Componente | Tecnología | Puerto | Tipo |
|------------|-----------|--------|------|
| citizen-web | React 19 + TypeScript + Vite + Nginx | 80 (8080) | LoadBalancer |

---

**Servicios de Aplicación**

| Servicio | Tecnología | Puerto Interno | NodePort | Tipo |
|----------|-----------|----------------|----------|------|
| auth-service | Go 1.23 + Echo Framework | 8080 | 30080 | ClusterIP + NodePort |
| carpeta-ciudadana-service | Spring Boot 3.2 + Java 21 | 8080 | 30081 | LoadBalancer + NodePort |
| ciudadano-registry-service | Spring Boot 3.2 + Java 17 | 8081 | - | ClusterIP |
| document-authentication-service | Python 3.13 + FastAPI | 8083 | 30093 | ClusterIP + NodePort |
| notifications-service | Go 1.23 + Echo Framework | 8080 | 30090 | ClusterIP + NodePort |

---

**Message Broker**

| Componente | Tecnología | Puertos | Tipo |
|------------|-----------|---------|------|
| RabbitMQ Cluster | RabbitMQ 3.13-management (3 nodos) | AMQP: 5672<br/>Management: 15672<br/>Prometheus: 15692 | LoadBalancer |

---

**Capa de Datos**

| Componente | Tecnología | Puerto | Tipo |
|------------|-----------|--------|------|
| auth-postgres | PostgreSQL 15-alpine | 5432 | ClusterIP |
| dynamodb-local | amazon/dynamodb-local | 8000 | ClusterIP |
| minio | minio/minio:latest | API: 9000<br/>Console: 9001 (NodePort: 30901) | ClusterIP + NodePort |

---

**Servicios Externos**

| Servicio | URL | Protocolo |
|----------|-----|-----------|
| GovCarpeta API | <https://govcarpeta-apis-4905ff3c005b.herokuapp.com> | HTTPS |
| SendGrid | SendGrid API | HTTPS |

---

### Protocolos de Comunicación

---

**HTTP/REST**

- **citizen-web → auth-service**: Autenticación, registro, gestión de perfil
- **citizen-web → carpeta-ciudadana-service**: Gestión de documentos, carpetas
- **auth-service → ciudadano-registry-service**: Validación y registro de ciudadanos
- **carpeta-ciudadana-service → minio**: Upload/Download de documentos
- **carpeta-ciudadana-service → dynamodb-local**: Almacenamiento de metadatos
- **ciudadano-registry-service → carpeta-ciudadana-service**: Creación de carpetas
- **ciudadano-registry-service → dynamodb-local**: Registro de ciudadanos
- **document-authentication-service → carpeta-ciudadana-service**: Obtención de URLs prefirmadas

---

**HTTPS (Servicios Externos)**

- **ciudadano-registry-service → GovCarpeta**: Validación/registro/desregistro de ciudadanos
- **document-authentication-service → GovCarpeta**: Autenticación de documentos
- **notifications-service → SendGrid**: Envío de emails

---

**AMQP (RabbitMQ)**

- **auth-service → RabbitMQ**: Publica eventos de registro de usuario
  - `user.registration.email` (verificación)
  - `user.registration.complete` (bienvenida)
- **carpeta-ciudadana-service → RabbitMQ**: Publica eventos de documentos
- **document-authentication-service → RabbitMQ**: Publica resultados de autenticación
  - `document_authenticated_response`
- **RabbitMQ → notifications-service**: Consume eventos para enviar notificaciones

---

**SQL**

- **auth-service → auth-postgres**: Almacenamiento de usuarios y auditoría

---

### Colas y Exchanges de RabbitMQ

---

**Exchanges**

| Exchange | Tipo | Uso |
|----------|------|-----|
| microservices.topic | topic | Eventos generales del sistema |
| carpeta.events | topic | Eventos específicos de carpeta |

---

**Queues**

| Queue | Tipo | Propósito |
|-------|------|-----------|
| document_verification_request | quorum | Solicitudes de verificación |
| document_verified_response | quorum | Respuestas de verificación |
| document_authenticated_response | quorum | Resultados de autenticación |
| notifications.email.queue | quorum | Emails a enviar |

---

**Routing Keys**

- `user.registration.email`: Email de verificación
- `user.registration.complete`: Email de bienvenida
- `document.verified`: Documento verificado
- `document.authenticated`: Documento autenticado

---

### Almacenamiento

---

**PostgreSQL (auth-postgres)**

- **users**: Usuarios registrados con contraseñas hasheadas
- **audit_logs**: Auditoría de operaciones de seguridad

---

**DynamoDB Local**

- **CarpetaCiudadano**: Metadatos de carpetas ciudadanas
- **Documento**: Metadatos de documentos (título, tipo, contexto, hash, estado)
- **HistorialAcceso**: Auditoría de accesos a documentos

---

**MinIO**

- **Bucket**: `carpeta-ciudadana-docs`
- **Contenido**: Archivos PDF, JPEG, PNG
- **URLs prefirmadas**: Válidas por 15 minutos
- **Tamaño máximo**: 50MB por archivo

---

### Notas de Despliegue

1. **Cluster**: Minikube con driver Docker
2. **Namespace**: `carpeta-ciudadana` (todos los servicios)
3. **Image Pull Policy**: `Never` o `IfNotPresent` (imágenes locales)
4. **Persistencia**:
   - RabbitMQ: 10Gi x 3 nodos (PVC)
   - PostgreSQL: EmptyDir (no persistente en esta configuración)
   - MinIO: EmptyDir (no persistente en esta configuración)
5. **Alta Disponibilidad**:
   - RabbitMQ: 3 nodos con Quorum Queues
   - Frontend: 3 réplicas
   - Otros servicios: 3 réplicas también con balanceador de carga
   - Todo puede ser escalado según demanda