# Diagrama de Clases de Análisis - Plataforma Educativa

## Propósito

Este diagrama modelar las entidades clave y sus relaciones dentro del dominio de una institución educativa. Su objetivo es comprender y representar conceptualmente cómo se relacionan las sedes, usuarios, estudiantes, asignaturas, notas y calificaciones en el sistema.

**Alcance:** Este es un diagrama de análisis, no de implementación. Representa los conceptos del negocio independientemente de tecnologías específicas. Será base para fases posteriores de diseño.

---

## Entidades Clave (Clases)

### 1. **Usuario**

Entidad que representa a cualquier persona que accede al sistema.

**Atributos:**
- `id` (PK): Identificador único
- `nombre_completo`: Nombre del usuario
- `cedula`: Cédula de identidad
- `email`: Correo electrónico (único)
- `nombre_usuario`: Username único
- `contraseña_hash`: Contraseña hasheada (bcrypt)
- `rol`: Rol asignado (Super Admin, Admin Sede, Coordinador, Profesor, Secretaría)
- `sede_id` (FK): Referencia a Sede (NULL si Super Admin)
- `estado`: Activo/Inactivo
- `fecha_creacion`: Fecha de registro

**Restricciones:**
- Un usuario tiene **exactamente un rol** (no múltiples)
- Super Admin no está asociado a sede
- Los demás usuarios deben estar asociados a una sede

---

### 2. **Sede**

Unidad base de segregación de datos. Representa una sede física de la institución.

**Atributos:**
- `id` (PK): Identificador único
- `nombre`: Nombre de la sede
- `direccion`: Dirección física
- `codigo_dane`: Código DANE (obligatorio, Colombia)
- `zona`: Clasificación (Rural/Urbana/Centro Poblado)
- `calendario_academico`: Calendario (A/B)
- `admin_sede_id` (FK): Usuario con rol Admin de Sede (único por sede)
- `telefono`: Teléfono de contacto
- `email_institucional`: Email de la sede
- `estado`: Activa/Inactiva
- `fecha_creacion`: Fecha de creación

**Restricciones:**
- Solo Super Admin puede crear sedes
- Cada sede debe tener un Admin de Sede asignado
- Las sedes no se eliminan, solo se inactivan

---

### 3. **Grupo (Curso)**

Agrupa estudiantes de un nivel y grado específico en una sede.

**Atributos:**
- `id` (PK): Identificador único
- `nombre`: Nombre del grupo (ej: "6°A", "10°B")
- `nivel_educativo`: Nivel (Primaria, Secundaria, Media)
- `sede_id` (FK): Referencia a Sede
- `director_id` (FK): Usuario profesor que dirige el grupo
- `capacidad`: Número máximo de estudiantes
- `año_academico`: Año (ej: 2025)
- `estado`: Activo/Inactivo

**Restricciones:**
- Un grupo pertenece a una única sede
- Un profesor puede dirigir varios grupos
- El director debe ser un usuario con rol Profesor

---

### 4. **Estudiante**

Representa a un alumno inscrito en la institución.

**Atributos:**
- `id` (PK): Identificador único
- `nombre_completo`: Nombre del estudiante
- `identificacion`: Cédula o identificación (tipo texto, puede tener ceros a la izquierda)
- `fecha_nacimiento`: Fecha de nacimiento
- `condicion_especial`: Booleano (si requiere atención especial)
- `grupo_id` (FK): Referencia al Grupo
- `sede_id` (FK): Referencia a Sede (se hereda del grupo)
- `estado`: Activo/Inactivo
- `fecha_inscripcion`: Fecha de ingreso

**Restricciones:**
- Un estudiante pertenece a un único grupo
- La identificación es única por sede
- No se elimina, solo se inactiva

---

### 5. **Asignatura**

Materia o curso que se ofrece a un grupo específico.

**Atributos:**
- `id` (PK): Identificador único
- `nombre`: Nombre de la asignatura (ej: Matemáticas)
- `intensidad_horaria`: Horas semanales
- `profesor_id` (FK): Usuario profesor que enseña
- `grupo_id` (FK): Grupo al que pertenece
- `sede_id` (FK): Referencia a Sede
- `estado`: Activa/Inactiva

**Restricciones:**
- Una asignatura pertenece a una única sede
- Un profesor puede tener múltiples asignaturas en múltiples grupos
- Un grupo puede tener múltiples asignaturas

---

### 6. **Nota**

Registro de la calificación de un estudiante en una asignatura para un logro específico.

**Atributos:**
- `id` (PK): Identificador único
- `valor`: Calificación numérica (0.0 - 5.0)
- `estudiante_id` (FK): Referencia a Estudiante
- `asignatura_id` (FK): Referencia a Asignatura
- `logro_id` (FK): Referencia a Logro
- `tipo_evaluacion_id` (FK): Tipo de evaluación
- `periodo_id` (FK): Período académico
- `faltas`: Número de faltas (si aplica)
- `observaciones`: Comentarios del docente
- `fecha_registro`: Fecha de registro
- `registrado_por_id` (FK): Usuario que registró la nota

