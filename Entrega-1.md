# Requerimientos Funcionales

# Requisitos no Funcionales (vs QoS)

# Diagrama de Contexto
El diagrama de contexto muestra el sistema Carpeta Ciudadana y cómo interactúa con usuarios y sistemas externos.

```mermaid
flowchart LR
    %%{init: {'theme': 'neutral', "flowchart" : { "curve" : "basis" } } }%%
    %% ============================================
    %% ACTORES (Izquierda)
    %% ============================================
    subgraph actors["<b>Actores</b>"]
        ciudadano["<b>👤 Ciudadano</b><br/>Usuario final que almacena y<br/>comparte documentos personales.<br/>Interactúa mediante apps web"]
    end

    %% ============================================
    %% SISTEMA PRINCIPAL (Centro)
    %% ============================================
    subgraph operator["<b>Mi Operador</b>"]
        carpeta["<b>💼 Sistema Operador<br/>Carpeta Ciudadana</b><br/><br/>Almacena documentos digitales<br/>a perpetuidad, gestiona<br/>transferencias P2P entre<br/>operadores y permite portabilidad"]
    end

    %% ============================================
    %% SISTEMAS EXTERNOS (Derecha)
    %% ============================================
    
    subgraph gov["<b>Gobierno de Colombia</b>"]
        mintic["<b>🗂️ Centralizador MinTIC</b><br/>Registro minimalista<br/>email → operador<br/>NO almacena documentos"]
        gov_authorization["<b>🔐 Notaria</b><br/>(Mismo centralizador)<br/>Autentica documento"]
    end

    otro_operador["<b>🔄 Otros Operadores</b><br/>GovCarpeta, MiCarpeta<br/>Mismo estándar de<br/>interoperabilidad<br/>Carpetas de otros ciudadanos"]

    subgraph providers["<b>Proveedores de Servicios Externos</b>"]
        email["<b>📧 Servicio de Email</b><br/>Proveedor SMTP<br/>Notificaciones y docs<br/>a entidades sin operador"]
        cloud_service["<b>☁️ Cloud service</b><br/>Almacena documentos (S3, Google object storage, Dynamo, RDS)"]
    end

    %% ============================================
    %% RELACIONES: Actores → Sistema
    %% ============================================
    ciudadano <-->|"Registra cuenta,<br/>almacena/consulta docs,<br/>autoriza envíos<br/>(HTTPS/REST + JWT)"| carpeta

    %% ============================================
    %% RELACIONES: Sistema → Externos
    %% ============================================
    carpeta <-->|"Consulta ubicación<br/>Registra ciudadanos<br/>Valida no asociación con otro operador<br/>Actualiza portabilidad<br/>(HTTPS/REST)"| mintic
    carpeta <-->|"Autentica documento<br/>(HTTPS/REST)"| gov_authorization
    
    carpeta <-->|"Transferencias<br/>directas de docs<br/>Coordina portabilidad<br/>(HTTPS/REST)"| otro_operador
    
    carpeta <-->|"Notificaciones<br/>(HTTPS/REST)"| email
    carpeta <-->|"Persistencia Documentos<br/>(HTTPS/REST)"| cloud_service

    %% ============================================
    %% ESTILOS
    %% ============================================
    classDef actorStyle fill:#08427B,stroke:#052E56,color:#fff,stroke-width:2px
    classDef systemStyle fill:#1168BD,stroke:#0B4884,color:#fff,stroke-width:3px
    classDef externalStyle fill:#999999,stroke:#666666,color:#fff,stroke-width:2px
    classDef boundaryStyle fill:#ffffff,stroke:#444444,stroke-width:2px,stroke-dasharray:5 5

    class ciudadano,entidad,admin actorStyle
    class carpeta systemStyle
    class mintic,otro_operador,email,cloud_service,gov_authorization externalStyle
```

El avance del segundo diagrama C4 puede encontrarse aquí: https://github.com/edwaraco/carpetaCiudadana/blob/main/docs/c4_diagrams.md#c4-level-2-container-diagram

# Extras

## Lenguaje Ubicuo

Primero identifiquemos el **vocabulario del dominio** que utilizan los expertos del negocio (gobierno, ciudadanos, entidades) basándonos SOLO en el documento.

