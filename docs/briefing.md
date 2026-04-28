# BRIEFING DE PROYECTO

## Sistema de Gestión Académica para Instituciones Educativas

---

## 1. RESUMEN EJECUTIVO

| Aspecto                 | Descripción                                                        |
| ----------------------- | ------------------------------------------------------------------ |
| **Nombre del Proyecto** | Sistema de Gestión Académica (nombre temporal)                     |
| **Tipo**                | Plataforma Web                                                     |
| **Público Objetivo**    | Instituciones educativas rurales y urbanas (primaria y secundaria) |
| **Enfoque Principal**   | Digitalización y centralización de la gestión de calificaciones    |
| **Ubicación Piloto**    | Popayán, Colombia                                                  |

**Propuesta de Valor:** Plataforma intuitiva y moderna que reemplaza sistemas anticuados, permitiendo a colegios gestionar notas, cursos y reportes académicos de manera centralizada y eficiente.

---

## 2. OBJETIVOS DEL PROYECTO

### Objetivo General

Desarrollar una aplicación web integral para la gestión de notas de instituciones educativas (primaria y secundaria), centralizando la información académica en una única plataforma digital.

### Objetivos Específicos

- Optimizar las operaciones de calificación de estudiantes
- Centralizar la información académica
- Facilitar el seguimiento académico por parte de docentes y administradores
- Generar reportes para apoyar la toma de decisiones académicas
- Modernizar la gestión educativa en zonas rurales

---

## 3. ALCANCE DEL PROYECTO (Módulos)

### Módulos Confirmados

| #   | Módulo                           | Descripción                                                                              | Prioridad |
| --- | -------------------------------- | ---------------------------------------------------------------------------------------- | --------- |
| 1   | **Autenticación y Seguridad**    | Login con Email + Contraseña, JWT stateless, 2FA opcional, recuperación via email segura | Alta      |
| 2   | **Usuarios**                     | CRUD de usuarios por sede (profesores, coordinadores, secretaria, admin sede)            | Alta      |
| 3   | **Roles y Permisos**             | Gestión de roles con permisos granulares (Ver/Crear/Editar/Eliminar) por sede            | Alta      |
| 4   | **Sedes**                        | Creación de sedes (solo Super Admin). Asignación de admin sede. Diferenciación de datos  | Media     |
| 5   | **Cursos/Grupos**                | Gestión de grados y grupos por sede, asignación de director y capacidad                  | Alta      |
| 6   | **Importación de Estudiantes**   | Carga masiva via Excel (nombre, ID, curso) por sede                                      | Alta      |
| 7   | **Tipos de Evaluación**          | Configuración de métodos de evaluación por sede                                          | Media     |
| 8   | **Logros**                       | Creación de logros por asignatura y tipo de evaluación, con escalas por sede             | Alta      |
| 9   | **Asignaturas**                  | Gestión de materias por sede, asignación de estudiantes y registro de notas              | Crítica   |
| 10  | **Reportes**                     | Generación y descarga de boletines académicos (restringido a datos de la sede)           | Alta      |
| 11  | **Escalas**                      | Configuración de escalas de calificación por sede (identificador + rango de notas)       | Alta      |
| 12  | **Periodos Académicos**          | Gestión de periodos por nivel educativo y sede (bimestral, trimestral, semestral)        | Alta      |
| 13  | **Asignaturas (Administrativo)** | Gestión de asignaturas a nivel administrativo por sede                                   | Media     |

---

## 4. REQUERIMIENTOS FUNCIONALES POR MÓDULO

### Módulo 1: Autenticación y Seguridad

#### Descripción General

Sistema robusto de autenticación basado en **JWT (JSON Web Tokens)** para manejo de sesiones sin estado. Toda la información del usuario se encapsula en un token seguro, eliminando necesidad de sesiones en servidor.

#### Flujo de Autenticación con JWT

```
1. Usuario ingresa Email + Contraseña
2. Servidor valida credenciales contra base de datos
3. Si es válido → Genera JWT firmado con incluye:
   - user_id, email, role, permissions, exp_time
4. Cliente recibe JWT y lo almacena (localStorage/sessionStorage)
5. En cada request posterior → Envía JWT en header (Authorization: Bearer xxxx)
6. Servidor valida firma y expiración del JWT
7. Si válido → Procesa solicitud; Si inválido → Retorna 401 Unauthorized
8. LOGOUT → Cliente elimina JWT localmente (sin requerimiento servidor)
```

