# Propuesta de arquitectura para Nexova

**Estado:** propuesta técnica para discusión; no describe una API ya implementada ni autoriza cambios de contrato.

## 1. Contexto y objetivos

Nexova es una consultora B2B de recursos humanos, selección, soporte externalizado y formación corporativa. Sus procesos dependen de herramientas desconectadas, hojas de cálculo y trabajo manual. El equipo de Tecnología e Infraestructura tiene seis personas, por lo que la solución debe reducir duplicación y ser fácil de entender y operar por un equipo pequeño.

La propuesta establece una base para centralizar las APIs de las aplicaciones internas, manteniendo el sitio público y el backoffice como frontends independientes. La primera prioridad de negocio es Operaciones de Selección. La aplicación `uis/talent-pipeline-tracker/` ya consume una API externa mediante `NEXT_PUBLIC_API_URL`; sus contratos se describen en `uis/talent-pipeline-tracker/DOMAIN.es.md` y no se deben inferir o cambiar desde este documento.

Objetivos arquitectónicos:

- Separar responsabilidades HTTP, reglas de negocio y acceso a datos o sistemas existentes.
- Agrupar el código por los dominios reales de Nexova para poder extenderlo sin un archivo de rutas monolítico.
- Mantener una API centralizada al inicio, en línea con la guía de `services/README.md`.
- Proteger los datos personales de candidatos y dejar las decisiones de selección bajo supervisión humana.
- Distinguir las capacidades existentes de las necesidades futuras del briefing.

## 2. Patrón arquitectónico

Se propone un **monolito modular con arquitectura en capas** para el backend: un servicio FastAPI central al inicio, dividido en módulos de dominio y capas con responsabilidades claras.

Flujo de una solicitud:

```text
Frontend -> router FastAPI -> servicio de aplicación/dominio -> repositorio o integración -> fuente de datos
                   <- esquema de respuesta <- servicio <- resultado
```

El router traduce HTTP a una operación del sistema; el servicio aplica las reglas del caso de uso; el repositorio o integración encapsula el origen y destino de los datos. Los esquemas validan la forma de entrada y salida de la API. El router no contiene reglas de negocio ni consultas a sistemas externos.

### Por qué encaja con Nexova

- La guía de `services/README.md` recomienda una API FastAPI centralizada y evitar microservicios prematuros. Con un equipo tecnológico de seis personas, empezar con despliegues y contratos distribuidos aumentaría coordinación y operación antes de que exista una necesidad demostrada.
- Nexova tiene áreas distintas — selección, soporte, formación, ventas y dirección — que necesitan límites de dominio reconocibles. Los módulos permiten que cada área evolucione sin mezclar sus reglas.
- La arquitectura en capas permite conectar gradualmente las herramientas heredadas y mantener el contrato que ya consume el tracker, sin acoplar la interfaz a detalles de almacenamiento.
- Si un proceso llegara a requerir ejecución independiente por carga, disponibilidad o ciclo de vida, podría separarse posteriormente con evidencia operativa. No se propone esa separación como requisito inicial.

No se propone una arquitectura serverless ni un conjunto inicial de microservicios: el repositorio no documenta una plataforma de despliegue que las requiera y la guía de servicios recomienda centralización temprana.

## 3. Estructura propuesta del backend

El siguiente árbol es una propuesta para un servicio nuevo bajo `services/`; no afirma que exista hoy ni requiere implementarlo para aceptar este documento.

```text
services/
└── nexova-api/
    ├── README.md
    └── app/
        ├── main.py
        ├── core/
        │   ├── config.py
        │   └── dependencies.py
        ├── api/
        │   └── v1/
        │       ├── router.py
        │       └── routers/
        │           ├── records.py
        │           ├── notes.py
        │           ├── support.py
        │           ├── training.py
        │           ├── sales.py
        │           └── reports.py
        └── domains/
            ├── recruitment/
            │   ├── models.py
            │   ├── schemas.py
            │   ├── service.py
            │   └── repository.py
            ├── support/
            │   ├── models.py
            │   ├── schemas.py
            │   ├── service.py
            │   └── repository.py
            ├── training/
            │   ├── models.py
            │   ├── schemas.py
            │   ├── service.py
            │   └── repository.py
            └── sales/
                ├── models.py
                ├── schemas.py
                ├── service.py
                └── repository.py
```