**Restricciones:**
- Una nota pertenece a un único estudiante, asignatura, logro, y período
- El profesor que registra debe ser el titular de la asignatura
- No se eliminan, solo se marcan como inactivas

---

### 7. **Período Académico**

Define los períodos de evaluación de una sede, diferenciados por nivel educativo.

**Atributos:**
- `id` (PK): Identificador único
- `nombre`: Nombre del período (ej: "Primer Bimestre 2025")
- `numero_periodo`: Número del período (1, 2, 3, etc.)
- `tipo`: Tipo de período (Bimestral, Trimestral, Semestral)
- `sede_id` (FK): Referencia a Sede
- `nivel_educativo`: Nivel (Primaria, Secundaria, Media)
- `año_academico`: Año (ej: 2025)
- `fecha_inicio`: Fecha de inicio
- `fecha_fin`: Fecha de finalización
- `es_cierre`: Booleano (¿es el período de cierre del año?)
- `activo`: Período activo para registrar notas

**Restricciones:**
- Un período pertenece a una sede y nivel educativo específico
- Una sede puede tener diferentes tipos de períodos según nivel
- Primaria: 5 períodos bimestrales
- Secundaria: 3 períodos trimestrales
- Media: 2 períodos semestrales

---

### 8. **Logro (Learning Objective)**

Objetivo de aprendizaje que el estudiante debe alcanzar en una asignatura.

**Atributos:**
- `id` (PK): Identificador único
- `nombre`: Nombre del logro
- `descripcion`: Descripción detallada
- `asignatura_id` (FK): Referencia a Asignatura
- `tipo_evaluacion_id` (FK): Tipo de evaluación (Actitudinal, Procedimental, Conceptual)
- `escala_id` (FK): Escala de calificación usada
- `especial`: Booleano (si es un logro especial)
- `profesor_id` (FK): Profesor que define el logro
- `estado`: Activo/Inactivo

**Restricciones:**
- Un logro pertenece a una asignatura y tipo de evaluación específicos
- Al crear un logro, se replica automáticamente para todas las escalas configuradas
- No se eliminan, solo se inactivan

---

### 9. **Tipo de Evaluación**

Define cómo se evalúa a los estudiantes (Actitudinal, Procedimental, Conceptual).

**Atributos:**
- `id` (PK): Identificador único
- `nombre`: Nombre del tipo (Actitudinal, Procedimental, Conceptual)
- `porcentaje`: Peso en la calificación final (ej: 30%)
- `sede_id` (FK): Referencia a Sede
- `estado`: Activo/Inactivo

**Restricciones:**
- Por defecto, una sede tiene 3 tipos: Actitudinal (33.33%), Procedimental (33.33%), Conceptual (33.34%)
- Los porcentajes por sede deben sumar 100%
- Configurable por admin de sede
- No se eliminan, solo se inactivan

---

### 10. **Escala**

Define el rango de calificación y sus interpretaciones (Básico, Bajo Desempeño, Desempeño Esperado, Avanzado).

**Atributos:**
- `id` (PK): Identificador único
- `identificador`: Identificador corto (ej: "Básico", "Avanzado")
- `nota_minima`: Valor mínimo de nota (0.0)
- `nota_maxima`: Valor máximo de nota (5.0)
- `descripcion`: Descripción de la escala
- `sede_id` (FK): Referencia a Sede
- `estado`: Activa/Inactiva

**Restricciones:**
- Una escala pertenece a una sede específica
- Los rangos no deben superponerse
- Configurable por admin de sede
- Estándar colombiano: 0-5 (Decreto 1290)

---

## Relaciones (Associations)

### Diagrama de Relaciones Conceptual

```
Usuario (1) -------- (*) Sede
   ↓ (Admin de Sede)
   └─ Administra → Sede (1:1)

Sede (1) -------- (*) Grupo
Sede (1) -------- (*) Asignatura
Sede (1) -------- (*) Período Académico
Sede (1) -------- (*) Tipo de Evaluación
Sede (1) -------- (*) Escala

Grupo (1) -------- (*) Estudiante
Grupo (1) -------- (*) Asignatura

Profesor (Usuario) (1) -------- (*) Asignatura
Profesor (Usuario) (1) -------- (*) Grupo (como director)

Asignatura (1) -------- (*) Logro
Asignatura (1) -------- (*) Nota

Logro (1) -------- (*) Nota
Tipo de Evaluación (1) -------- (*) Logro
Tipo de Evaluación (1) -------- (*) Nota

Escala (1) -------- (*) Logro

Estudiante (1) -------- (*) Nota
Período Académico (1) -------- (*) Nota

Profesor (Usuario) (1) -------- (*) Logro (crea)
```