#### Seguridad Recomendada

- **Contraseña:** Hash con bcrypt (al menos 10 rounds)
- **Token JWT:** Firmado con RS256 (RSA + SHA-256) o HS256
- **Expiración:** 15-30 minutos de inactividad
- **Refresh Token:** Token de larga duración para renovar sesiones sin re-login
- **Rate Limiting:** Máximo 5 intentos fallidos en 15 minutos
- **HTTPS:** Todas las comunicaciones encriptadas (TLS 1.3+)
- **CORS:** Restringido a dominios autorizados
- **Headers de Seguridad:** X-Frame-Options, X-Content-Type-Options, Strict-Transport-Security

---

#### Funcionalidades Clave del Módulo de Autenticación

| Funcionalidad                       | Detalle                                                            |
| ----------------------------------- | ------------------------------------------------------------------ |
| **Inicio de Sesión**                | Email (o nombre de usuario único) + Contraseña                     |
| **Validación de Credenciales**      | Comparación de hash sin guardar contraseña en texto plano          |
| **Generación JWT**                  | Token con payload firmado + expira en 15-30 min                    |
| **Refresh Token**                   | Token independiente para renovar sesión (válido 7 días)            |
| **Autenticación Multifactor (2FA)** | Código OTP opcional enviado por email para roles Admin/Coordinador |
| **Recuperación de Contraseña**      | Proceso seguro de 3 pasos                                          |

---

#### Recuperación de Contraseña (Detallado)

**Paso 1: Solicitud de Recuperación**

- Usuario ingresa email registrado
- Sistema verifica si existe cuenta
- Genera token temporal (UUID) válido 20 minutos
- Almacena token con hash y expiration en DB

**Paso 2: Email de Recuperación**

- Envía email con link único contiene token + código numérico 6 dígitos
- Formato: `https://plataforma.edu/reset?token=xxxxx&code=123456`
- Email incluye: token, código, instrucciones, aviso de seguridad

**Paso 3: Validación y Reseteo**

- Usuario hace clic en link o ingresa token + código manualmente
- Sistema valida: token existe, no expirado, código coincide
- Si válido → Muestra formulario de nueva contraseña
- Usuario ingresa contraseña nueva + confirmación
- Requisitos: Mínimo 10 caracteres, mayúscula, número, carácter especial
- Después de reset exitoso → Token se invalida, usuario puede hacer login con nueva contraseña

---

### Módulo 2: Usuarios

**Campos del Usuario:**

- Nombre completo
- Cédula
- Correo electrónico
- Nombre de usuario único
- Contraseña (hasheada con bcrypt)
- Rol (único por usuario: Super Admin, Admin de Sede, Coordinador Académico, Profesor, Secretaría de Sede)
- Sede (obligatoria para todos excepto Super Admin)
- Asignaturas (si el rol es Profesor)
- Grupos (si el rol es Profesor)
- Estado (activo/inactivo)
- Fecha de creación

**Regla de Negocio:**

- Un usuario solo puede tener **un rol** (no múltiples roles simultáneamente)
- **Super Admin:** Crea instituciones, asigna admin sede, no está asociado a sede específica
- **Admin de Sede:** Solo ve y gestiona datos de su sede asignada
- **Coordinador Académico:** Gestión académica restringida a su sede
- **Profesor:** Solo ve/edita notas de sus asignaturas y grupos
- **Secretaría de Sede:** Solo administra datos de su sede (importación de estudiantes, cursos)

**Vista de Tabla:** Nombre Completo | Email | Rol | Sede | Estado

---

### Módulo 3: Roles

**Campos del Rol:**

- Nombre del rol
- Permisos por módulo (Ver, Crear, Editar, Eliminar) o permisos personalizados

**Vista de Tabla:** Nombre del rol | Estado

---

### Módulo 4: Sedes

**Descripción:** Las sedes son la unidad base de segregación de datos. Cada institución puede tener múltiples sedes. Solo Super Admin puede crear y asignar sedes a un admin de sede. Esto es una medida de monetización: si el cliente quiere gestionar más sedes, debe pagar una suscripción adicional.

**Campos:**

