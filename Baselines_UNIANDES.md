# BASELINES - UNIANDES Inscripciones & Pagos

## 1. BASELINE DE DESARROLLO

### 1.1 Configuración de Infraestructura
- **Servidor de Aplicación**: Docker Container (Node.js 18+)
- **Base de Datos**: PostgreSQL 14+ (Docker)
- **Servidor Web**: Nginx (Docker)
- **Memoria RAM**: 4GB mínimo
- **CPU**: 2 cores mínimo
- **Almacenamiento**: 50GB SSD

### 1.2 Configuración de Aplicación
- **Frontend**: React 18+ con Vite
- **Backend**: Node.js 18+ con Express
- **Base de Datos**: PostgreSQL 14+
- **Cache**: Redis 6+ (opcional)
- **Logs**: Console + File logging

### 1.3 Configuración de Seguridad
- **HTTPS**: Certificado autofirmado
- **CORS**: Configurado para localhost
- **Rate Limiting**: Básico (100 req/min)
- **Autenticación**: JWT con clave de desarrollo
- **Base de Datos**: Sin encriptación

### 1.4 Configuración de Monitoreo
- **Logs**: Nivel DEBUG
- **Métricas**: Básicas (CPU, Memoria)
- **Alertas**: Deshabilitadas
- **Health Checks**: Básicos

### 1.5 Datos de Prueba
- **Usuarios de Prueba**: 10 usuarios
- **Materias**: 20 materias de prueba
- **Transacciones**: Datos simulados
- **Backup**: Manual

## 2. BASELINE DE PREPRODUCCIÓN

### 2.1 Configuración de Infraestructura
- **Servidor de Aplicación**: Docker Container (Node.js 18+)
- **Base de Datos**: PostgreSQL 14+ (Docker)
- **Servidor Web**: Nginx (Docker)
- **Load Balancer**: Nginx
- **Memoria RAM**: 8GB
- **CPU**: 4 cores
- **Almacenamiento**: 100GB SSD

### 2.2 Configuración de Aplicación
- **Frontend**: React 18+ con Vite (Build de producción)
- **Backend**: Node.js 18+ con Express
- **Base de Datos**: PostgreSQL 14+ con replicación
- **Cache**: Redis 6+ (habilitado)
- **Logs**: Structured logging (JSON)

### 2.3 Configuración de Seguridad
- **HTTPS**: Certificado válido (Let's Encrypt)
- **CORS**: Configurado para dominios de preproducción
- **Rate Limiting**: Estricto (50 req/min)
- **Autenticación**: JWT con clave de preproducción
- **Base de Datos**: Encriptación en tránsito

### 2.4 Configuración de Monitoreo
- **Logs**: Nivel INFO
- **Métricas**: Completas (APM)
- **Alertas**: Básicas (CPU > 80%, Memoria > 85%)
- **Health Checks**: Completos
- **Dashboard**: Grafana básico

### 2.5 Datos de Prueba
- **Usuarios de Prueba**: 100 usuarios
- **Materias**: 50 materias reales
- **Transacciones**: Datos de prueba realistas
- **Backup**: Automático diario

## 3. BASELINE DE PRODUCCIÓN

### 3.1 Configuración de Infraestructura
- **Servidor de Aplicación**: Docker Container (Node.js 18+)
- **Base de Datos**: PostgreSQL 14+ (Docker) con replicación
- **Servidor Web**: Nginx (Docker) con SSL termination
- **Load Balancer**: Nginx con health checks
- **CDN**: CloudFlare (opcional)
- **Memoria RAM**: 16GB
- **CPU**: 8 cores
- **Almacenamiento**: 500GB SSD con backup automático

### 3.2 Configuración de Aplicación
- **Frontend**: React 18+ con Vite (Build optimizado)
- **Backend**: Node.js 18+ con Express (Cluster mode)
- **Base de Datos**: PostgreSQL 14+ con replicación maestro-esclavo
- **Cache**: Redis 6+ con cluster
- **Logs**: Structured logging con rotación

### 3.3 Configuración de Seguridad
- **HTTPS**: Certificado SSL válido y renovación automática
- **CORS**: Configurado para dominios de producción
- **Rate Limiting**: Estricto (1000 req/min por IP)
- **Autenticación**: JWT con clave de producción (rotación mensual)
- **Base de Datos**: Encriptación en tránsito y en reposo
- **WAF**: Web Application Firewall habilitado

### 3.4 Configuración de Monitoreo
- **Logs**: Nivel WARN/ERROR
- **Métricas**: Completas (APM, Business metrics)
- **Alertas**: Completas (CPU, Memoria, Errores, Latencia)
- **Health Checks**: Completos con circuit breakers
- **Dashboard**: Grafana completo
- **Uptime Monitoring**: 24/7

### 3.5 Datos de Producción
- **Usuarios**: Escalable (inicialmente 1000+)
- **Materias**: Catálogo completo de la universidad
- **Transacciones**: Datos reales con auditoría completa
- **Backup**: Automático con retención de 30 días

## 4. BASELINE DE VERSIONADO

### 4.1 Estructura de Versiones
- **Formato**: vMAJOR.MINOR.PATCH
- **MAJOR**: Cambios incompatibles (ej: v2.0.0)
- **MINOR**: Nuevas funcionalidades compatibles (ej: v1.1.0)
- **PATCH**: Correcciones de bugs (ej: v1.0.1)

### 4.2 Etiquetado de Releases
- **Release Candidate**: v1.0.0-rc.1
- **Release Final**: v1.0.0
- **Hotfix**: v1.0.1
- **Pre-release**: v1.1.0-alpha.1

### 4.3 Configuración de Git
- **Rama Principal**: main
- **Rama de Desarrollo**: develop
- **Ramas de Feature**: feature/TICKET-123
- **Ramas de Hotfix**: hotfix/TICKET-456
- **Ramas de Release**: release/v1.0.0

## 5. BASELINE DE DESPLIEGUE

### 5.1 Pipeline de CI/CD
- **Trigger**: Push a ramas main/develop
- **Build**: Automático en Docker
- **Tests**: Unitarios, integración, E2E
- **Security Scan**: OWASP, Snyk
- **Deploy**: Automático a preproducción, manual a producción

### 5.2 Configuración de Ambientes
- **Desarrollo**: Auto-deploy en cada push
- **Preproducción**: Deploy automático desde develop
- **Producción**: Deploy manual desde main

### 5.3 Rollback Strategy
- **Desarrollo**: Git revert
- **Preproducción**: Docker rollback
- **Producción**: Blue-green deployment

## 6. BASELINE DE DOCUMENTACIÓN

### 6.1 Documentación Técnica
- **README.md**: Configuración y despliegue
- **API.md**: Documentación de endpoints
- **ARCHITECTURE.md**: Diagramas y decisiones técnicas
- **DEPLOYMENT.md**: Guía de despliegue

### 6.2 Documentación de Usuario
- **USER_MANUAL.md**: Manual de usuario
- **FAQ.md**: Preguntas frecuentes
- **CHANGELOG.md**: Historial de cambios

### 6.3 Documentación de Procesos
- **PROCESSES.md**: Procesos de desarrollo
- **SECURITY.md**: Políticas de seguridad
- **BACKUP.md**: Procedimientos de backup
