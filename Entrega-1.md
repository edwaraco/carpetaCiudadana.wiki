# Introducción

**Carpeta Ciudadana**: Sistema nacional de gestión de documentos digitales para Colombia.

**Principio fundamental:** "El ciudadano no debe ser el mensajero del estado"

Esto significa que los ciudadanos no deberían tener que estar llevando físicamente documentos de una entidad a otra. En su lugar, el sistema permite compartir documentos digitalmente de forma segura.

**Por ejemplo:**
Imagina que actualmente necesitas llevar tu diploma físico a 5 lugares diferentes. Con Carpeta Ciudadana, subes el diploma una vez y lo compartes electrónicamente con quien necesites, sin moverte de tu casa.

## Propósito Educativo

Este proyecto es desarrollado con **fines exclusivamente educativos** como parte del curso **Arquitecturas Avanzadas de Software** de la **Universidad EAFIT**.

**Institución:** Universidad EAFIT
**Curso:** Arquitecturas Avanzadas de Software
**Programa:** Ingeniería de Sistemas / Posgrado
**Objetivo:** Análisis y diseño arquitectónico de un sistema distribuido a escala nacional

## Integrantes

- Edward Alejandro Rayo Cortes
- Pascual Gomez Londoño
- Sebastian Restrepo Ortiz
- Esteban Vergara Giraldo

## Repositorio

- https://github.com/edwaraco/carpetaCiudadana
- Draft Docs: https://github.com/edwaraco/carpetaCiudadana/tree/main/docs

# Requisitos Funcionales

Este documento se enfoca en los siguientes casos de uso críticos:

1. **Crear Ciudadano** - Registro inicial usando APIs de MinTIC (`/apis/registerCitizen`, `/apis/validateCitizen`)
2. **Autenticación de Usuarios** - Login básico con JWT
3. **Subir Documentos** - Almacenamiento de documentos certificados y temporales
4. **Autenticar/Firmar Documentos** - Autenticación usando `/apis/authenticateDocument` de MinTIC
5. **Transferencia de Operador** - Portabilidad usando APIs de MinTIC (`/apis/getOperators`, `/apis/registerTransferEndPoint`)

## 1. Crear Ciudadano

**Bounded Context:** Identidad y Registro  
**Aggregate Root:** RegistroCiudadano  
**Propósito:** Gestionar el registro inicial y creación de carpeta personal

---

**FR-CU-01: Registro Inicial de Ciudadano**

**Como** ciudadano colombiano  
**Quiero** registrarme en el sistema  
**Para** obtener mi carpeta ciudadana y ID único permanente

**Criterios de Aceptación:**

- ✅ El sistema debe validar que el ciudadano no esté registrado usando `/apis/validateCitizen/{id}`
- ✅ El sistema debe registrar al ciudadano usando `/apis/registerCitizen` con:
  - `id`: Identificación del ciudadano (número)
  - `name`: Nombre completo del ciudadano
  - `address`: Dirección del ciudadano
  - `email`: Email del ciudadano
  - `operatorId`: ID del operador actual
  - `operatorName`: Nombre del operador
- ✅ El sistema debe crear la carpeta del ciudadano con identificador único (UUID interno)
- ✅ El sistema debe manejar respuesta 201 (éxito) o 501 (ya registrado)
- ✅ El sistema debe mantener registro de auditoría del proceso

**Ejemplo de registro:**

```json
{
  "id": 1234567890,
  "name": "Carlos Andres Caro",
  "address": "Cra 54 # 45 -67",
  "email": "caro@mymail.com",
  "operatorId": "65ca0a00d833e984e2608756",
  "operatorName": "Operador Ciudadano"
}
```

**Fuente:** Swagger MinTIC - `/apis/registerCitizen`

---

**FR-CU-02: Validación de Ciudadano Existente**

**Como** operador  
**Quiero** validar si un ciudadano ya está registrado en el sistema  
**Para** evitar registros duplicados

**Criterios de Aceptación:**