- Nombre de la sede
- Dirección
- Código DANE (obligatorio en Colombia para reportes oficiales)
- Zona (Rural/Urbana/Centro poblado)
- Calendario académico (A/B)
- Admin de Sede (Usuario con rol Admin de Sede)
- Teléfono
- Email institucional
- Estado (activa/inactiva)
- Número máximo de sedes permitidas en el plan

**Restricciones:**

- Solo **Super Admin** puede crear sedes
- Solo **Admin de Sede** asignado puede gestionar esa sede
- Los demás usuarios (Coordinador, Profesor, Secretaría) solo ven datos de su sede asignada
- Las sedes no pueden ser eliminadas, solo inactivadas

**Vista de Tabla:** Nombre Sede | Código DANE | Zona | Admin de Sede | Estado

---

### Módulo 5: Grupos (Administrativo)

**Campos:**

- Nombre del curso (ej: 6°A)
- Nivel educativo (Primaria, Secundaria, Media) (Valor agregado)
- Sede (Relación con Módulo 4)
- Año académico (ej: 2025)
- Capacidad
- Asignaturas
- Director de grupo (Relación con usuario Docente) (Valor agregado)

**Funcionalidades Clave:**

- Crear curso
- Asignar estudiantes a curso
- Promover estudiantes (año siguiente)
- Historial académico por estudiante

**Vista de Tabla:** Nombre | Nivel | Sede | Capacidad | Director | Estado

---

### Módulo 6: Importación de Estudiantes

**Flujo:**
Seleccionar sede
Importar archivo Excel con columnas: Nombre completo, Identificación, Grupo, Discapacidad

**Especificaciones Técnicas del Excel:**

- El curso debe existir previamente en el sistema (texto exacto o seleccionar ID).
- Formato del ID: Texto (para preservar ceros a la izquierda y caracteres alfanuméricos si los hay).
- Codificación: UTF-8 obligatorio (soporte para tildes y eñes).
- Validación de duplicados: El ID debe ser único en el sistema. Si el estudiante ya existe en la misma sede, se actualizarán sus datos; si se intenta ingresar en una sede diferente o hay un conflicto grave, se debe mostrar un error de validación e ignorar la fila infractora.

---

### Módulo 7: Tipos de Evaluación

**Campos:**

- Nombre del tipo de evaluación (Actitudinal, Procedimental, Conceptual/Cognitivo)
- Porcentaje (porcentaje que representa el tipo de nota)

**Vista de Tabla:** Nombre | Estado

**Regla de negocios:** Al principio estarán creados por defecto y asociados a la institución 3 tipos de evaluación: Actitudinal, Procedimental, Conceptual/Cognitivo. Esto podrá ser editado por los administrativos. Cada tipo de evaluación puede tener una o muchas notas asociadas por cada estudiante. El porcentaje no debe exceder el 100%, por defecto se calcula dividiendo 1/ número de tipos de evaluación de la institución. la institución define cómo se dividen esos porcentajes por lo cual se debe permitir configurar los porcentajes de los tipos de evaluación.

---

### Módulo 8: Logros

**Campos de Creación:**

- Nombre del logro
- Descripción
- Asignatura (Está relacionado a una Asignatura, los logros se instancian por asignatura)
- Docente a quien pertenece este logro (Está relacionado a un usuario)
- Escala
- Logro especial

**Regla de Negocio:** Al crear un logro, se debe replicar automáticamente para todas las escalas configuradas (mostrando identificador/palabra representativa).

Modelo lógico: Un LOGRO_TEMPLATE (maestro) puede aplicarse. Una vez asociado, existe un `LOGRO_ASIGNATURA` (instancia por asignatura) que internamente contiene un `LOGRO_ESCALA` (instancia replicada automáticamente para cada escala configurada).

**Vista de Tabla:** Nombre | Descripción | Asignatura | Usuario | Especial? | Estado

---

### Módulo 9: Gestión de notas (Core del Sistema - Docente)

**Campos:**

- Asignatura (Relación con la asignatura módulo 13)
- Grupos (Relación formal con varias entidades Grupo )
- Docente (Relación con Usuario - UUID)
- Periodos Académico (Relación formal - UUID)
- Sede
- Intensidad Horaria
- Estado (Activa/Inactiva)

#### Vista de Asignaturas

**Tabla:** Nombre | Grupo | Docente | Intensidad Horaria | Estado

#### Vista de Estudiantes por Asignatura

