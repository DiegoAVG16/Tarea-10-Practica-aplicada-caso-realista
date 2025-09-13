# ÍNDICES DE CALIDAD (ICs) - UNIANDES Inscripciones & Pagos

## 1. FRONTEND (SPA)

### 1.1 Índices de Rendimiento
- **Tiempo de Carga Inicial**: ≤ 3 segundos
- **First Contentful Paint (FCP)**: ≤ 1.5 segundos
- **Largest Contentful Paint (LCP)**: ≤ 2.5 segundos
- **Cumulative Layout Shift (CLS)**: ≤ 0.1
- **First Input Delay (FID)**: ≤ 100ms

### 1.2 Índices de Funcionalidad
- **Cobertura de Pruebas Unitarias**: ≥ 80%
- **Cobertura de Pruebas de Integración**: ≥ 70%
- **Cobertura de Pruebas E2E**: ≥ 60%
- **Tasa de Bugs Críticos**: ≤ 2%
- **Tasa de Bugs Mayores**: ≤ 5%

### 1.3 Índices de Accesibilidad
- **WCAG 2.1 AA Compliance**: 100%
- **Lighthouse Accessibility Score**: ≥ 90
- **Keyboard Navigation**: 100% funcional
- **Screen Reader Compatibility**: 100%

### 1.4 Índices de Seguridad
- **Vulnerabilidades Críticas**: 0
- **Vulnerabilidades Altas**: ≤ 2
- **Dependencias Desactualizadas**: ≤ 5%
- **OWASP Top 10 Compliance**: 100%

## 2. API (Servicio REST)

### 2.1 Índices de Rendimiento
- **Tiempo de Respuesta Promedio**: ≤ 200ms
- **Tiempo de Respuesta P95**: ≤ 500ms
- **Tiempo de Respuesta P99**: ≤ 1 segundo
- **Throughput**: ≥ 1000 requests/segundo
- **Disponibilidad**: ≥ 99.9%

### 2.2 Índices de Funcionalidad
- **Cobertura de Pruebas Unitarias**: ≥ 85%
- **Cobertura de Pruebas de Integración**: ≥ 75%
- **Cobertura de Pruebas de Carga**: ≥ 60%
- **Tasa de Errores 5xx**: ≤ 0.1%
- **Tasa de Errores 4xx**: ≤ 2%

### 2.3 Índices de Seguridad
- **Autenticación**: 100% de endpoints protegidos
- **Autorización**: 100% de validación de permisos
- **Rate Limiting**: Implementado en 100% de endpoints
- **Validación de Input**: 100% de endpoints
- **Encriptación**: 100% de datos sensibles

### 2.4 Índices de Documentación
- **Cobertura de Swagger/OpenAPI**: 100%
- **Ejemplos de Request/Response**: 100% de endpoints
- **Documentación de Errores**: 100% de códigos de error

## 3. BASE DE DATOS

### 3.1 Índices de Rendimiento
- **Tiempo de Consulta Promedio**: ≤ 100ms
- **Tiempo de Consulta P95**: ≤ 300ms
- **Tiempo de Consulta P99**: ≤ 500ms
- **Uso de CPU**: ≤ 70%
- **Uso de Memoria**: ≤ 80%

### 3.2 Índices de Integridad
- **Integridad Referencial**: 100%
- **Consistencia de Datos**: 100%
- **Backup Completo**: Diario
- **Backup Incremental**: Cada 6 horas
- **RTO (Recovery Time Objective)**: ≤ 4 horas
- **RPO (Recovery Point Objective)**: ≤ 1 hora

### 3.3 Índices de Seguridad
- **Encriptación en Tránsito**: 100%
- **Encriptación en Reposo**: 100%
- **Acceso por Roles**: 100% implementado
- **Auditoría de Accesos**: 100% registrado

## 4. PASARELA DE PAGOS

### 4.1 Índices de Rendimiento
- **Tiempo de Procesamiento de Pago**: ≤ 10 segundos
- **Disponibilidad**: ≥ 99.95%
- **Tasa de Transacciones Exitosas**: ≥ 98%
- **Tiempo de Respuesta de API**: ≤ 2 segundos

### 4.2 Índices de Seguridad
- **PCI DSS Compliance**: 100%
- **Encriptación de Datos Sensibles**: 100%
- **Tokenización**: 100% de datos de tarjetas
- **Logs de Auditoría**: 100% de transacciones

### 4.3 Índices de Funcionalidad
- **Cobertura de Pruebas de Integración**: ≥ 90%
- **Cobertura de Pruebas de Regresión**: ≥ 85%
- **Tasa de Reversiones**: ≤ 1%
- **Tasa de Disputas**: ≤ 0.5%

## 5. DOCUMENTACIÓN

### 5.1 Índices de Completitud
- **Manual de Usuario**: 100% de funcionalidades documentadas
- **API Documentation**: 100% de endpoints documentados
- **Diagramas de Arquitectura**: 100% actualizados
- **Procedimientos de Despliegue**: 100% documentados

### 5.2 Índices de Calidad
- **Revisión Técnica**: 100% de documentos
- **Revisión de Usuario**: 100% de manuales
- **Actualización Post-Release**: ≤ 48 horas
- **Índice de Legibilidad**: ≥ 80%

## 6. ÍNDICES GENERALES DEL PROYECTO

### 6.1 Índices de Entrega
- **Cumplimiento de Fechas de Release**: ≥ 95%
- **Tiempo de Despliegue**: ≤ 30 minutos
- **Tiempo de Rollback**: ≤ 15 minutos
- **Tasa de Releases Exitosos**: ≥ 98%

### 6.2 Índices de Calidad de Código
- **Code Coverage General**: ≥ 80%
- **Duplicación de Código**: ≤ 3%
- **Complejidad Ciclomática**: ≤ 10
- **Deuda Técnica**: ≤ 5%

### 6.3 Índices de Seguridad General
- **Vulnerabilidades Críticas**: 0
- **Vulnerabilidades Altas**: ≤ 5
- **Penetration Testing**: Trimestral
- **Security Audit**: Mensual