- ✅ El sistema debe consultar `/apis/validateCitizen/{id}` con la identificación del ciudadano
- ✅ El sistema debe manejar respuesta 200 (ciudadano disponible) o 204 (ya registrado)
- ✅ El sistema debe manejar errores 501 (parámetros incorrectos) y 500 (error de aplicación)
- ✅ El sistema debe registrar el resultado de la validación
- ✅ El sistema debe proceder con el registro solo si el ciudadano está disponible

**Fuente:** Swagger MinTIC - `/apis/validateCitizen/{id}`

---

**FR-CU-03: Desregistro de Ciudadano**

**Como** operador  
**Quiero** desregistrar un ciudadano de mi operador  
**Para** permitir transferencia a otro operador

**Criterios de Aceptación:**

- ✅ El sistema debe usar `/apis/unregisterCitizen` con:
  - `id`: Identificación del ciudadano
  - `operatorId`: ID del operador actual
  - `operatorName`: Nombre del operador
- ✅ El sistema debe manejar respuesta 201 (desregistrado exitosamente) o 204 (sin contenido)
- ✅ El sistema debe manejar errores 501 (parámetros incorrectos) y 500 (error de aplicación)
- ✅ El sistema debe mantener backup de datos por 30 días adicionales
- ✅ El sistema debe registrar el proceso de desregistro en auditoría

**Ejemplo de desregistro:**

```json
{
  "id": 1234567890,
  "operatorId": "65ca0a00d833e984e2608756",
  "operatorName": "Operador Ciudadano"
}
```

**Fuente:** Swagger MinTIC - `/apis/unregisterCitizen`

## 2. Autenticación de Usuarios

**Bounded Context:** Autenticación y Autorización  
**Aggregate Root:** SesionUsuario  
**Propósito:** Proteger acceso seguro al sistema

---

**FR-AU-01: Autenticación de Ciudadanos**

**Como** ciudadano  
**Quiero** autenticarme de forma segura  
**Para** acceder a mi carpeta personal

**Criterios de Aceptación:**

- ✅ El sistema debe implementar autenticación básica con usuario y contraseña
- ✅ El sistema debe generar tokens JWT con expiración
- ✅ El sistema debe invalidar sesiones después de inactividad
- ✅ El sistema debe registrar todos los intentos de autenticación (exitosos y fallidos)
- ✅ El sistema debe requerir re-autenticación para acciones sensibles
- ✅ El sistema debe validar credenciales contra base de datos local

**Fuente:** Caso de estudio página 3 - "debe haber un mecanismo sólido de autenticación"

---

**FR-AU-03: Control de Acceso Granular**

**Como** sistema  
**Quiero** implementar control de acceso complejo  
**Para** evitar accesos no autorizados

**Criterios de Aceptación:**

- ✅ El sistema debe implementar permisos a nivel de documento
- ✅ Solo el propietario puede ver sus documentos por defecto
- ✅ Entidades solo pueden ver documentos explícitamente compartidos
- ✅ El sistema debe implementar time-based access (acceso temporal)
- ✅ El sistema debe implementar purpose-based access (acceso por propósito específico)
- ✅ El sistema debe prevenir modificaciones no autorizadas
- ✅ El sistema debe implementar principio de menor privilegio

**Fuente:** Caso de estudio página 3 - "debe haber complejos sistemas de autorización para evitar que las personas no autorizadas vean o modifiquen los documentos"

---

**FR-AU-04: Auditoría de Seguridad**

**Como** operador  
**Quiero** mantener logs de auditoría de todas las operaciones de seguridad  
**Para** cumplir con requisitos regulatorios

**Criterios de Aceptación:**

- ✅ El sistema debe registrar todos los accesos a documentos
- ✅ El sistema debe registrar todas las autorizaciones otorgadas/revocadas
- ✅ El sistema debe registrar todos los cambios de permisos
- ✅ Los logs deben ser inmutables
- ✅ Los logs deben conservarse por mínimo 5 años
- ✅ El sistema debe permitir consulta de logs por período y usuario
- ✅ El sistema debe generar reportes de auditoría

**Fuente:** Caso de estudio - implícito por requisitos de seguridad

## 3. Subir Documentos

