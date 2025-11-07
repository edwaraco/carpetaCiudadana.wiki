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

## Diagrama de casos de Uso ó Historias de Usuario 
- Backlog
  - https://github.com/users/edwaraco/projects/2/views/2

## Diagrama de Componentes (Logicos y Tecnicos) (Ver Definicion abajo)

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
**Componentes del sistema**

| Componente | Tecnología | Función |
|------------|-----------|---------|
| **carpeta-ciudadana-service** | Java/Spring Boot | API REST para gestión de documentos |
| **DynamoDB** | NoSQL Database | Almacena metadatos y auditoría |
| **MinIO** | Object Storage (S3) | Almacena archivos físicos |
| **RabbitMQ** | Message Broker | Publica eventos para procesamiento asíncrono |


### Registrar usuarios

### Autenticar documentos


## ADR

Los registros de toma de decisiones de Arquitectura quedaron guardados en https://github.com/edwaraco/carpetaCiudadana/tree/main/docs/ADR, este contiene tanto las asociadas para el despliegue como la selección de patrones de Arquitectura y Tecnologias implementadas.


## V1: Implementar para carpeta ciudadana:

- Registro de un ciudadano a la carpeta ciudadana
- Autenticacion en el operador por parte del Ciudadano (Login)
- Cargar Documentos en la Carpeta Ciudadana
- Autenticar Documentos atraves de Gov  Carpeta