### Relaciones 1:1
- **Admin de Sede** (Usuario) : **Sede** → Cada sede tiene exactamente un admin

### Relaciones 1:N
- **Sede** : **Usuarios** → Múltiples usuarios por sede
- **Sede** : **Grupos** → Una sede tiene múltiples grupos
- **Sede** : **Asignaturas** → Una sede ofrece múltiples asignaturas
- **Sede** : **Períodos** → Una sede tiene múltiples períodos (por nivel)
- **Sede** : **Tipos de Evaluación** → Una sede configura sus propios tipos
- **Sede** : **Escalas** → Una sede configura sus escalas
- **Grupo** : **Estudiantes** → Un grupo tiene múltiples estudiantes
- **Grupo** : **Asignaturas** → Un grupo tiene múltiples asignaturas
- **Asignatura** : **Logros** → Una asignatura tiene múltiples logros
- **Asignatura** : **Notas** → Una asignatura genera múltiples notas
- **Profesor** : **Asignaturas** → Un profesor enseña múltiples asignaturas
- **Profesor** : **Grupos** → Un profesor puede dirigir múltiples grupos
- **Logro** : **Notas** → Un logro tiene múltiples evaluaciones
- **Estudiante** : **Notas** → Un estudiante recibe múltiples notas
- **Período** : **Notas** → Un período contiene múltiples notas

---

## Restricciones Clave de Negocio

### Acceso y Seguridad por Rol

1. **Super Admin:**
   - Acceso global
   - Crea instituciones y sedes
   - Asigna admin de sede
   - Solo provisioning, no operacional

2. **Admin de Sede:**
   - Acceso completo a su sede asignada
   - Crea/gestiona usuarios de su sede
   - Configura tipos de evaluación y escalas
   - Genera reportes

3. **Coordinador Académico:**
   - Gestión académica de su sede
   - Crea asignaturas, logros, períodos
   - No puede crear usuarios

4. **Profesor:**
   - Solo acceso a sus propias asignaturas
   - Registra notas de sus estudiantes
   - Acceso de lectura a sus grupos

5. **Secretaría de Sede:**
   - Importa estudiantes
   - Gestiona grupos y cursos
   - Datos administrativos de la sede

### Cálculo de Notas

```
Definitiva_Período = (Prom_Actitudinal × % + Prom_Procedimental × % + Prom_Conceptual × %)

Donde:
- Prom_Actitudinal = Promedio de notas en logros de tipo Actitudinal
- Prom_Procedimental = Promedio de notas en logros de tipo Procedimental
- Prom_Conceptual = Promedio de notas en logros de tipo Conceptual

Si falta una evaluación en período parcial: Marcar como "Pendiente"
Si falta en período final: Contar como 0 (cero) a menos que sea recuperado
```

### Periodos Híbridos

Una sede puede tener simultáneamente:
- Primaria: 5 períodos bimestrales
- Secundaria: 3 períodos trimestrales
- Media: 2 períodos semestrales

Los datos se segregan completamente por nivel educativo.

---

## Diagrama UML Textual (Mermaid)