**Bounded Context:** Carpeta Personal  
**Aggregate Root:** CarpetaCiudadano  
**Propósito:** Gestionar almacenamiento de documentos certificados y temporales

---

**FR-SD-01: Almacenamiento de Documentos Certificados**

**Como** ciudadano  
**Quiero** almacenar documentos certificados (firmados digitalmente)  
**Para** mantenerlos a perpetuidad sin límite de tamaño

**Criterios de Aceptación:**

- ✅ El sistema debe aceptar documentos firmados digitalmente
- ✅ NO debe existir límite de tamaño para documentos certificados
- ✅ El sistema debe almacenar los metadatos asociados:
  - Clasificación: Tipo de documento (CEDULA, DIPLOMA, ACTA_GRADO, etc.)
  - Identificación: Título, número de documento
  - Contexto: EDUCACION, NOTARIA, REGISTRADURIA, SALUD, etc.
  - Entidad avaladora: Quién certifica el documento
  - Fechas: Emisión, vigencia, recepción
  - Tags: Etiquetas adicionales para búsqueda
- ✅ El sistema debe preservar la firma digital junto con el documento
- ✅ El sistema debe calcular y almacenar el hash SHA-256 del documento
- ✅ El sistema debe asignar UUID único a cada documento
- ✅ El sistema debe validar la integridad del documento antes de almacenar

**Tipos de documentos certificados:**

- Documentos de identidad (Registraduría)
- Diplomas y actas de grado (Instituciones educativas)
- Certificaciones de alergias
- Escrituras
- Declaraciones de renta
- Información de participación en sociedades

**Fuente:** Caso de estudio página 3 - "se espera que todos los documentos certificados puedan mantenerse sin importar su tamaño"

---

**FR-SD-03: Recepción de Documentos por Ciudadano**

**Como** ciudadano  
**Quiero** recibir documentos en mi carpeta o por email  
**Para** acceder a documentos enviados por entidades

**Criterios de Aceptación:**

- ✅ **Si el ciudadano está registrado en un operador:**
  - Los documentos deben transferirse P2P entre operadores
  - Los documentos deben aparecer automáticamente en la carpeta del ciudadano
- ✅ **Si el ciudadano NO está registrado en ningún operador:**
  - Los documentos deben enviarse por correo electrónico tradicional
  - El sistema debe usar el email del ciudadano registrado en MinTIC
- ✅ El sistema debe consultar MinTIC para determinar si el ciudadano tiene operador
- ✅ El sistema debe extraer y almacenar metadatos del documento
- ✅ El sistema debe generar notificación de documento recibido
- ✅ El sistema debe mantener el documento en cola si la carpeta está en proceso de portabilidad
- ✅ El sistema debe rechazar documentos de remitentes no autorizados

**Flujo de decisión:**

1. Entidad quiere enviar documento a ciudadano
2. Sistema consulta MinTIC: "¿Ciudadano X tiene operador?"
3. **Si SÍ:** Transferencia P2P operador → operador → carpeta ciudadano
4. **Si NO:** Envío por email tradicional

**Fuente:** Caso de estudio página 2 - "de lo contrario, le llegarán por correo electrónico"

---

**FR-SD-04: Visualización y Descarga de Documentos**

**Como** ciudadano  
**Quiero** visualizar y descargar mis documentos  
**Para** acceder a ellos cuando los necesite

**Criterios de Aceptación:**

- ✅ El sistema debe permitir visualizar documentos sin descargarlos (vista previa)
- ✅ El sistema debe permitir descargar documentos individuales
- ✅ Los documentos descargados deben mantener su firma digital
- ✅ El sistema debe soportar formatos: PDF, JPEG, PNG
- ✅ El sistema debe validar la integridad del documento antes de descarga (verificación de hash)
- ✅ El sistema debe registrar cada acceso en el historial de accesos
- ✅ El sistema debe generar URLs pre-firmadas con expiración para descargas seguras

**Fuente:** Caso de estudio página 2 - "Andrés podrá descargarlos para imprimirlos, o dejarlos allí para su archivo a perpetuidad"