**Tabla:** Nombre estudiante | Promedio por tipo de evaluación | Nota Definitiva| Especial?

#### Funcionalidades Clave:

| Funcionalidad     | Descripción                                                                                                                                                                                                                                                                                                                                                                                                           |
| ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Asignar Notas     | Seleccionar estudiante → ver tipos de evaluación → ingresar notas                                                                                                                                                                                                                                                                                                                                                     |
| Asignar Faltas    | Casilla para registrar número de faltas                                                                                                                                                                                                                                                                                                                                                                               |
| Visualizar logros | Visualizar los logros en cada tipo de evaluación por estudiante                                                                                                                                                                                                                                                                                                                                                       |
| Cálculo de Notas  | Si un tipo de evaluación (ej. Procedimental) tiene 0 notas registradas para un estudiante, se contará temporalmente como pendiente (o se excluye del ponderado parcial), pero para la Definitiva del Periodo se tomará como 0 (cero) si no es subsanado. La Definitiva se calcula usando la ponderación de tipos de evaluación: _Definitiva = (Prom_Actitudinal × % + Prom_Procedimental × % + Prom_Conceptual × %)_. |

---

### Módulo 10: Reportes

**Nota:** La descripción original parece incompleta. Se asume:

- Generación de boletines individuales
- Reportes por curso/sede
- Exportación a PDF/Excel
  **Reglas de Negocio:** Se puede observar las faltas, el promedio por periodo y los logros que alcanzó para cada materia además de su escala de la asignatura que es reflejada por la columna desempeñó, un promedio total y el puesto que ocupo, algo a tener en cuenta que plataformas como Sigia no tiene en cuenta es que el puesto se calcula por promedio de notas, y lo ideal seria que tambien tenga en cuenta si el estudiante perdió materias para así dar un puesto real, sobretodo en los primeros puestos que es donde se hace el reconocimiento de buen estudiante.

---

### Módulo 11: Escalas

**Campos:**

- Identificador (ej: "Basico", "Avanzado", "Superior")
- Nota mínima
- Nota máxima
- Indicador inicial: "Pocas veces"
- Sedes (Relación)

**Vista de Tabla:** Identificador | Escala (min-max) | Estado

---

### Módulo 12: Periodos Académicos

**Descripción:** Cada institución educativa puede configurar cómo organizar su año académico. Este módulo permite que primaria tenga periodos bimestrales (5 períodos), secundaria tenga trimestres (3 períodos) o media tenga semestres (2 períodos).

**Campos de Configuración:**

- Nombre Periodo (Periodo 1, Periodo 2)
- Sede
- Inicio
- Final

**Funcionalidades Clave:**
| Funcionalidad | Descripción |
|--------------|----------|
| Configuración por Nivel | Admins pueden definir diferentes periodos para primaria y secundaria |
| Generación Automática | Al iniciar año, el sistema crea automáticamente todos los periodos |
| Período Activo | El sistema identifica cuál período está activo para registro de notas |
| Boletines por Periodo | Genera reportes parciales por periodo y acumulado al final |

**Vista de Tabla:** Nivel | Tipo de Periodo | Cantidad | Estado

---

### Módulo 13: Asignaturas (Administrativo)

**Campos:**

- Nombre de la asignatura
- Sede a la que pertenece la asignatura (Con el fin de relacionar los estudiantes de esa sede a esta asignatura de forma automática)
- Estado (activa/inactiva)

**Vista de Tabla:** Nombre Curso | Estado

---

## 5. USUARIOS Y ROLES (Propuesta)

| Rol                       | Descripción                                                 | Permisos Sugeridos                                                           | Alcance     |
| ------------------------- | ----------------------------------------------------------- | ---------------------------------------------------------------------------- | ----------- |
| **Super Admin**           | Gestiona el sistema globalmente (ustedes, los propietarios) | Crear instituciones, asignar sedes, crear admin de sede, auditoría           | Global      |
| **Admin de Sede**         | Control total de una sede específica                        | Todos los módulos pero solo de su sede, crear usuarios, reportes             | Por Sede    |
| **Coordinador Académico** | Gestión académica y configuración de una sede               | Asignaturas, Logros, Escalas, Tipos Evaluación, Periodos, Reportes (su sede) | Por Sede    |
| **Profesor**              | Registro de notas de sus propias asignaturas                | Solo sus asignaturas (notas, logros, estudiantes), reportes limitados        | Asignaturas |
| **Secretaría de Sede**    | Administración de datos académicos de la sede               | Importación de estudiantes, Cursos/Grupos, Usuarios (su sede)                | Por Sede    |