### Responsabilidad de cada parte

- `main.py`: crea la aplicación FastAPI, carga la configuración y registra el router de la versión de API. No contiene endpoints de todos los dominios.
- `core/config.py`: reúne la lectura y validación de configuración del servicio desde variables de entorno. No contiene secretos ni valores específicos de una persona.
- `core/dependencies.py`: dependencias compartidas de la aplicación, por ejemplo, la obtención de servicios o repositorios. No es un depósito de reglas de negocio.
- `api/v1/router.py`: agrega los routers de cada dominio bajo el prefijo de versión acordado. Los routers concretos declaran paths, métodos, esquemas HTTP y delegan el trabajo.
- `domains/<dominio>/models.py`: conceptos y reglas propias del dominio, no objetos HTTP ni modelos de persistencia ligados a una tecnología aún no elegida.
- `domains/<dominio>/schemas.py`: esquemas de entrada y respuesta HTTP del dominio. Mantienen validación y contrato fuera de las funciones de routing.
- `domains/<dominio>/service.py`: casos de uso y reglas de negocio. Coordina repositorios, valida transiciones y aplica controles que no deben depender de FastAPI.
- `domains/<dominio>/repository.py`: límite para leer y guardar datos o comunicarse con el ATS/CRM/helpdesk existente. La implementación concreta depende de contratos y fuentes de verdad que aún deben confirmarse.
- `README.md`: objetivo, configuración, límites de datos, endpoints y forma de validar el servicio cuando se implemente, conforme a `services/README.md`.

Los módulos se separan por dominio porque los procesos, permisos y vocabulario de selección no son los mismos que los de soporte, formación o ventas. La capa HTTP se separa por responsabilidad porque un endpoint debe atender el protocolo, no implementar el proceso empresarial. No se debe añadir un módulo vacío para cada departamento por anticipado: se incorpora cuando exista un caso de uso y un contrato acordados.

## 4. Routers y endpoints propuestos

Las rutas de esta sección son una **propuesta de organización**. Salvo los paths de candidaturas y notas documentados por el tracker, no representan endpoints actuales ni contratos aprobados. Antes de implementarlas hay que acordar la fuente de verdad, autenticación, permisos, campos, paginación y respuestas de error con las áreas responsables.

### Selección: router `records`

Este es el dominio inicial. Para mantener compatibilidad con el tracker existente, se conservan los paths que su documentación consume:

| Método | Path | Uso |
| --- | --- | --- |
| `GET` | `/records` | Listar candidaturas paginadas según el contrato existente. La interfaz debe usar la metadata `total` y `limit`; confirmar el parámetro de continuación/página con el proveedor de API antes de integrarlo. |
| `GET` | `/records/{id}` | Obtener el detalle de una candidatura. |
| `POST` | `/records` | Crear una candidatura con los campos que exige el contrato actual. |
| `PUT` | `/records/{id}` | Actualizar los campos editables documentados. |
| `PATCH` | `/records/{id}` | Actualizar estado o etapa según el contrato actual; estado y etapa son independientes. |

El path de notas pertenece al mismo contexto de selección, pero puede exponerse mediante un router propio para mantener responsabilidades pequeñas:

| Método | Path | Uso |
| --- | --- | --- |
| `GET` | `/records/{id}/notes` | Listar notas y metadata de total según el contrato actual. |
| `POST` | `/records/{id}/notes` | Añadir contenido de nota no vacío. |
| `DELETE` | `/records/{id}/notes/{note_id}` | Eliminar una nota, si coincide con la operación documentada por la API existente. |

No agregar a la candidatura campos de cliente, vacante, consultor, fuente, skills, puntuación de IA, salario o contenido de notas hasta que un contrato de API aprobado los defina. Los valores actuales de `status` y `stage`, los campos obligatorios y las restricciones de privacidad se mantienen según `DOMAIN.es.md`.

### Soporte, formación, ventas y dirección: extensiones futuras

Estos routers representan necesidades del briefing, no funcionalidades existentes. Se añadirían solo tras definir contratos y acceso a sus sistemas de origen:

| Router | Ejemplos de paths por acordar | Motivo de negocio |
| --- | --- | --- |
| `support` | `/support/tickets`, `/support/tickets/{id}` | Visibilidad del backlog y del SLA de 24 horas frente a la resolución media actual de 48 horas. |
| `training` | `/training/programs`, `/training/enrollments` | Hacer visible el catálogo y reducir la gestión manual de inscripciones. |
| `sales` | `/sales/prospects`, `/sales/opportunities` | Mejorar seguimiento y visibilidad del pipeline que hoy depende del uso inconsistente del CRM. |
| `reports` | `/reports/executive` | Consolidar indicadores para reducir informes ejecutivos preparados manualmente. |

Los ejemplos no fijan campos, operaciones de escritura, identificadores ni contratos de integración. En particular, no se debe asumir que el helpdesk, HubSpot, los datos de formación o los sistemas de métricas ya ofrecen APIs utilizables por este servicio.

## 5. Convenciones de FastAPI aplicadas

La organización propuesta sigue el patrón de **aplicaciones grandes con múltiples archivos** documentado por FastAPI: routers declarados con `APIRouter`, incluidos en un router de nivel superior y registrados desde la aplicación principal. La separación evita concentrar todos los endpoints en `main.py` y permite mantener el mismo servicio desplegable.