## 4. Autenticar/Firmar Documentos

**Bounded Context:** Firma y Certificación  
**Aggregate Root:** DocumentoCertificado  
**Propósito:** Garantizar autenticidad legal de documentos

---

**FR-AF-01: Autenticación de Documentos**

**Como** entidad institucional  
**Quiero** autenticar documentos usando el servicio de MinTIC  
**Para** garantizar su autenticidad legal

**Criterios de Aceptación:**

- ✅ El sistema debe usar `/apis/authenticateDocument` con:
  - `idCitizen`: Identificación del ciudadano destinatario
  - `UrlDocument`: URL del documento a autenticar (ej: S3)
  - `documentTitle`: Título del documento
- ✅ El sistema debe manejar respuesta 200 con mensaje de confirmación
- ✅ El sistema debe manejar errores 204 (sin contenido), 501 (parámetros incorrectos) y 500 (error de aplicación)
- ✅ El sistema debe mantener trazabilidad de qué funcionario solicitó la autenticación
- ✅ El sistema debe almacenar documentos autenticados con metadatos de autenticación
- ✅ El sistema debe registrar el proceso de autenticación en auditoría

**Ejemplo de autenticación:**

```json
{
  "idCitizen": 1234567890,
  "UrlDocument": "https://bucket.s3.amazonaws.com/documento.pdf?AWSAccessKeyId=...",
  "documentTitle": "Diploma Grado"
}
```

**Fuente:** Swagger MinTIC - `/apis/authenticateDocument`

## 5. Transferencia de Operador

**Bounded Context:** Gestión de Portabilidad  
**Aggregate Root:** ProcesoPortabilidad  
**Propósito:** Gestionar cambio de operador manteniendo identidad permanente

---

**FR-TO-01: Consulta de Operadores Disponibles**

**Como** operador  
**Quiero** consultar la lista de operadores disponibles  
**Para** facilitar transferencias de ciudadanos

**Criterios de Aceptación:**

- ✅ El sistema debe usar `/apis/getOperators` para obtener lista de operadores
- ✅ El sistema debe manejar respuesta 200 con array de operadores:
  - `OperatorId`: ID del operador
  - `operatorName`: Nombre del operador
  - `transferAPIURL`: URL para transferencias
- ✅ El sistema debe manejar errores 501 (parámetros incorrectos) y 500 (error de aplicación)
- ✅ El sistema debe cachear la lista de operadores para optimizar rendimiento
- ✅ El sistema debe actualizar cache periódicamente

**Ejemplo de respuesta:**

```json
[
  {
    "OperatorId": "65ca0a00d833e984e2608756",
    "operatorName": "Operador 123",
    "transferAPIURL": "http://mioperador.com/api/transferCitizen"
  }
]
```

**Fuente:** Swagger MinTIC - `/apis/getOperators`

---

**FR-TO-02: Registro de Endpoints de Transferencia**

**Como** operador  
**Quiero** registrar mis endpoints para recibir transferencias  
**Para** permitir transferencias P2P entre operadores

**Criterios de Aceptación:**

- ✅ El sistema debe usar `/apis/registerTransferEndPoint` con:
  - `idOperator`: ID del operador
  - `endPoint`: URL para recibir transferencias
  - `endPointConfirm`: URL para confirmar transferencias (opcional)
- ✅ El sistema debe manejar respuesta 201 (actualizado exitosamente)
- ✅ El sistema debe manejar errores 501 (parámetros incorrectos) y 500 (error de aplicación)
- ✅ El sistema debe registrar endpoints en formato estándar
- ✅ El sistema debe mantener actualizados los endpoints de transferencia

**Ejemplo de registro:**

```json
{
  "idOperator": "65ca0a00d833e984e2608756",
  "endPoint": "http://mioperador.com/api/transferCitizen",
  "endPointConfirm": "http://mioperador.com/api/transferCitizenConfirm"
}
```

**Fuente:** Swagger MinTIC - `/apis/registerTransferEndPoint`

---

**FR-TO-04: Proceso Completo de Transferencia de Ciudadano**

