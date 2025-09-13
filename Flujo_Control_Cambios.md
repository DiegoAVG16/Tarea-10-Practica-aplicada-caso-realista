# FLUJO DE CONTROL DE CAMBIOS - UNIANDES Inscripciones & Pagos

## 1. ROLES Y RESPONSABILIDADES

### 1.1 Solicitante
- **Responsabilidad**: Identificar necesidad de cambio y crear RFC
- **Actividades**: 
  - Crear RFC con justificación técnica y de negocio
  - Proporcionar información detallada del cambio
  - Participar en evaluación técnica
- **Tiempo**: 2-4 horas por RFC

### 1.2 Analista de GCS
- **Responsabilidad**: Gestionar el proceso de control de cambios
- **Actividades**:
  - Revisar RFCs por completitud
  - Coordinar evaluación técnica
  - Preparar análisis de impacto
  - Gestionar reuniones de CAB
- **Tiempo**: 4-6 horas por RFC

### 1.3 Aprobador (CAB - Change Advisory Board)
- **Responsabilidad**: Evaluar y aprobar/rechazar cambios
- **Composición**:
  - **Product Owner** (Presidente)
  - **Tech Lead** (Vicepresidente)
  - **QA Lead** (Miembro)
  - **DevOps Lead** (Miembro)
  - **Security Lead** (Miembro)
- **Tiempo**: 1-2 horas por reunión

### 1.4 QA (Quality Assurance)
- **Responsabilidad**: Verificar calidad y testing
- **Actividades**:
  - Evaluar impacto en testing
  - Verificar cobertura de pruebas
  - Validar criterios de calidad
  - Ejecutar pruebas de regresión
- **Tiempo**: 2-4 horas por RFC

## 2. FLUJO DE CONTROL DE CAMBIOS

### 2.1 Fase 1: Solicitud (RFC)

#### 2.1.1 Creación de RFC
**Responsable**: Solicitante
**Tiempo**: 2-4 horas

**Actividades**:
1. **Identificar** necesidad de cambio
2. **Crear RFC** usando plantilla estándar
3. **Justificar** cambio técnico y de negocio
4. **Identificar** ICs afectados
5. **Estimar** esfuerzo y recursos
6. **Enviar** RFC a Analista de GCS

**Entregables**:
- RFC completo con toda la información
- Análisis preliminar de impacto
- Estimación de esfuerzo

#### 2.1.2 Validación de RFC
**Responsable**: Analista de GCS
**Tiempo**: 1-2 horas

**Actividades**:
1. **Revisar** completitud del RFC
2. **Validar** información técnica
3. **Verificar** ICs identificados
4. **Asignar** número de RFC
5. **Programar** evaluación técnica

**Criterios de Aceptación**:
- RFC completo y bien documentado
- Justificación clara y válida
- ICs correctamente identificados
- Estimación realista de esfuerzo

### 2.2 Fase 2: Evaluación

#### 2.2.1 Evaluación Técnica
**Responsable**: Tech Lead + Equipo Técnico
**Tiempo**: 4-8 horas

**Actividades**:
1. **Analizar** viabilidad técnica
2. **Evaluar** impacto en arquitectura
3. **Identificar** riesgos técnicos
4. **Estimar** esfuerzo detallado
5. **Proponer** alternativas si es necesario

**Entregables**:
- Análisis técnico detallado
- Evaluación de riesgos
- Estimación de esfuerzo refinada
- Recomendaciones técnicas

#### 2.2.2 Evaluación de QA
**Responsable**: QA Lead + Equipo QA
**Tiempo**: 2-4 horas

**Actividades**:
1. **Evaluar** impacto en testing
2. **Identificar** nuevas pruebas necesarias
3. **Estimar** esfuerzo de testing
4. **Validar** criterios de calidad
5. **Proponer** estrategia de testing

**Entregables**:
- Plan de testing actualizado
- Estimación de esfuerzo de QA
- Criterios de calidad específicos
- Estrategia de validación

#### 2.2.3 Evaluación de Impacto
**Responsable**: Analista de GCS
**Tiempo**: 2-3 horas