Origen explícito de estas convenciones: documentación oficial de FastAPI, [Bigger Applications - Multiple Files](https://fastapi.tiangolo.com/tutorial/bigger-applications/). El árbol de este documento adapta ese patrón a los dominios de Nexova; no es una estructura obligatoria ni una plantilla generada automáticamente por FastAPI.

Convenciones que orientan la propuesta:

- Un archivo/router por grupo coherente de endpoints, en vez de un archivo con todos los dominios.
- `APIRouter` para agrupar endpoints y registrar sus rutas desde el router principal.
- `main.py` como punto de creación y composición de la aplicación, no como capa de negocio.
- Esquemas Pydantic para validar y describir entradas y salidas HTTP, manteniéndolos diferenciados de las reglas del dominio.
- Dependencias de FastAPI para proveer recursos compartidos a los routers sin construirlos en cada endpoint.
- Configuración externa al código de aplicación, leída por un módulo central de configuración.

La propuesta usa únicamente convenciones vinculadas a Python y FastAPI tratadas en el alcance del curso. No prescribe un ORM, una base de datos, una cola, un proveedor cloud ni nuevas librerías. La tecnología de persistencia y las dependencias adicionales se decidirán solo cuando el curso, el contrato de datos y la operación real las requieran.

## 6. Frontend, backend y monorepo

### Organización en el monorepo

La recomendación es mantener frontend y backend en este monorepo, en proyectos separados por responsabilidad:

- `uis/website/`: web corporativa pública, con página de entrada `/` y marca y contenido alineados con el briefing de Nexova.
- `uis/backoffice/`: aplicación interna, con su propio layout separado del sitio público y vista de entrada `/`.
- `uis/talent-pipeline-tracker/`: aplicación existente; permanece en su ruta actual y conserva su contrato mientras no se apruebe una migración.
- `services/nexova-api/`: ubicación propuesta para la API centralizada, si se implementa.

Esta separación permite que cada interfaz tenga su navegación y presentación sin duplicar la lógica de negocio en el navegador. El monorepo facilita revisar cambios coordinados entre el contrato de API y los consumidores en un mismo cambio. No se recomienda crear un segundo árbol de apps ni mover la aplicación existente para ajustarla a esta propuesta.

Separar el código en repositorios distintos no es necesario al inicio: aumentaría el trabajo para sincronizar contratos y cambios coordinados. Se podría reconsiderar multirepo si aparecen equipos, permisos, ciclos de publicación o necesidades de aislamiento independientes, ninguno de los cuales está establecido aquí.

### Comunicación y variables de entorno

Los frontends se comunicarían con FastAPI mediante HTTP y JSON usando la URL de API configurada por entorno. La dirección del backend no se fija en el código fuente. En el tracker existente, `NEXT_PUBLIC_API_URL` es la variable indicada para apuntar a la API; al ser pública en el frontend, no debe contener secretos. La configuración privada del backend se mantiene en su entorno de ejecución y nunca se publica en el bundle del navegador ni se versiona en el repositorio.

Cada entorno (por ejemplo, local y producción) necesita sus propios valores de configuración. Los archivos de ejemplo solo pueden contener nombres y valores ficticios; credenciales y datos reales se suministran fuera del control de versiones. La forma concreta de inyectarlos depende del entorno de ejecución, todavía no especificado en este proyecto.

### CORS

Cuando frontend y API tengan orígenes distintos, el backend debe permitir explícitamente los orígenes de los frontends autorizados para cada entorno. No se debe habilitar acceso indiscriminado desde cualquier origen, especialmente junto con credenciales. CORS es una política del navegador, no un sustituto de autenticación ni autorización. La lista de orígenes reales se configurará cuando se conozcan los dominios de despliegue; no se inventan aquí.

## 7. Seguridad, privacidad y límites de IA

- Email, teléfono y CV son datos personales o confidenciales: limitar acceso a usuarios internos autorizados, minimizar respuestas y no escribir sus valores en logs.
- Antes de exponer la API en producción, definir autenticación, autorización por rol y permisos para operaciones de lectura, modificación y notas. El briefing no define todavía el proveedor ni el mecanismo, así que la propuesta no inventa uno.
- Un portal de candidatos futuro debe limitar cada sesión a los datos del propio titular; no reutilizar el listado interno como endpoint público.
- Los CV contienen información sensible. Los sistemas de puntuación, matching y RAG son necesidades futuras del briefing, no parte de esta API inicial ni hechos ya implementados. Cualquier futura recomendación de IA debe ser revisable por un consultor y no sustituir la decisión humana de selección.
- No se debe exponer una API de escritura de soporte, formación o ventas hasta definir permisos, validación, trazabilidad y la fuente de verdad correspondiente.

## 8. Riesgos de no respetar la estructura

1. **Reglas de negocio dentro de routers o `main.py`:** el mismo proceso puede terminar implementado de manera distinta por cada endpoint o frontend. En selección eso puede provocar transiciones de estado inconsistentes y errores en la vista del proceso; también vuelve difícil probar o cambiar una regla sin afectar a rutas no relacionadas.
2. **Contratos y modelos mezclados entre dominios:** los campos hipotéticos de ventas, soporte o matching pueden filtrarse al contrato de candidaturas. Esto rompería la compatibilidad con el tracker, que espera el contrato documentado, y podría presentar datos de IA como hechos aunque el backend no los suministre.
3. **Una API o microservicio separado por departamento desde el inicio:** seis personas tendrían que coordinar despliegues, configuración, acceso y contratos entre varios servicios antes de que exista evidencia de escalado. El resultado probable es más puntos de fallo y duplicación, no mayor claridad.
4. **CORS abierto o configuración/secretos compartidos con el frontend:** un origen no autorizado podría intentar usar recursos en el navegador, mientras que un secreto incluido en el cliente sería visible para sus usuarios. CORS no arregla una falta de control de acceso y una URL pública no debe transportar credenciales.
5. **Exponer el tracker interno como portal público:** datos personales de candidatos quedarían accesibles a usuarios no autorizados. La separación de interfaces y los permisos por titular deben ser requisitos explícitos antes de cualquier portal externo.

## 9. Decisiones pendientes antes de implementar

- Confirmar qué sistema es fuente de verdad para candidaturas y si el servicio propuesto reemplazaría, envolvería o consumiría la API externa actual.
- Obtener la especificación completa de paginación y errores de `/records`, además del contrato ya documentado por el tracker.
- Definir autenticación, roles, permisos, retención y auditoría de datos personales.
- Acordar persistencia e integración con el ATS, CRM, helpdesk y sistemas de formación; este documento no asume una base de datos ni APIs disponibles.
- Definir dominios de despliegue para frontend y backend, configuración por entorno y orígenes permitidos por CORS.
- Priorizar el primer caso de uso más allá del seguimiento actual de candidaturas antes de crear routers o campos para otros dominios.

## Referencias del repositorio

- [Briefing de Nexova](../CONTEXT.es.md)
- [Guía del monorepo](../README.md)
- [Guía de servicios](../services/README.md)
- [Guía de interfaces](../uis/README.md)
- [Contrato y límites del tracker](../uis/talent-pipeline-tracker/DOMAIN.es.md)
- [FastAPI: Bigger Applications - Multiple Files](https://fastapi.tiangolo.com/tutorial/bigger-applications/)