### Términos Clave del Dominio

| Término | Definición del Dominio | Sinónimos Evitar |
|---------|------------------------|------------------|
| **Carpeta Ciudadana** | Repositorio virtual personal donde se almacenan documentos del ciudadano a perpetuidad | "Sistema", "Plataforma", "Base de datos" |
| **Carpeta Institucional** | Repositorio virtual de una entidad donde almacena documentos emitidos y recibidos | "Cuenta empresarial", "Carpeta de empresa" |
| **Ciudadano** | Persona física registrada en el sistema con cédula válida | "Usuario", "Cliente", "Persona" |
| **Entidad Institucional** | Organización pública o privada (identificada por NIT) registrada en el sistema. Puede actuar con Rol Emisor, Rol Receptor, o ambos simultáneamente | "Empresa", "Institución", "Organización" |
| **Rol Emisor** | Capacidad de una entidad institucional para generar y enviar documentos certificados con firma digital | "Entidad Emisora", "Certificador" |
| **Rol Receptor** | Capacidad de una entidad institucional para solicitar y recibir documentos de ciudadanos | "Entidad Receptora", "Solicitante" |
| **Operador** | Empresa privada o pública que provee infraestructura para gestionar carpetas | "Proveedor", "Vendor", "Hosting" |
| **Centralizador** | Servicio del MinTIC que facilita interoperabilidad entre operadores | "Gateway", "Router central" |
| **Documento Certificado** | Documento firmado digitalmente por entidad avaladora | "Documento oficial", "Documento válido" |
| **Documento Temporal** | Documento subido por ciudadano sin firma de entidad | "Documento no certificado", "Documento borrador" |
| **Firma Digital** | Mecanismo criptográfico que garantiza autenticidad e integridad del documento | "Certificado digital", "Sello digital" |
| **Metadatos** | Información que describe, clasifica y contextualiza un documento | "Información del documento", "Atributos" |
| **Emisión** | Acción de una entidad de generar y enviar documento certificado a ciudadano | "Crear documento", "Publicar documento" |
| **Solicitud de Documentos** | Petición formal de una entidad para que ciudadano comparta documentos específicos | "Pedido", "Request" |
| **Autorización de Envío** | Consentimiento explícito del ciudadano para compartir documentos con entidad | "Permiso", "Aprobación" |
| **Portabilidad** | Transferencia de ciudadano/entidad de un operador a otro | "Migración", "Cambio de operador" |
| **Envío de Documento** | Transferencia de documento de una carpeta a otra | "Compartir", "Transferir" |
| **Almacenamiento a Perpetuidad** | Garantía de que documentos certificados se mantienen indefinidamente | "Permanente", "Para siempre" |
| **Servicio Premium** | Funcionalidad de pago ofrecida por operadores más allá de servicios básicos | "Servicio de pago", "Funcionalidad adicional" |
| **Interoperabilidad** | Capacidad de diferentes operadores de intercambiar documentos y datos | "Compatibilidad", "Integración" |
| **Registraduría** | Entidad del estado que valida identidad de ciudadanos | - |
| **Trámite** | Proceso administrativo para el cual se solicitan/envían documentos | "Proceso", "Gestión" |

### Frases del Lenguaje Ubicuo

Estas son frases que **deberían usarse** en conversaciones con expertos del dominio:

- "El ciudadano **autoriza el envío** de documentos a la entidad institucional"
- "La entidad institucional **con rol emisor emite un documento certificado** al ciudadano"
- "La entidad institucional **con rol receptor solicita documentos** al ciudadano para un trámite"
- "La universidad **actúa con ambos roles**: emite diplomas y recibe documentos de candidatos"
- "El operador **gestiona la carpeta** del ciudadano"
- "Los documentos certificados se **almacenan a perpetuidad**"
- "El ciudadano puede **solicitar portabilidad** a otro operador"
- "El centralizador **facilita la interoperabilidad** entre operadores"

Estas son frases que **NO deberían usarse** en conversaciones con expertos del dominio:

- "El usuario sube un archivo al servidor"
- "El sistema guarda el documento en la base de datos"
- "La empresa consulta la API para obtener datos"