**Actividades**:
1. **Consolidar** evaluaciones técnicas
2. **Analizar** impacto en baseline
3. **Evaluar** dependencias entre ICs
4. **Identificar** riesgos de negocio
5. **Preparar** recomendación para CAB

**Entregables**:
- Análisis de impacto consolidado
- Evaluación de riesgos
- Recomendación de aprobación/rechazo
- Plan de implementación preliminar

### 2.3 Fase 3: Aprobación

#### 2.3.1 Reunión de CAB
**Responsable**: CAB (Change Advisory Board)
**Tiempo**: 1-2 horas
**Frecuencia**: Semanal (Martes 2:00 PM)

**Actividades**:
1. **Revisar** análisis de impacto
2. **Evaluar** justificación de negocio
3. **Considerar** riesgos identificados
4. **Decidir** aprobación/rechazo
5. **Asignar** prioridad si es aprobado

**Criterios de Decisión**:
- **Aprobado**: Beneficio > Riesgo + Costo
- **Rechazado**: Riesgo > Beneficio
- **Pendiente**: Información insuficiente

**Entregables**:
- Decisión de CAB
- Prioridad asignada
- Condiciones de implementación
- Fecha objetivo de implementación

#### 2.3.2 Comunicación de Decisión
**Responsable**: Analista de GCS
**Tiempo**: 30 minutos

**Actividades**:
1. **Documentar** decisión de CAB
2. **Comunicar** decisión a stakeholders
3. **Actualizar** estado del RFC
4. **Programar** implementación si es aprobado

### 2.4 Fase 4: Implementación

#### 2.4.1 Planificación de Implementación
**Responsable**: Tech Lead + Analista de GCS
**Tiempo**: 2-4 horas

**Actividades**:
1. **Crear** plan detallado de implementación
2. **Asignar** recursos y responsabilidades
3. **Definir** cronograma de implementación
4. **Preparar** plan de rollback
5. **Comunicar** plan al equipo

**Entregables**:
- Plan de implementación detallado
- Cronograma de actividades
- Asignación de recursos
- Plan de rollback

#### 2.4.2 Desarrollo del Cambio
**Responsable**: Equipo de Desarrollo
**Tiempo**: Variable según complejidad

**Actividades**:
1. **Crear** rama de desarrollo
2. **Implementar** cambios según RFC
3. **Ejecutar** pruebas unitarias
4. **Realizar** code review
5. **Integrar** cambios a rama principal

**Criterios de Aceptación**:
- Código implementado según RFC
- Tests unitarios pasando
- Code review completado
- Integración exitosa

#### 2.4.3 Testing del Cambio
**Responsable**: Equipo de QA
**Tiempo**: Variable según complejidad

**Actividades**:
1. **Ejecutar** pruebas de integración
2. **Realizar** pruebas de regresión
3. **Validar** criterios de calidad
4. **Verificar** funcionalidad
5. **Documentar** resultados

**Criterios de Aceptación**:
- Tests de integración pasando
- Tests de regresión pasando
- Criterios de calidad cumplidos
- Funcionalidad validada

### 2.5 Fase 5: Verificación

#### 2.5.1 Verificación Técnica
**Responsable**: Tech Lead
**Tiempo**: 1-2 horas

**Actividades**:
1. **Verificar** implementación según RFC
2. **Validar** calidad del código
3. **Confirmar** funcionalidad
4. **Verificar** documentación
5. **Aprobar** cambio técnicamente

#### 2.5.2 Verificación de QA
**Responsable**: QA Lead
**Tiempo**: 1-2 horas

**Actividades**:
1. **Verificar** pruebas ejecutadas
2. **Validar** criterios de calidad
3. **Confirmar** funcionalidad
4. **Verificar** documentación de testing
5. **Aprobar** cambio desde QA

#### 2.5.3 Verificación de Negocio
**Responsable**: Product Owner
**Tiempo**: 30 minutos

**Actividades**:
1. **Verificar** funcionalidad de negocio
2. **Validar** cumplimiento de requisitos
3. **Confirmar** aceptación del cambio
4. **Aprobar** cambio desde negocio