**Como** operador origen  
**Quiero** transferir un ciudadano a otro operador manteniendo integridad de datos  
**Para** completar la portabilidad sin pérdida de información

**Criterios de Aceptación:**

**Transferencia de Datos:**

- ✅ El sistema debe desregistrar al ciudadano usando `/apis/unregisterCitizen`
- ✅ El sistema debe transferir datos directamente al operador destino usando su `transferAPIURL`
- ✅ El sistema debe registrar al ciudadano en el operador destino usando `/apis/registerCitizen`
- ✅ El sistema debe exportar TODOS los documentos (certificados y temporales)
- ✅ El sistema debe exportar TODOS los metadatos
- ✅ El sistema debe validar integridad de todos los documentos transferidos

**Gestión de Documentos en Tránsito:**

- ✅ Los documentos enviados durante portabilidad deben encolarse
- ✅ Una vez completada la portabilidad, documentos deben entregarse al nuevo operador
- ✅ NO debe haber pérdida de documentos durante la transición
- ✅ El sistema debe notificar al ciudadano si hay documentos pendientes de entrega
- ✅ El sistema debe mantener cola temporal durante portabilidad
- ✅ El sistema debe validar entrega de documentos pendientes

**Flujo de transferencia:**

1. **Preparación:** Encolar documentos que lleguen durante el proceso
2. **Desregistro:** Desregistrar ciudadano del operador origen usando `/apis/unregisterCitizen`
3. **Transferencia:** Transferir datos P2P al operador destino usando su `transferAPIURL`
4. **Registro:** Registrar ciudadano en operador destino usando `/apis/registerCitizen`
5. **Entrega:** Entregar documentos en cola al nuevo operador
6. **Validación:** Confirmar integridad de todos los datos transferidos

**Fuente:** Swagger MinTIC - combinación de endpoints de registro/desregistro + DDD análisis - "Impacto de portabilidad en documentos en tránsito"

---

**FR-TO-05: Registro de Operador**

**Como** operador  
**Quiero** registrarme en el sistema MinTIC  
**Para** poder operar en el ecosistema de carpeta ciudadana

**Criterios de Aceptación:**

- ✅ El sistema debe usar `/apis/registerOperator` con:
  - `nameOperator`: Nombre del operador
  - `adress`: Dirección del operador
  - `contactMail`: Email de contacto
  - `participants`: Array de nombres de participantes del equipo
- ✅ El sistema debe manejar respuesta 201 con ID del operador generado
- ✅ El sistema debe manejar errores 501 (parámetros incorrectos) y 500 (error de aplicación)
- ✅ El sistema debe almacenar el ID del operador para futuras operaciones

**Ejemplo de registro:**

```json
{
  "nameOperator": "Operador 123",
  "adress": "Cra 34 # 35 -67",
  "contactMail": "info@operador123.com",
  "participants": ["Nombre 1", "Nombre 2", "Nombre 3"]
}
```

**Fuente:** Swagger MinTIC - `/apis/registerOperator`

# Requisitos no Funcionales (vs QoS)

Este documento define los Requisitos No Funcionales (RNF) o atributos de Calidad de Servicio (QoS) que el sistema debe cumplir para operar como un proveedor certificado del gobierno, garantizando el cumplimiento normativo y la estabilidad a escala nacional.

- **Principio de Calidad**: Los RNF deben ser cuantificables, verificables y no negociables para los dominios Core y Supporting.

## Clasificación de Atributos (QoS)
Los RNF se organizan en categorías clave para Arquitecturas Avanzadas:

- Disponibilidad/Resiliencia
- Escalabilidad/Rendimiento
- Seguridad/Confidencialidad
- Mantenibilidad/Eficiencia

## 1. Disponibilidad y Resiliencia (prioridad)

__Propósito:__ Garantizar el acceso 24/7 a documentos críticos e inmutabilidad de datos.