```mermaid
classDiagram
    class Usuario {
        +id: UUID
        +nombre_completo: String
        +cedula: String
        +email: String*
        +nombre_usuario: String*
        +contraseña_hash: String
        +rol: Enum[SuperAdmin, AdminSede, Coordinador, Profesor, Secretaria]
        +sede_id: FK_Sede
        +estado: Boolean
        +fecha_creacion: Date
        -validar_rol_unico()
        -verificar_acceso_sede()
    }

    class Sede {
        +id: UUID
        +nombre: String
        +direccion: String
        +codigo_dane: String*
        +zona: Enum[Rural, Urbana, CentroPoblado]
        +calendario_academico: Enum[A, B]
        +admin_sede_id: FK_Usuario*
        +telefono: String
        +email_institucional: String
        +estado: Boolean
        +fecha_creacion: Date
        -solo_super_admin_crea()
        -asignar_admin_sede()
    }

    class Grupo {
        +id: UUID
        +nombre: String
        +nivel_educativo: Enum[Primaria, Secundaria, Media]
        +sede_id: FK_Sede
        +director_id: FK_Usuario_Profesor
        +capacidad: Integer
        +año_academico: Integer
        +estado: Boolean
        -validar_director_es_profesor()
        -heredar_sede_de_grupo()
    }

    class Estudiante {
        +id: UUID
        +nombre_completo: String
        +identificacion: String*
        +fecha_nacimiento: Date
        +condicion_especial: Boolean
        +grupo_id: FK_Grupo
        +sede_id: FK_Sede
        +estado: Boolean
        +fecha_inscripcion: Date
        -validar_id_unico_por_sede()
        -heredar_sede_del_grupo()
    }

    class Asignatura {
        +id: UUID
        +nombre: String
        +intensidad_horaria: Decimal
        +profesor_id: FK_Usuario_Profesor
        +grupo_id: FK_Grupo
        +sede_id: FK_Sede
        +estado: Boolean
        -validar_profesor_es_docente()
    }

    class Nota {
        +id: UUID
        +valor: Decimal[0.0, 5.0]
        +estudiante_id: FK_Estudiante
        +asignatura_id: FK_Asignatura
        +logro_id: FK_Logro
        +tipo_evaluacion_id: FK_TipoEvaluacion
        +periodo_id: FK_Periodo
        +faltas: Integer
        +observaciones: String
        +fecha_registro: Date
        +registrado_por_id: FK_Usuario_Profesor
        -validar_profesor_es_titular()
        -calcular_definitiva()
    }

    class PeriodoAcademico {
        +id: UUID
        +nombre: String
        +numero_periodo: Integer
        +tipo: Enum[Bimestral, Trimestral, Semestral]
        +sede_id: FK_Sede
        +nivel_educativo: Enum[Primaria, Secundaria, Media]
        +año_academico: Integer
        +fecha_inicio: Date
        +fecha_fin: Date
        +es_cierre: Boolean
        +activo: Boolean
        -validar_hibrido_por_nivel()
        -generar_automatico()
    }

    class Logro {
        +id: UUID
        +nombre: String
        +descripcion: String
        +asignatura_id: FK_Asignatura
        +tipo_evaluacion_id: FK_TipoEvaluacion
        +escala_id: FK_Escala
        +especial: Boolean
        +profesor_id: FK_Usuario_Profesor
        +estado: Boolean
        -replicar_por_todas_escalas()
    }

    class TipoEvaluacion {
        +id: UUID
        +nombre: Enum[Actitudinal, Procedimental, Conceptual]
        +porcentaje: Decimal[0, 100]
        +sede_id: FK_Sede
        +estado: Boolean
        -validar_porcentajes_suma_100()
        -default_33_33_34()
    }

    class Escala {
        +id: UUID
        +identificador: String
        +nota_minima: Decimal[0.0, 5.0]
        +nota_maxima: Decimal[0.0, 5.0]
        +descripcion: String
        +sede_id: FK_Sede
        +estado: Boolean
        -validar_no_superposicion()
        -alineada_decreto_1290()
    }

    %% Relationships
    Usuario "1" --> "*" Sede : pertenece a
    Usuario "1" --> "*" Asignatura : enseña
    Usuario "1" --> "*" Grupo : dirige (Profesor)
    Usuario "1" --> "*" Logro : crea
    Usuario "1" --> "*" Nota : registra

    Sede "1" --> "*" Usuario : contiene
    Sede "1" --> "*" Grupo : organiza
    Sede "1" --> "*" Asignatura : ofrece
    Sede "1" --> "*" PeriodoAcademico : configura
    Sede "1" --> "*" TipoEvaluacion : define
    Sede "1" --> "*" Escala : configura

    Grupo "1" --> "*" Estudiante : inscribe
    Grupo "1" --> "*" Asignatura : tiene

    Asignatura "1" --> "*" Logro : contiene
    Asignatura "1" --> "*" Nota : genera

    Logro "1" --> "*" Nota : evalúa

    TipoEvaluacion "1" --> "*" Logro : clasifica
    TipoEvaluacion "1" --> "*" Nota : tipifica

    Escala "1" --> "*" Logro : aplica

    Estudiante "1" --> "*" Nota : recibe

    PeriodoAcademico "1" --> "*" Nota : organiza
```

---

## Notas Importantes para Implementación

1. **Segregación por Sede:** Todas las queries deben filtrar por `sede_id` (excepto Super Admin)
2. **Autenticación:** JWT con rol y sede_id en claims
3. **Validación:** Cada operación debe verificar permisos de sede
4. **Integridad Referencial:** Mantener relaciones coherentes
5. **Auditoría:** Registrar cambios críticos por usuario
6. **Periodos Híbridos:** Lógica de validación por nivel educativo
7. **Cálculos:** Implementar fórmulas de notas según reglas de negocio

---

## Próximas Fases

Este diagrama de análisis será la base para:

1. **Diseño de Base de Datos:** Crear schema SQL con constraints
2. **Diseño de Clases (Código):** Mapper a clases de dominio
3. **Definición de Servicios:** APIs y lógica de negocio
4. **Seguridad:** Matriz de permisos por rol/sede
5. **Testing:** Casos de uso por rol y sede

---

**Versión:** 1.0  
**Fecha:** 2026-04-28  
**Autor:** Análisis Requerimientos  
**Estado:** Análisis (base para diseño posterior)