### 2.6 Fase 6: Cierre

#### 2.6.1 Cierre del RFC
**Responsable**: Analista de GCS
**Tiempo**: 30 minutos

**Actividades**:
1. **Verificar** todas las aprobaciones
2. **Actualizar** baseline si es necesario
3. **Documentar** lecciones aprendidas
4. **Cerrar** RFC
5. **Comunicar** cierre a stakeholders

**Entregables**:
- RFC cerrado
- Baseline actualizada
- Lecciones aprendidas documentadas
- Comunicación de cierre

## 3. MATRIZ DE DECISIÓN

### 3.1 Tipos de Cambio

#### 3.1.1 Cambio Mayor
- **Criterios**: Impacto en múltiples ICs, cambio en API pública, cambio en base de datos
- **Proceso**: RFC completo + CAB
- **Tiempo**: 2-4 semanas
- **Aprobación**: CAB completo

#### 3.1.2 Cambio Menor
- **Criterios**: Impacto en 1-2 ICs, cambio interno, mejora de performance
- **Proceso**: RFC simplificado + CAB
- **Tiempo**: 1-2 semanas
- **Aprobación**: CAB simplificado

#### 3.1.3 Cambio de Emergencia
- **Criterios**: Fix crítico, vulnerabilidad de seguridad, problema de producción
- **Proceso**: RFC de emergencia + aprobación expedita
- **Tiempo**: 1-3 días
- **Aprobación**: Tech Lead + Product Owner

### 3.2 Niveles de Aprobación

#### 3.2.1 Aprobación Automática
- **Cambios**: Documentación, comentarios, refactoring menor
- **Aprobación**: Tech Lead
- **Tiempo**: 1-2 días

#### 3.2.2 Aprobación Simplificada
- **Cambios**: Mejoras menores, fixes de bugs
- **Aprobación**: Tech Lead + QA Lead
- **Tiempo**: 3-5 días

#### 3.2.3 Aprobación Completa
- **Cambios**: Nuevas funcionalidades, cambios arquitectónicos
- **Aprobación**: CAB completo
- **Tiempo**: 1-2 semanas

## 4. MÉTRICAS Y KPIs

### 4.1 Métricas de Proceso
- **Tiempo promedio de RFC**: 2 semanas
- **Tasa de aprobación**: 85%
- **Tiempo de implementación**: 1 semana
- **Tasa de éxito**: 95%

### 4.2 Métricas de Calidad
- **Tasa de rollback**: 2%
- **Tasa de bugs post-implementación**: 5%
- **Satisfacción del equipo**: 4.2/5
- **Cumplimiento de cronograma**: 90%

### 4.3 Métricas de Eficiencia
- **RFCs procesados por mes**: 20
- **Tiempo promedio de CAB**: 1.5 horas
- **Tasa de re-trabajo**: 10%
- **Costo promedio por RFC**: $500

## 5. HERRAMIENTAS Y PLANTILLAS

### 5.1 Herramientas
- **Jira**: Gestión de RFCs
- **Confluence**: Documentación
- **GitHub**: Control de versiones
- **Slack**: Comunicación
- **Zoom**: Reuniones de CAB

### 5.2 Plantillas
- **RFC Template**: Plantilla estándar de RFC
- **CAB Agenda**: Agenda de reuniones de CAB
- **Impact Analysis**: Plantilla de análisis de impacto
- **Implementation Plan**: Plantilla de plan de implementación
- **Lessons Learned**: Plantilla de lecciones aprendidas

## 6. ESCALACIÓN Y EXCEPCIONES

### 6.1 Proceso de Escalación
1. **Nivel 1**: Analista de GCS
2. **Nivel 2**: Tech Lead
3. **Nivel 3**: Product Owner
4. **Nivel 4**: Director de Proyecto

### 6.2 Excepciones
- **Cambios de emergencia**: Proceso expedito
- **Cambios críticos**: Aprobación inmediata
- **Cambios de seguridad**: Proceso prioritario
- **Cambios regulatorios**: Proceso obligatorio