|  ID  |	Métrica |	Criterio de Aceptación (QoS) |	Prioridad |
|----------|----------|----------|----------|
| RNF-01 |	Disponibilidad (Uptime) |	99.99% para el Core Domain (Carpeta Personal, Transferencia, Identidad). |	Crítica |
| RNF-02 |	Tiempo de Recuperación (RTO) |	El tiempo máximo para restaurar el servicio después de una caída total debe ser menor a 60 minutos. |	Alta |
| RNF-03 |	Pérdida de Datos (RPO) |	La pérdida máxima de datos aceptada (transacciones) debe ser menor a 5 minutos. |	Crítica |
| RNF-04 |	Tolerancia a Fallos |	El sistema debe ser resiliente al fallo de una región completa (o un centro de datos principal) sin interrupción del servicio. |	Alta |
| RNF-05 |	Respaldo de Documentos |	Se debe realizar copia de seguridad diaria de todos los documentos y metadatos, con retención mínima de 5 años. |	Alta |

## 2. Escalabilidad (prioridad)

__Propósito:__ Soportar la demanda masiva de la ciudadanía.

| ID | Métrica | Criterio de Aceptación (QoS)  |	Prioridad |
|----------|----------|----------|----------|
| RNF-06 |	Volumen de Usuarios |	El sistema debe diseñarse para manejar el registro y almacenamiento de datos de 55 millones de ciudadanos (100% de la población objetivo) a largo plazo. |	Alta |
| RNF-07 |	Usuarios Concurrentes | El sistema debe soportar picos de 660.000 usuarios concurrentes activos (basado en el 1% de la población total más un margen de diseño del 20%). |	Alta |
| RNF-08 |	Volumen de Transferencias |	Capacidad para gestionar picos de 5 millones de transferencias de documentos al día (un promedio de ≈1.25 transacciones por usuario activo diario). |	Alta |
| RNF-09 |	Escalado Horizontal |	Todos los componentes del Core Domain deben ser escalables horizontalmente (añadiendo nodos sin límite teórico). |	Alta |
| RNF-10 |	Almacenamiento |	La infraestructura debe proveer almacenamiento ilimitado (limitless storage) para documentos certificados. |	Crítica |

## 3. Rendimiento y Latencia (prioridad)

__Propósito:__ Asegurar que los procesos de Seguridad Crítica (cifrado, validación de firmas, MFA) tengan tiempo suficiente para ejecutarse, aceptando una mayor latencia.

| ID | Métrica | Criterio de Aceptación (QoS)  |	Prioridad |
|----------|----------|----------|----------|
| RNF-11 |	API Crítica (p95) |	El 95% de las respuestas de las APIs del Core Domain (Visualización, Autorización, que requieren verificación de firma/MFA) deben ser menores a 600 ms. |	Alta |
| RNF-12 |	Consulta Centralizador (p95) |	El 95% de las consultas al Service Registry del MinTIC deben ser menores a 150 ms. |	Alta |
| RNF-13 |	Tiempo de Transferencia |	La transferencia P2P de documentos debe ser menor a 8 segundos para archivos de hasta 10MB. |	Alta |
| RNF-14 |	Transacciones por Segundo |	El sistema debe ser capaz de procesar 2.000 transacciones por segundo (TPS) en la capa de persistencia de metadatos. |	Media |

## 4. Seguridad (prioridad)

__Propósito:__ Reforzar los aspectos de confidencialidad, autorización compleja y mecanismo de autenticación sólido elevándolos a estándares de "No Negociable" y endureciendo las métricas.

| ID | Métrica | Criterio de Aceptación (QoS)  |	Prioridad |
|----------|----------|----------|----------|
| RNF-15 |	Cifrado en Reposo |	Todos los documentos y metadatos deben ser cifrados en reposo usando AES-256 o superior. |	Crítica |
| RNF-16 |	Cifrado en Tránsito |	Toda la comunicación externa e interna debe usar TLS 1.3 o superior. |	Crítica |
| RNF-17 |	Autenticación |	La autenticación del ciudadano debe ser Multi-Factor Obligatoria (MFA) usando al menos un factor biométrico o certificado digital, con sesiones limitadas a 15 minutos de inactividad. |	No Negociable |
| RNF-18 |	Auditoría (Inmutabilidad) |	El historial de accesos y el log de auditoría de seguridad deben ser inmutables y conservarse por mínimo 5 años. |	Crítica |
| RNF-19 |	Cumplimiento Legal |	El sistema debe ser certificado bajo la norma ISO 27001, cumplir con Habeas Data y someterse a pruebas de penetración externas trimestrales. |	No Negociable |
| RNF-20 |	Autorización (Granular) |	El control de acceso debe ser granular a nivel de documento y basarse en el consentimiento explícito. La revocación de permisos debe ser inmediata. |	Crítica |