**Notas Importantes:**

- Cada usuario tiene **exactamente un rol** (no múltiples roles)
- Los permisos se heredan de la sede (excepto Super Admin)
- Un usuario solo puede crear/ver/editar datos de su sede asignada
- Super Admin no está asignado a sede específica y solo realiza provisioning

---

## 6. FLUJO DE DATOS PRINCIPAL

```
SUPER ADMIN (PROVISIONING)
└── Crear Institución → Crear Sede → Asignar Admin de Sede

ADMIN DE SEDE (CONFIGURACIÓN INICIAL)
└── Crear Roles → Crear Usuarios (Coordinador, Profesor, Secretaría)

CONFIGURACIÓN ACADÉMICA (Admin de Sede + Coordinador Académico)
├── Crear Escalas (por sede)
├── Crear Tipos de Evaluación (por sede)
└── Configurar Periodos por Nivel y Sede (Bimestral/Trimestral/Semestral)

CARGA DE DATOS (Secretaría de Sede)
├── Crear Cursos/Grupos (por sede)
└── Importar Estudiantes (Excel) a sus respectivos Cursos

INICIO DE AÑO
└── Sistema genera automáticamente periodos según configuración (por sede)

OPERACIÓN DIARIA (Profesor + Coordinador)
└── Crear Asignaturas → Asignar Docentes/Cursos → Seleccionar Período Activo → Registrar Notas/Faltas

REPORTES (Admin Sede + Coordinador + Profesor [limitado])
└── Generar Boletines por Período + Boletín Acumulado (datos de su sede)

CIERRE DE AÑO ACADÉMICO
├── Validar que todos los periodos estén cerrados
├── Calcular notas definitivas anuales (por sede)
├── Determinar estudiantes promovidos/no promovidos
├── Generar actas de cierre
├── Archivar año académico (solo lectura, por sede)
└── Crear nuevo año académico (copiar configuración de sede)

RESTRICCIÓN DE ACCESO POR SEDE
├── Cada usuario solo ve/edita datos de su sede asignada
├── Super Admin: acceso global (solo provisioning)
├── Admin Sede: acceso completo a su sede
├── Coordinador: acceso académico a su sede
├── Profesor: acceso solo a sus asignaturas/grupos (dentro de su sede)
└── Secretaría: acceso administrativo a su sede
```

---

## 7. PREGUNTAS CLAVE PARA DEFINIR (Action Items)

| #   | Pregunta                                                                                  | Impacto                                                  | Responsable         |
| --- | ----------------------------------------------------------------------------------------- | -------------------------------------------------------- | ------------------- |
| 1   | ¿Activar 2FA (Two-Factor Authentication) para todos los roles o solo admin/coordinadores? | Alto - Afecta UX y seguridad                             | Cliente/Seguridad   |
| 2   | ¿Estructura de Periodos confirmada para cada nivel educativo?                             | Alto - Determina cómo se organizan notas y reportes      | Cliente/Stakeholder |
| 3   | ¿Cuál es el **formato exacto del Excel** de importación?                                  | Alto - Bloquea desarrollo del módulo 5                   | Cliente             |
| 4   | ¿Qué **tipos de reportes específicos** se requieren en el módulo 9?                       | Medio - Define alcance del módulo                        | Cliente             |
| 5   | ¿Se requiere **portal para estudiantes/padres** o solo administrativo?                    | Alto - Puede duplicar alcance                            | Cliente             |
| 6   | ¿Hay requisitos de **integración** con otros sistemas (SIES, etc.)?                       | Medio - Afecta arquitectura                              | Cliente/Técnico     |
| 7   | ¿Cuál es la **escala de calificación estándar** (0-5, 0-100, etc.)?                       | Medio - Configuración inicial                            | Cliente             |
| 8   | ¿Exigencias de conformidad (GDPR, normativa colombiana de datos)?                         | Crítico - Afecta política de privacidad y almacenamiento | Legal/Técnico       |

Respuestas:

1. Sistema robusto de autenticación basado en **JWT (JSON Web Tokens)** para manejo de sesiones sin estado. Toda la información del usuario se encapsula en un token seguro, eliminando necesidad de sesiones en servidor.
2. Periodos académicos configurable por sedes de cada institución educativa, permitiendo que primaria tenga periodos bimestrales (5 períodos), secundaria tenga trimestres (3 períodos) o media tenga semestres (2 períodos).

```
PERIODO ACADÉMICO
├── Nombre (ej: "Primer Bimestre 2025")
├── Fecha inicio
├── Fecha fin
├── Sede (obligatorio)
├── Nivel educativo (obligatorio)
└── Estado (activo/inactivo)
```

_Nota:_ El "Nivel educativo" es obligatorio para permitir que una misma sede configure diferentes tipos de periodo según el grupo educativo (ej: Primaria = 5 bimestres, Secundaria = 3 trimestres). Esto facilita reportes separados y evita mezclar calificaciones.

3. Nombre completo, Identificación, Curso, no se si de pronto otra columna que sea condición especial Si/No

4. Principalmente los boletines académicos, los demas los podamos sacar a demanda con la información que se agregó en el módulo 9
5. Solo administrativo, no se requiere portal para estudiantes/padres en esta fase inicial
6. No se requieren integraciones externas en esta fase inicial.
7. Desde la implementación del Sistema Educativo Nacional de Calificación (establecido en el Decreto 1290 de 2009 y normas posteriores), la escala 0-5 es el estándar oficial para educación preescolar, básica y media.
8. Por el momento no aplica, se asume que no hay usuarios europeos y se almacenará la menor cantidad de datos personales posible, siguiendo buenas prácticas de seguridad y privacidad.

---

## 8. RIESGOS IDENTIFICADOS

| Riesgo                                           | Probabilidad | Impacto     | Mitigación                                                                                                                                          |
| ------------------------------------------------ | ------------ | ----------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| Falta de claridad en requerimientos de reportes  | Alta         | Alto        | Definir especificación completa: formatos, cálculos, datos incluidos antes de desarrollo                                                            |
| **Implementación insegura de autenticación JWT** | **Alta**     | **Crítico** | **Definir política de almacenamiento de JWT (localStorage vs sessionStorage), rotación de refresh tokens, revocación de tokens, expiración segura** |
| **Fuga de datos entre sedes**                    | **Alta**     | **Crítico** | **Implementar verificación de autorización por sede en TODOS los endpoints. Auditoría de accesos. Tests de seguridad específicos por rol**          |
| Dependencia de Excel para importación            | Media        | Medio       | Validar formato exacto y crear plantilla estándar; documentar reglas de validación                                                                  |
| Implementación correcta de Periodos Híbridos     | Alta         | Alto        | Validar que el sistema permita diferentes tipos de periodo por nivel educativo (primaria bimestral, secundaria trimestral, media semestral)         |
| Resistencia al cambio en zonas rurales           | Media        | Alto        | Plan de capacitación y soporte                                                                                                                      |
| Cálculos académicos no especificados             | Alta         | Crítico     | Documentar fórmulas: nota definitiva, promedios, ponderaciones, mínimos aprobatorios, recuperativas                                                 |
| Requisitos técnicos ausentes                     | Alta         | Alto        | Definir stack tecnológico, requisitos de seguridad (2FA, encriptación), performance y escalabilidad                                                 |
| Datos de Sedes incompletos                       | Media        | Medio       | Expandir campos: código de sede, teléfono, contacto principal, capacidad, clasificación (rural/urbana)                                              |
| Volumen de datos no estimado                     | Media        | Medio       | Definir: número de colegios piloto, estudiantes/docentes por colegio, proyección de crecimiento                                                     |
| Criterios de aceptación no definidos             | Media        | Alto        | Crear definición de "terminado" para cada módulo; especificar user stories con criterios claros                                                     |
| Matriz RACI imprecisa                            | Media        | Medio       | Documentar responsables finales: quién decide, ejecuta, revisa, aprueba en cada decisión                                                            |
| Formato exacto de Excel no especificado          | Alta         | Alto        | Crear plantilla Excel con validaciones; documentar reglas de duplicados, campos obligatorios                                                        |
| Escalas de calificación no definidas             | Media        | Alto        | Proponer escala estándar alineada con normativa colombiana; permitir personalización por colegio                                                    |

---

## 9. PRÓXIMOS PASOS SUGERIDOS

