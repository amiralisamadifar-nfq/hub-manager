# Manual de Usuario - ESG & Climate Hub Manager

Este manual te guiará paso a paso para usar la herramienta de gestión de proyectos, personas y finanzas del departamento ESG & Climate Hub.

---

## Tabla de Contenidos

1. [Definición de Personas](#1-definición-de-personas)
2. [Definición de Proyectos](#2-definición-de-proyectos)
3. [Definición de Financials](#3-definición-de-financials)
4. [Funcionalidades Adicionales](#4-funcionalidades-adicionales)

---

## 1. Definición de Personas

La sección **Team** permite gestionar todas las personas del departamento. Cada persona debe estar registrada para poder asignarla a proyectos y calcular costes correctamente.

### Campos de Persona

#### Campos Obligatorios

- **Full Name** (Nombre Completo)
  - Nombre completo de la persona
  - Ejemplo: "Pedro Jiménez Toral"

- **Category** (Categoría)
  - Define el nivel jerárquico de la persona
  - Opciones disponibles (de mayor a menor nivel):
    - `Partner`
    - `Senior Manager`
    - `Manager`
    - `Experienced Senior Consultant`
    - `Senior Consultant`
    - `Consultant`
    - `Associate`
  - **Implicación**: La categoría determina el orden de visualización en la lista del equipo

- **Email**
  - Correo electrónico de contacto
  - Debe ser un email válido
  - **Implicación**: Se usa para comunicación y puede usarse para matching con datos externos

- **Hub**
  - Hub al que pertenece la persona
  - Opciones:
    - `All` - Pertenece a todos los hubs
    - `Sustainable Finance`
    - `Risk & Analytics`
    - `Corporates`
    - `Net Zero`
  - **Implicación**: Determina en qué proyectos puede trabajar según el hub del proyecto

#### Campos Opcionales

- **Código de Empleado** (Employee Code)
  - Código único del empleado en el sistema de costes
  - Formato típico: `EM2024007119`
  - **⚠️ IMPORTANTE**: Este campo es **crítico** para la atribución de costes
  - **Implicación**: 
    - Si no se configura, los costes de esta persona **NO se distribuirán** a proyectos
    - Debe coincidir exactamente con el código que aparece en el Google Sheet de costes
    - El formato en el Google Sheet es: `EM2024007119-Apellidos, Nombre`
    - La herramienta extrae automáticamente el código de este formato

- **LinkedIn URL**
  - Enlace al perfil de LinkedIn
  - **Implicación**: Permite acceso rápido al perfil profesional

- **CV Link**
  - Enlace al CV (típicamente en Google Drive)
  - **Implicación**: Permite acceso rápido al CV de la persona

- **Website/Personal Link**
  - Enlace a sitio web personal u otro recurso
  - **Implicación**: Información adicional sobre la persona

### Cómo Agregar una Persona

1. Ve a la pestaña **Team**
2. Haz clic en el botón **"Add Member"** (solo visible si tienes permisos de gestión)
3. Completa los campos obligatorios:
   - Nombre completo
   - Categoría
   - Email
   - Hub
4. **Recomendación**: Completa el **Código de Empleado** inmediatamente para habilitar la atribución de costes
5. Opcionalmente, agrega enlaces a LinkedIn, CV o website
6. Haz clic en **"Add Member"**

### Cómo Editar una Persona

1. En la tarjeta de la persona, haz clic en el icono de **editar** (lápiz)
2. Modifica los campos necesarios
3. Haz clic en **"Guardar"**

### Cómo Eliminar una Persona

1. En la tarjeta de la persona, haz clic en el icono de **eliminar** (papelera)
2. Confirma la eliminación

### ⚠️ Notas Importantes sobre Código de Empleado

- **Sin código de empleado**: Los costes de esta persona aparecerán como "No Distribuido" en los reportes de sincronización
- **Código incorrecto**: Los costes no se asignarán a ningún proyecto
- **Formato**: El código debe ser exactamente como aparece en el Google Sheet (ej: `EM2024007119`)
- **Verificación**: Después de sincronizar costes, revisa el reporte para verificar que todos los códigos se encontraron

---

## 2. Definición de Proyectos

La sección **Projects** permite gestionar todos los proyectos del departamento. Los proyectos pueden ser **External** (con cliente) o **Internal** (iniciativas internas).

### Tipos de Proyectos

#### External (Externo)
- Proyecto con cliente externo
- Requiere: Cliente, Código Cargable, formato de proyecto
- Genera revenue facturable

#### Internal (Interno)
- Iniciativa interna del departamento
- No requiere cliente ni código cargable
- Puede tener inversión y retorno esperado

### Formatos de Proyectos Externos

Los proyectos externos pueden tener tres formatos diferentes, cada uno con implicaciones distintas:

#### 1. Bolsa de Horas (Hours Bag)

**Características:**
- Proyecto con un número fijo de horas contratadas
- No tiene fecha de finalización definida
- El revenue se calcula automáticamente según horas cargadas o costes + margen

**Campos Específicos:**
- **Number of Hours** (Número de Horas) - Obligatorio
  - Total de horas contratadas en la bolsa
  - Ejemplo: 500 horas

**Implicaciones:**
- El **status** se mantiene manual (puedes cambiarlo entre Pipeline, Active, Completed)
- El **revenue** se calcula automáticamente cuando:
  - Se sincronizan costes desde Google Sheets
  - Se configuran precios en el modal de Revenue
- Dos métodos de cálculo de revenue:
  - **Basado en horas**: `Revenue = Horas cargadas × Precio por hora`
  - **Basado en costes + margen**: `Revenue = Coste / (1 - Margen%)`
- No requiere facturas manuales (el revenue se genera automáticamente)

**Cuándo usar:**
- Proyectos donde el cliente paga por horas consumidas
- Proyectos sin fecha de finalización clara
- Proyectos donde el revenue depende de la actividad real

#### 2. Time & Materials

**Características:**
- Proyecto con fecha de inicio y fecha de finalización definidas
- El revenue se declara mediante facturas
- El status se calcula automáticamente según las fechas

**Campos Específicos:**
- **Start Date** (Fecha de Inicio) - Obligatorio
- **End Date** (Fecha de Finalización) - Obligatorio
  - Debe ser posterior a la fecha de inicio

**Implicaciones:**
- El **status** se calcula automáticamente:
  - `Pipeline`: Si la fecha de inicio es futura
  - `Active`: Si está entre inicio y fin
  - `Completed`: Si la fecha de fin ya pasó
- El **revenue** se declara mediante facturas en el modal de Revenue
- Las facturas se distribuyen mensualmente según días laborables o pesos manuales
- Requiere gestión manual de facturas

**Cuándo usar:**
- Proyectos con periodo definido (ej: 6 meses)
- Proyectos donde se factura por periodos específicos
- Proyectos con entregables por fechas

#### 3. Proyecto Cerrado (Fixed Project)

**Características:**
- Proyecto con fecha de inicio y duración en semanas
- El revenue se declara mediante facturas
- El status se calcula automáticamente según la duración

**Campos Específicos:**
- **Start Date** (Fecha de Inicio) - Obligatorio
- **Duration (weeks)** (Duración en semanas) - Obligatorio
  - Ejemplo: 12 semanas

**Implicaciones:**
- El **status** se calcula automáticamente:
  - `Pipeline`: Si la fecha de inicio es futura
  - `Active`: Si está dentro del periodo (inicio + duración)
  - `Completed`: Si ya pasó el periodo
- El **revenue** se declara mediante facturas en el modal de Revenue
- Las facturas se distribuyen mensualmente según días laborables o pesos manuales
- Requiere gestión manual de facturas

**Cuándo usar:**
- Proyectos con alcance fijo y duración definida
- Proyectos donde se factura un monto total
- Proyectos con entregables específicos

### Campos Comunes de Proyecto

#### Campos Obligatorios

- **Project Name** (Nombre del Proyecto)
  - Nombre descriptivo del proyecto
  - Ejemplo: "Climate Transition Strategy for BBVA"

- **Type** (Tipo)
  - `External` o `Internal`
  - **Implicación**: Determina qué campos adicionales se muestran

- **Hub**
  - Hub al que pertenece el proyecto
  - Opciones: `Sustainable Finance`, `Risk & Analytics`, `Corporates`, `Net Zero`
  - **Implicación**: Filtra proyectos por hub en las vistas

- **Theme** (Temática)
  - Temática principal del proyecto
  - Ejemplo: "Climate Risk", "ESG Reporting"
  - **Implicación**: Categorización y búsqueda

- **Sub-Theme** (Sub-temática) - Opcional
  - Subtemática más específica
  - Ejemplo: "Physical Risk Assessment"
  - **Implicación**: Categorización detallada

- **Project Manager** (Responsable del Proyecto)
  - Persona responsable del proyecto
  - Se selecciona de la lista de personas
  - **Implicación**: 
    - El manager se agrega automáticamente a los participantes (con 0% dedicación)
    - Aparece como "Lead" en la tabla de proyectos

- **Start Date** (Fecha de Inicio)
  - Fecha de inicio del proyecto (formato: YYYY-MM-DD)
  - **Implicación**: 
    - Usado para calcular el status automático
    - Usado para determinar en qué meses el proyecto está activo

#### Campos Específicos para Proyectos Externos

- **Chargeable Code** (Código Cargable)
  - Código del macro-proyecto/código cargable
  - Puedes seleccionar uno existente o crear uno nuevo
  - **⚠️ IMPORTANTE**: Este código debe coincidir con el que aparece en el Google Sheet de costes
  - **Implicación**: 
    - Los costes del Google Sheet se distribuyen a proyectos según este código
    - El formato en el Google Sheet es: `PC2025-00091-[Nombre del proyecto]`
    - La herramienta busca proyectos por el código (ej: `PC2025-00091`)

- **Client** (Cliente)
  - Cliente del proyecto
  - Puedes seleccionar uno existente o crear uno nuevo
  - Tipos de cliente: `Financial institutions` o `Corporates`
  - **Implicación**: Categorización y reportes

- **Client Responsible Name** (Nombre del Responsable del Cliente) - Opcional
  - Nombre de la persona de contacto en el cliente

- **Client Responsible Email** (Email del Responsable del Cliente) - Opcional
  - Email de la persona de contacto en el cliente

- **Project Format** (Formato del Proyecto)
  - `Bolsa de horas`, `Time & Materials`, o `Proyecto cerrado`
  - **Implicación**: Determina qué campos adicionales se muestran y cómo se calcula el revenue

- **Credentials Link** (Enlace a Credenciales) - Opcional
  - Enlace a presentación de credenciales (típicamente Google Slides)
  - Solo para proyectos externos
  - **Implicación**: Acceso rápido a materiales de venta

#### Campos Específicos para Proyectos Internos

- **Duration (weeks)** (Duración en semanas) - Obligatorio
  - Duración del proyecto en semanas
  - **Implicación**: Usado para calcular el status automático

### Participantes del Proyecto

Los participantes son las personas que trabajan en el proyecto con su dedicación.

**Cómo agregar participantes:**
1. En el formulario de proyecto, sección **Participants**
2. Haz clic en **"Add Participant"**
3. Selecciona una persona de la lista
4. Ingresa el porcentaje de dedicación (0-100%)
   - **0%**: La persona está en el proyecto pero sin dedicación (ej: manager)
   - **>0%**: La persona trabaja activamente en el proyecto

**Implicaciones de la Dedicación:**
- **Distribución de Costes**: Los costes de una persona se distribuyen a proyectos según su dedicación
  - Si una persona tiene 100% dedicación a un proyecto, todo su coste va a ese proyecto
  - Si una persona tiene 50% a Proyecto A y 50% a Proyecto B, el coste se divide 50/50
  - Si una persona tiene 0% dedicación pero está en el proyecto, el coste se distribuye equitativamente entre todos los proyectos donde está
- **Solo proyectos activos**: Los costes solo se asignan a proyectos que están activos en el mes correspondiente
- **Solo proyectos con dedicación**: Si una persona no está en ningún proyecto del código cargable, el coste no se distribuye

**Ejemplo:**
- Persona X tiene coste de €10,000 en enero
- Persona X está en:
  - Proyecto A con 60% dedicación
  - Proyecto B con 40% dedicación
- Resultado:
  - Proyecto A recibe: €6,000
  - Proyecto B recibe: €4,000

### Status del Proyecto

El status puede ser:
- **Pipeline**: Proyecto aún no iniciado
- **Active**: Proyecto en curso
- **Completed**: Proyecto finalizado

**Cálculo Automático:**
- Para **Time & Materials** y **Proyecto cerrado**: El status se calcula automáticamente según fechas
- Para **Bolsa de horas**: El status es manual (puedes cambiarlo)

### Cómo Crear un Proyecto

1. Ve a la pestaña **Projects**
2. Haz clic en **"New Project"** (solo visible si tienes permisos)
3. Completa los campos obligatorios:
   - Nombre del proyecto
   - Tipo (External o Internal)
   - Hub
   - Theme
   - Project Manager
   - Start Date
4. Si es proyecto externo:
   - Selecciona o crea un Chargeable Code
   - Selecciona o crea un Client
   - Selecciona el Project Format
   - Completa los campos específicos según el formato
5. Agrega participantes con sus dedicaciones
6. Haz clic en **"Create Project"**

### Cómo Editar un Proyecto

1. En la tabla de proyectos, haz clic en el icono de **editar** (lápiz)
2. Modifica los campos necesarios
3. Haz clic en **"Update Project"**

### Cómo Eliminar un Proyecto

1. En la tabla de proyectos, haz clic en el icono de **eliminar** (papelera)
2. Confirma la eliminación

---

## 3. Definición de Financials

La sección **Financials** permite gestionar el revenue y los costes de los proyectos, calculando automáticamente los márgenes.

### Estructura de Financials

Financials tiene tres pestañas principales:

1. **Vista General**: Muestra revenue, costes y márgenes por mes
2. **Reporte**: Reporte completo por proyecto o código cargable para un año fiscal
3. **Historial de carga**: Historial de sincronizaciones de costes desde Google Sheets

### Año Fiscal

El año fiscal va de **septiembre a agosto**:
- FY26 = Septiembre 2025 - Agosto 2026
- FY25 = Septiembre 2024 - Agosto 2025

### 3.1. Revenue (Ingresos)

El revenue se calcula de manera diferente según el formato del proyecto.

#### Revenue para Proyectos "Bolsa de Horas"

El revenue se calcula **automáticamente** basado en horas cargadas o costes + margen.

**Configuración Inicial:**
1. Ve a Financials → Vista General
2. Haz clic en el botón **"+"** del proyecto
3. En el modal de Revenue, configura:
   - **Precio Total de la Bolsa**: Monto total contratado (ej: €50,000)
   - **Método de Cálculo**:
     - **Basado en horas cargadas**: Revenue = Horas × Precio por hora
     - **Basado en costes + margen**: Revenue = Coste / (1 - Margen%)

**Cálculo Automático:**
- El revenue se actualiza automáticamente cuando:
  - Se sincronizan costes desde Google Sheets
  - Se cargan horas en el Google Sheet
- Solo se actualiza para los meses que están en el Google Sheet sincronizado
- El revenue de otros meses se preserva

**Ejemplo - Método Basado en Horas:**
- Precio total: €50,000
- Horas totales: 500 horas
- Precio por hora: €100/hora
- En enero se cargan 50 horas
- Revenue de enero: 50 × €100 = €5,000

**Ejemplo - Método Coste + Margen:**
- Margen objetivo: 15%
- En enero el coste es €8,500
- Revenue de enero: €8,500 / (1 - 0.15) = €8,500 / 0.85 = €10,000
- Margen real: €10,000 - €8,500 = €1,500 (15% del revenue)

**Edición Manual:**
- Puedes editar el revenue manualmente haciendo clic en el icono de editar junto al revenue
- Si el revenue viene de una factura, al editarlo se redistribuye automáticamente la factura

#### Revenue para Proyectos "Time & Materials" y "Proyecto Cerrado"

El revenue se declara mediante **facturas** que se distribuyen mensualmente.

**Cómo Crear una Factura:**
1. Ve a Financials → Vista General
2. Haz clic en el botón **"+"** del proyecto
3. En el modal de Revenue, haz clic en **"Nueva Factura"**
4. Completa:
   - **Número de Factura** (opcional): Ej: "INV-2025-001"
   - **Monto Total**: Monto total de la factura (ej: €30,000)
   - **Fecha Inicio**: Fecha de inicio del periodo facturado
   - **Fecha Fin**: Fecha de fin del periodo facturado
5. La herramienta calcula automáticamente la distribución mensual según días laborables
6. Puedes ajustar los pesos (porcentajes) de cada mes manualmente
7. Haz clic en **"Guardar Factura"**

**Distribución Automática:**
- La herramienta calcula automáticamente los pesos según días laborables:
  - Mes completo: peso = 1 (100%)
  - Mes parcial: peso proporcional a días laborables
- Ejemplo: Si una factura cubre del 15 de enero al 15 de marzo:
  - Enero (parcial): ~10 días laborables / 22 días laborables totales = peso ~0.45
  - Febrero (completo): 20 días laborables / 20 días laborables totales = peso 1.0
  - Marzo (parcial): ~10 días laborables / 22 días laborables totales = peso ~0.45

**Ajuste Manual de Pesos:**
- Puedes editar los porcentajes de cada mes
- La herramienta redistribuye automáticamente el monto total
- Puedes normalizar los pesos para que sumen 100%

**Edición de Revenue:**
- Puedes editar el revenue de un mes específico
- Si viene de una factura, al editarlo se redistribuye automáticamente la factura
- El total de la factura no puede exceder el monto total

**Ejemplo:**
- Factura de €30,000 del 1 de enero al 31 de marzo
- Distribución automática:
  - Enero: €10,000 (peso 1.0)
  - Febrero: €10,000 (peso 1.0)
  - Marzo: €10,000 (peso 1.0)
- Si editas enero a €12,000:
  - Enero: €12,000
  - Febrero y Marzo se redistribuyen proporcionalmente: €9,000 cada uno

### 3.2. Costes y Atribución

Los costes se sincronizan desde un **Google Sheet** que contiene las horas cargadas por cada persona.

#### Formato del Google Sheet

El Google Sheet debe tener las siguientes columnas:

- **Proyecto**: Nombre del código cargable/macro-proyecto
  - Formato: `PC2025-00091-[BBVA GRM - Analytics] Climate risk models`
  - La herramienta extrae el código: `PC2025-00091`

- **NombreEmpleado**: Nombre del empleado con código
  - Formato: `EM2024007119-Jimenez Toral, Pedro`
  - La herramienta extrae el código: `EM2024007119`

- **CosteTotal**: Coste total en formato numérico
  - Formato: `4019407.649` o `4,019,407.649`

- **HorasCoste**: Horas cargadas (opcional)
  - Formato: `160.5`

- **CosteHora**: Coste por hora (opcional)
  - Formato: `25000.5`

- **FechaImp**: Fecha de imputación
  - Formato: `31/12/24` o `31/12/2024`

- **AnoImp** y **MesImp**: Año y mes de imputación (alternativa a FechaImp)

#### Proceso de Sincronización

**Cómo Sincronizar Costes:**
1. Ve a Financials → Vista General
2. Haz clic en el icono de **sincronización** (RefreshCw)
3. Ingresa:
   - **Google Sheet URL**: URL completa del Google Sheet
   - **Sheet Name** (opcional): Nombre de la hoja (dejar vacío para la primera)
   - **El sheet es público**: Marca si el sheet es público (accesible sin autenticación)
4. Haz clic en **"Sync Now"**

**Requisitos:**
- El Google Sheet debe estar compartido como "Cualquiera con el enlace" (si es público)
- O debe configurarse `VITE_GOOGLE_SHEETS_API_KEY` en variables de entorno (si es privado)

#### Atribución de Costes

La herramienta distribuye los costes automáticamente según:

1. **Código de Empleado**: 
   - Busca la persona por su código de empleado
   - Si no encuentra el código, el coste aparece como "No Distribuido"

2. **Código Cargable**:
   - Busca proyectos que tengan el mismo código cargable
   - Busca por:
     - Código extraído del nombre (ej: `PC2025-00091`)
     - Nombre del código cargable
     - Nombre del proyecto (fallback)

3. **Dedicación de la Persona**:
   - Solo asigna costes a proyectos donde la persona tiene dedicación (aunque sea 0%)
   - Si la persona tiene 100% dedicación a un proyecto, todo el coste va a ese proyecto
   - Si la persona tiene dedicación a varios proyectos, el coste se reparte proporcionalmente
   - Si la persona tiene 0% dedicación pero está en múltiples proyectos, el coste se reparte equitativamente

4. **Proyecto Activo en el Mes**:
   - Solo asigna costes a proyectos que están activos en el mes correspondiente
   - Un proyecto está activo si:
     - La fecha de inicio ya pasó
     - La fecha de fin (si existe) aún no pasó
     - O está dentro de la duración calculada (para proyectos cerrados)

**Ejemplo de Atribución:**
- Persona X (código: `EM2024007119`) tiene coste de €10,000 en enero
- Persona X está en:
  - Proyecto A (código cargable: `PC2025-00091`) con 60% dedicación
  - Proyecto B (código cargable: `PC2025-00091`) con 40% dedicación
- Ambos proyectos están activos en enero
- Resultado:
  - Proyecto A recibe: €6,000 (60% de €10,000)
  - Proyecto B recibe: €4,000 (40% de €10,000)

**Costes No Distribuidos:**
- Si una persona no tiene código de empleado configurado, el coste aparece como "No Distribuido"
- Si un código cargable no tiene proyectos asociados, el coste no se distribuye
- Si una persona no está en ningún proyecto del código cargable, el coste no se distribuye

#### Reporte de Distribución

Después de sincronizar, puedes ver un reporte detallado:

1. Haz clic en el icono de **documento** (FileText) junto al mes
2. El reporte muestra:
   - **Total del Sheet**: Coste total leído del Google Sheet
   - **Distribuido**: Coste total asignado a proyectos
   - **No Distribuido**: Coste que no se pudo distribuir
   - **Resumen por Proyecto**: Desglose de costes por proyecto
   - **Detalle Completo**: Desglose por persona y código cargable

**Pestañas del Reporte:**
- **Resumen por Proyecto**: Muestra el coste total por proyecto y desglose por persona
- **Detalle Completo**: Muestra cada persona, su coste total, y cómo se distribuyó a proyectos

#### Historial de Carga

En la pestaña **"Historial de carga"** puedes ver:
- Todas las sincronizaciones realizadas
- Fecha y hora de cada sincronización
- Reportes guardados por mes
- Posibilidad de ver reportes históricos

### Cálculo de Márgenes

El margen se calcula automáticamente:

**Margen = Revenue - Costes**

**Margen Porcentual = (Margen / Revenue) × 100**

- Si el margen es positivo (verde): El proyecto es rentable
- Si el margen es negativo (rojo): El proyecto tiene pérdidas

**Visualización:**
- En la Vista General, cada proyecto muestra:
  - Revenue del mes seleccionado
  - Costes del mes seleccionado
  - Margen del mes seleccionado (en € y %)

### Reporte Financiero

En la pestaña **"Reporte"** puedes ver:
- Reporte completo por proyecto o código cargable
- Revenue, costes y márgenes por mes del año fiscal
- Totales por proyecto y por mes
- Vista por proyecto o por código cargable

**Cómo usar el Reporte:**
1. Selecciona el año fiscal
2. Selecciona la vista (Por Proyecto o Por Código Cargable)
3. El reporte muestra todos los meses del año fiscal con:
   - Revenue
   - Costes
   - Margen (en € y %)

---

## 4. Funcionalidades Adicionales

### Optimizador de Revenue

El **Optimizador de Revenue** ayuda a distribuir revenue de manera óptima entre proyectos.

**Cómo usar:**
1. Ve a Financials
2. Haz clic en el botón **"Optimizador"**
3. El optimizador muestra:
   - Revenue disponible por proyecto
   - Costes por proyecto
   - Sugerencias de distribución

### Búsqueda y Filtros

**En Projects:**
- **Búsqueda**: Busca por nombre de proyecto o cliente
- **Filtro por Hub**: Filtra proyectos por hub

**En Financials:**
- **Filtro por Hub**: Filtra proyectos por hub
- **Selector de Mes**: Selecciona el mes a visualizar
- **Selector de Año Fiscal**: Selecciona el año fiscal para reportes

### Permisos

La herramienta tiene diferentes niveles de permisos:

- **Admin**: Acceso completo a todas las funcionalidades
- **Manager**: Puede gestionar proyectos y personas
- **Hub Manager**: Puede gestionar proyectos y personas de su hub
- **User**: Solo lectura

### Exportación

- Los datos se guardan automáticamente en Firestore
- Puedes exportar reportes (funcionalidad en desarrollo)

---

## Consejos y Mejores Prácticas

### Para Personas

1. **Configura el código de empleado inmediatamente** al agregar una persona
2. **Verifica el formato del código** con el que aparece en el Google Sheet
3. **Actualiza la dedicación** de las personas en los proyectos regularmente

### Para Proyectos

1. **Selecciona el formato correcto** según el tipo de contrato
2. **Configura el código cargable** que coincida con el del Google Sheet
3. **Agrega participantes con dedicación** para una correcta atribución de costes
4. **Revisa el status** regularmente (especialmente para bolsas de horas)

### Para Financials

1. **Sincroniza costes regularmente** (semanal o mensual)
2. **Revisa el reporte de distribución** después de cada sincronización
3. **Verifica costes no distribuidos** y corrige códigos de empleado o proyectos faltantes
4. **Configura el precio de bolsas de horas** antes de sincronizar costes
5. **Declara facturas** para proyectos Time & Materials y Proyecto Cerrado
6. **Revisa los márgenes** regularmente para identificar proyectos problemáticos

### Troubleshooting

**Costes no se distribuyen:**
- Verifica que la persona tenga código de empleado configurado
- Verifica que el código de empleado coincida exactamente con el del Google Sheet
- Verifica que el proyecto tenga el código cargable correcto
- Verifica que la persona esté en los participantes del proyecto
- Verifica que el proyecto esté activo en el mes correspondiente

**Revenue no se calcula para bolsa de horas:**
- Verifica que se haya configurado el precio de la bolsa
- Verifica que se hayan sincronizado costes con horas
- Verifica que el método de cálculo esté configurado correctamente

**Status incorrecto:**
- Para Time & Materials y Proyecto Cerrado, el status es automático
- Para Bolsa de Horas, el status es manual (cámbialo manualmente)

---

## Glosario

- **Hub**: Área temática del departamento (Sustainable Finance, Risk & Analytics, etc.)
- **Chargeable Code**: Código del macro-proyecto/código cargable usado para facturación
- **Employee Code**: Código único del empleado en el sistema de costes
- **Dedicación**: Porcentaje de tiempo que una persona dedica a un proyecto (0-100%)
- **Revenue**: Ingresos del proyecto
- **Costes**: Costes del proyecto (calculados desde horas cargadas)
- **Margen**: Diferencia entre revenue y costes
- **Año Fiscal**: Periodo de septiembre a agosto (ej: FY26 = Sep 2025 - Ago 2026)
- **Bolsa de Horas**: Proyecto con horas contratadas, sin fecha de fin
- **Time & Materials**: Proyecto con fechas de inicio y fin definidas
- **Proyecto Cerrado**: Proyecto con alcance fijo y duración en semanas

---

## Soporte

Si tienes dudas o problemas:
1. Revisa este manual
2. Revisa los reportes de sincronización para identificar problemas
3. Contacta al administrador del sistema

---

*Última actualización: 2025*