## 5. Mantenibilidad

__Propósito:__ Facilitar la evolución y el soporte de la plataforma a largo plazo.

| ID | Métrica | Criterio de Aceptación (QoS)  |	Prioridad |
|----------|----------|----------|----------|
| RNF-21 |	Tiempo Medio de Reparación (MTTR) |	El tiempo promedio para desplegar una corrección de un error crítico (bug) en producción debe ser menor a 4 horas. |	Alta |
| RNF-22 |	Cobertura de Pruebas |	El código del Core Domain debe tener una cobertura de pruebas unitarias superior al 85%. |	Media |
| RNF-23 |	Modificabilidad |	La adición de un nuevo tipo de documento debe requerir la modificación de menos de 3 componentes principales. |	Media |
| RNF-24 |	Documentación |	La documentación arquitectónica (ADR, C4 Model) debe mantenerse sincronizada al 100% con la implementación. |	Media |

## 6. Usabilidad y Accesibilidad

__Propósito:__ Democratizar el acceso a los servicios digitales.

| ID | Métrica | Criterio de Aceptación (QoS)  |	Prioridad |
|----------|----------|----------|----------|
| RNF-25 |	Adopción (Tasa de Éxito) |	El 90% de los usuarios que inicien un flujo principal (ej. compartir documento) deben completarlo sin contactar soporte. |	Alta |
| RNF-26 |	Tiempo de Tarea |	El tiempo promedio para completar la tarea principal (Autorización de Envío) debe ser menor a 30 segundos. |	Alta |
| RNF-27 |	Accesibilidad |	Las interfaz gráfica debe cumplir con las Pautas de Accesibilidad para el Contenido Web WCAG 2.1 Nivel AA. |	Media |

## 7. Eficiencia (Arquitectónica)

__Propósito:__ Cumplir con la restricción de diseño del Centralizador MinTIC.

| ID | Métrica | Criterio de Aceptación (QoS)  |	Prioridad |
|----------|----------|----------|----------|
| RNF-28 |	Ratio de Consultas |	El 95% de las consultas de ubicación deben ser resueltas por el caché local del operador (solo el 5% o menos debe ir al Centralizador MinTIC). |	Alta |
| RNF-29 |	Volumen de Datos a MinTIC |	La transferencia de datos hacia y desde el Centralizador MinTIC (Registry) debe limitarse a metadatos de ubicación/identificación (máximo 1KB por transacción). |	Crítica |
| RNF-30 |	Transferencia de Documentos |	El 0% del contenido de documentos o metadatos completos debe pasar por la infraestructura del Centralizador MinTIC. |	Crítica |

## 8. Interoperabilidad

__Propósito:__ Asegurar la comunicación fluida y la compatibilidad de datos entre múltiples operadores.

| ID | Métrica | Criterio de Aceptación (QoS)  |	Prioridad |
|----------|----------|----------|----------|
| RNF-31 |	Estándares de Comunicación |	Las APIs de comunicación entre operadores deben usar protocolos estandarizados (RESTful con JSON o gRPC con Protocol Buffers). |	Alta |
| RNF-32 |	Estandarización de Datos |	Los esquemas de metadatos (Clasificación, Identificación) y los formatos de eventos deben estar estandarizados bajo un esquema común (JSON Schema o Avro). |	Alta |
| RNF-33 |	Migración (Portabilidad) |	El proceso de migración de datos de un ciudadano entre dos operadores debe tener una tasa de éxito del 99.9% en la transferencia de documentos y metadatos. |	Alta |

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

## Líneas de Separación (Boundaries)