### FASE 0: VALIDACIÓN CRÍTICA (Semana 1)

1. **Reunión de Clarificación con Cliente** - Confirmar:
   - Especificación exacta de cálculos académicos (fórmulas, ponderaciones) checks todas seran un promedio que es dividir entre el numero de notas que tiene cada tipo de evaluación, el mínimo aprobatorio y reglas de recuperativas. check
   - Especificación de seguridad: ¿2FA obligatorio? ¿Política de expiración JWT? ¿Requisitos de contraseña? check
   - Formato exacto del Excel de importación (plantilla + validaciones) check
   - Requisitos detallados de reportes (tipos, formatos, datos incluidos) check
   - Escalas de calificación estándar propuesta check
   - Fechas específicas para cada tipo de periodo por nivel educativo check, cada institución educativa puede configurar cómo organizar su año académico. Este módulo permite que primaria tenga periodos bimestrales (5 períodos), secundaria tenga trimestres (3 períodos) o media tenga semestres (2 períodos).

   - Conformidad legal: ¿GDPR? ¿Ley de protección de datos personal colombiana?

2. **Corrección del Briefing** - Incorporar respuestas a puntos anteriores
3. **Estimación de Volumen** - Definir número de colegios, usuarios, estudiantes esperados

### FASE 1: DISEÑO TÉCNICO (Semana 2)

4. **Documento Técnico** - Especificar:
   - Stack tecnológico propuesto (Frontend, Backend, Base de datos): React front, bat .net core backend, postgresql base de datos
     - Justificación de elección (ej: JWT para autenticación stateless, React para UI dinámica)
   - Requisitos de seguridad (autenticación, autorización, encriptación): check. se usara JWT para autenticación stateless, con refresh tokens para renovación de sesión. 2FA opcional para roles críticos. Contraseñas hasheadas con bcrypt. Comunicación encriptada con TLS. CORS restringido a dominios autorizados. Headers de seguridad implementados.
     - Políticas de almacenamiento de tokens, rotación y revocación
   - Requisitos de performance y escalabilidad: check. se desplegara en AWS con instancias spot y contenedores con Fargate y autoescalado por demanda. Se implementará caching para reportes frecuentes y consultas de asignaturas. La arquitectura será modular para permitir escalabilidad horizontal.
   - Plan de backup y disaster recovery: check. Las bases de datos se creara en AWS RDS con snapshots automáticos diarios y retención de 7 días. Se implementará replicación en otra región para alta disponibilidad. la base de datos de desarrollo estara publica, pero la de producción estará en una VPC privada sin acceso público. Se realizarán pruebas de restauración trimestrales para asegurar la integridad de los backups.

### FASE 2: PLANIFICACIÓN DETALLADA (Semana 2-3)

7. **User Stories** - Crear al menos 5 por módulo crítico con criterios de aceptación
8. **Cronograma Detallado** - Timeline con hitos, duraciones, dependencias
9. **Wireframes/Mockups** - Pantallas críticas (login, calificaciones, reportes)
10. **Diagrama de Base de Datos** - Schema inicial con relaciones

### FASE 3: RECURSOS (Semana 3)

11. **Asignación de Equipo** - Roles y responsabilidades
12. **Plan de Capacitación** - Para usuarios finales (docentes, coordinadores)

---

## 10. GLOSARIO

| Término                             | Definición                                                                                                                       |
| ----------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| **JWT (JSON Web Token)**            | Token firmado que contiene información del usuario (claims) y permite autenticación stateless sin almacenar sesiones en servidor |
| **Refresh Token**                   | Token de larga duración usado para obtener nuevos JWT sin reintroducir credenciales                                              |
| **2FA (Two-Factor Authentication)** | Autenticación multifactor: requiere contraseña + código OTP enviado por email                                                    |
| **Rate Limiting**                   | Restricción técnica que limita intentos de login (ej: máximo 5 fallidos en 15 min)                                               |
| **Logro**                           | Objetivo de aprendizaje específico por asignatura y tipo de evaluación                                                           |
| **Escala**                          | Rango de calificación con identificador descriptivo                                                                              |
| **Tipo de Evaluación**              | Método de evaluación definido por la institución (ej: examen, taller, proyecto)                                                  |
| **Definitiva**                      | Nota final calculada de la asignatura                                                                                            |