El diagrama utiliza dos líneas conceptuales para organizar los elementos según las mejores prácticas de C4:

1. **Automation Line** (Línea de Automatización)
   - Separa los **actores humanos** (izquierda) del **sistema automatizado** (centro)
   - Define el límite entre interacciones manuales y procesos automatizados
   - Todo lo que cruza esta línea representa una interacción usuario-sistema

2. **Integration Line** (Línea de Integración)
   - Separa el **sistema principal** (centro) de **otros sistemas externos** (derecha)
   - Define los puntos de integración e interoperabilidad
   - Todo lo que cruza esta línea representa una integración sistema-a-sistema

## Actores Principales (Izquierda - Automation Boundary)

- **Ciudadano**: Usuario final que almacena documentos personales (cédula, diplomas, certificados) y los comparte con entidades cuando lo necesita. Interactúa mediante aplicaciones web/móvil con autenticación multifactor.

## Sistema Principal (Centro)

**Sistema Operador Carpeta Ciudadana**: Plataforma de gestión documental que implementa los requisitos de interoperabilidad definidos por MinTIC. Almacena documentos certificados a perpetuidad sin límite de tamaño, gestiona transferencias P2P directas entre operadores (sin pasar por MinTIC), y permite portabilidad entre operadores en máximo 72 horas.

## Sistemas Externos (Derecha - Integration Boundary)

**1. Gobierno de Colombia**
   - **Centralizador MinTIC**: Registro minimalista que solo mantiene mapeo email → operador actual. NO almacena documentos, NO rutea información. Valida que el ciudadano no esté asociado con otro operador durante el registro. Almacenamiento estimado: 3-5 GB para todo el país (~50M ciudadanos). Responde consultas en <100ms (p95).

**2. Ecosistema de Operadores Privados**
   - **Otros Operadores**: Operadores competidores (ej: GovCarpeta, MiCarpeta) que implementan el mismo estándar de interoperabilidad. Gestionan carpetas de otros ciudadanos/entidades. Las transferencias son **P2P directas** (operador A → operador B) sin pasar por MinTIC. Soportan coordinación de portabilidad con migración completa de datos.

**3. Proveedores de Servicios Externos**
   - **Servicio de Email**: Proveedor SMTP/TLS para notificaciones a ciudadanos y entidades. También se usa para enviar documentos a entidades que no tienen operador (fallback cuando MinTIC responde "entidad sin operador").
   - **Servicios de Nube**: Usado para la persistencia de la información, por ejemplo, donde se guardan los documentos que son subidos por el usuario.

## Flujos Clave de Información

**Transferencia de Documentos:**
1. Operador A consulta a MinTIC: "¿Dónde está ciudadano X?" → MinTIC: "Operador B"
2. Operador A transfiere documentos **DIRECTAMENTE** a Operador B (sin pasar por MinTIC)
3. Operador B confirma recepción (ACK) y notifica al ciudadano

**Portabilidad entre Operadores:**
1. Ciudadano solicita cambio de Operador A → Operador B
2. Operador A exporta TODOS los documentos + metadatos + historial
3. Operador B valida integridad, confirma recepción
4. MinTIC actualiza registro: email → Operador B
5. Proceso completo en máximo 72 horas


# Extras

## Diagrama de Contenedores (C4 Level 2)

El avance del segundo diagrama C4 puede encontrarse aquí:
- https://github.com/edwaraco/carpetaCiudadana/blob/main/docs/c4_diagrams.md#c4-level-2-container-diagram

## Diagrama de Secuencia

Algunos diagramas de secuencia hechos de antemano con nuestro entendimiento pueden encontrarse aquí:
- https://github.com/edwaraco/carpetaCiudadana/blob/main/docs/c4_diagrams.md#diagramas-de-secuencia---5-escenarios

## Lenguaje Ubicuo

Primero identifiquemos el **vocabulario del dominio** que utilizan los expertos del negocio (gobierno, ciudadanos, entidades) basándonos SOLO en el documento.

Términos Clave del Dominio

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

Frases del Lenguaje Ubicuo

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
