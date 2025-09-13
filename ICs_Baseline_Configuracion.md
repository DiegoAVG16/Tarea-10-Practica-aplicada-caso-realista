# ÍTEMS DE CONFIGURACIÓN (ICs) Y BASELINE INICIAL - UNIANDES Inscripciones & Pagos

## 1. IDENTIFICACIÓN DE ÍTEMS DE CONFIGURACIÓN (ICs)

### 1.1 Frontend (SPA) - React Application

#### 1.1.1 Código Fuente
- **IC-FE-001**: `src/components/` - Componentes React
- **IC-FE-002**: `src/pages/` - Páginas de la aplicación
- **IC-FE-003**: `src/services/` - Servicios y APIs
- **IC-FE-004**: `src/utils/` - Utilidades y helpers
- **IC-FE-005**: `src/hooks/` - Custom hooks
- **IC-FE-006**: `src/context/` - Context providers
- **IC-FE-007**: `src/types/` - Definiciones TypeScript
- **IC-FE-008**: `src/constants/` - Constantes de la aplicación

#### 1.1.2 Configuración
- **IC-FE-009**: `package.json` - Dependencias y scripts
- **IC-FE-010**: `vite.config.ts` - Configuración de Vite
- **IC-FE-011**: `tsconfig.json` - Configuración TypeScript
- **IC-FE-012**: `tailwind.config.js` - Configuración de estilos
- **IC-FE-013**: `.env` - Variables de entorno
- **IC-FE-014**: `public/` - Assets estáticos

#### 1.1.3 Testing
- **IC-FE-015**: `src/__tests__/` - Tests unitarios
- **IC-FE-016**: `cypress/` - Tests E2E
- **IC-FE-017**: `jest.config.js` - Configuración Jest
- **IC-FE-018**: `cypress.config.js` - Configuración Cypress

### 1.2 Backend (API REST) - Node.js Application

#### 1.2.1 Código Fuente
- **IC-BE-001**: `src/controllers/` - Controladores de rutas
- **IC-BE-002**: `src/services/` - Lógica de negocio
- **IC-BE-003**: `src/models/` - Modelos de datos
- **IC-BE-004**: `src/routes/` - Definición de rutas
- **IC-BE-005**: `src/middleware/` - Middleware personalizado
- **IC-BE-006**: `src/utils/` - Utilidades del servidor
- **IC-BE-007**: `src/validators/` - Validadores de entrada
- **IC-BE-008**: `src/config/` - Configuración de la aplicación

#### 1.2.2 Configuración
- **IC-BE-009**: `package.json` - Dependencias y scripts
- **IC-BE-010**: `app.js` - Punto de entrada principal
- **IC-BE-011**: `server.js` - Configuración del servidor
- **IC-BE-012**: `.env` - Variables de entorno
- **IC-BE-013**: `dockerfile` - Configuración Docker
- **IC-BE-014**: `docker-compose.yml` - Orquestación de contenedores

#### 1.2.3 Testing
- **IC-BE-015**: `tests/unit/` - Tests unitarios
- **IC-BE-016**: `tests/integration/` - Tests de integración
- **IC-BE-017**: `tests/e2e/` - Tests end-to-end
- **IC-BE-018**: `jest.config.js` - Configuración Jest

### 1.3 Base de Datos - PostgreSQL

#### 1.3.1 Esquemas y Estructura
- **IC-DB-001**: `migrations/` - Scripts de migración
- **IC-DB-002**: `seeds/` - Datos de prueba
- **IC-DB-003**: `schemas/` - Definiciones de esquemas
- **IC-DB-004**: `indexes/` - Definiciones de índices
- **IC-DB-005**: `functions/` - Funciones almacenadas
- **IC-DB-006**: `triggers/` - Triggers de base de datos

#### 1.3.2 Configuración
- **IC-DB-007**: `postgresql.conf` - Configuración PostgreSQL
- **IC-DB-008**: `pg_hba.conf` - Configuración de autenticación
- **IC-DB-009**: `init.sql` - Script de inicialización
- **IC-DB-010**: `backup/` - Scripts de respaldo

### 1.4 Pasarela de Pagos

#### 1.4.1 Código Fuente
- **IC-PG-001**: `src/payment/` - Lógica de pagos
- **IC-PG-002**: `src/gateways/` - Integración con gateways
- **IC-PG-003**: `src/webhooks/` - Manejo de webhooks
- **IC-PG-004**: `src/encryption/` - Cifrado de datos sensibles

#### 1.4.2 Configuración
- **IC-PG-005**: `payment.config.js` - Configuración de pagos
- **IC-PG-006**: `certificates/` - Certificados SSL
- **IC-PG-007**: `keys/` - Claves de cifrado

### 1.5 Infraestructura y DevOps

#### 1.5.1 Configuración de Servidores
- **IC-INF-001**: `nginx.conf` - Configuración Nginx
- **IC-INF-002**: `ssl/` - Certificados SSL
- **IC-INF-003**: `monitoring/` - Configuración de monitoreo
- **IC-INF-004**: `logs/` - Configuración de logging

#### 1.5.2 CI/CD
- **IC-INF-005**: `.github/workflows/` - GitHub Actions
- **IC-INF-006**: `scripts/deploy/` - Scripts de despliegue
- **IC-INF-007**: `scripts/backup/` - Scripts de respaldo
- **IC-INF-008**: `scripts/monitoring/` - Scripts de monitoreo

### 1.6 Documentación

#### 1.6.1 Documentación Técnica
- **IC-DOC-001**: `docs/api/` - Documentación de API
- **IC-DOC-002**: `docs/architecture/` - Documentación de arquitectura
- **IC-DOC-003**: `docs/deployment/` - Guías de despliegue
- **IC-DOC-004**: `docs/development/` - Guías de desarrollo

#### 1.6.2 Documentación de Usuario
- **IC-DOC-005**: `docs/user/` - Manual de usuario
- **IC-DOC-006**: `docs/admin/` - Manual de administrador
- **IC-DOC-007**: `docs/faq/` - Preguntas frecuentes

## 2. CONVENCIÓN DE NOMBRES Y ETIQUETAS

### 2.1 Convención de Nombres de ICs

#### 2.1.1 Formato General
```
IC-{COMPONENTE}-{NUMERO}
```

#### 2.1.2 Componentes
- **FE**: Frontend
- **BE**: Backend
- **DB**: Base de Datos
- **PG**: Pasarela de Pagos
- **INF**: Infraestructura
- **DOC**: Documentación

#### 2.1.3 Ejemplos
- `IC-FE-001` - Componentes React
- `IC-BE-015` - Tests unitarios Backend
- `IC-DB-003` - Esquemas de base de datos
- `IC-PG-005` - Configuración de pagos
- `IC-INF-001` - Configuración Nginx
- `IC-DOC-001` - Documentación de API

### 2.2 Convención de Etiquetas Git

#### 2.2.1 Versiones de Release
```
v{MAJOR}.{MINOR}.{PATCH}
```

#### 2.2.2 Versiones de Desarrollo
```
v{MAJOR}.{MINOR}.{PATCH}-{TYPE}.{NUMBER}
```

#### 2.2.3 Tipos de Desarrollo
- **alpha**: Versión alfa
- **beta**: Versión beta
- **rc**: Release candidate

#### 2.2.4 Ejemplos
- `v1.0.0` - Release estable
- `v1.1.0-alpha.1` - Primera versión alfa
- `v1.1.0-beta.2` - Segunda versión beta
- `v1.1.0-rc.1` - Primer release candidate

### 2.3 Convención de Nomenclatura de Artefactos

#### 2.3.1 Imágenes Docker
```
uniandes-{componente}:{version}
```

#### 2.3.2 Archivos de Configuración
```
{componente}.{environment}.{extension}
```

#### 2.3.3 Scripts
```
{accion}-{componente}.{extension}
```

#### 2.3.4 Ejemplos
- `uniandes-frontend:v1.2.0`
- `uniandes-backend:v1.2.0`
- `frontend.prod.js`
- `backend.dev.js`
- `deploy-frontend.sh`
- `backup-database.sh`

## 3. DEFINICIÓN DE LÍNEA BASE BL-1

### 3.1 Información General
- **ID**: BL-1
- **Nombre**: Baseline Inicial - Funcionalidad Core
- **Fecha**: 15 de Enero de 2024
- **Versión**: v1.0.0
- **Estado**: Congelado

### 3.2 ICs Incluidos en BL-1

#### 3.2.1 Frontend (SPA)
- **IC-FE-001**: Componentes React básicos
- **IC-FE-002**: Páginas principales (Login, Dashboard, Inscripciones)
- **IC-FE-003**: Servicios de API
- **IC-FE-009**: Configuración básica de Vite
- **IC-FE-010**: Configuración TypeScript
- **IC-FE-011**: Configuración de estilos

#### 3.2.2 Backend (API REST)
- **IC-BE-001**: Controladores de autenticación
- **IC-BE-002**: Servicios de inscripciones
- **IC-BE-003**: Modelos de usuario y materia
- **IC-BE-004**: Rutas principales
- **IC-BE-009**: Configuración básica de Express
- **IC-BE-010**: Punto de entrada principal

#### 3.2.3 Base de Datos
- **IC-DB-001**: Migraciones iniciales
- **IC-DB-003**: Esquemas de usuario y materia
- **IC-DB-004**: Índices básicos
- **IC-DB-009**: Script de inicialización

#### 3.2.4 Pasarela de Pagos
- **IC-PG-001**: Lógica básica de pagos
- **IC-PG-002**: Integración con gateway de prueba
- **IC-PG-005**: Configuración de pagos

#### 3.2.5 Infraestructura
- **IC-INF-001**: Configuración básica de Nginx
- **IC-INF-005**: Workflow básico de CI/CD
- **IC-INF-006**: Scripts de despliegue básicos

#### 3.2.6 Documentación
- **IC-DOC-001**: Documentación básica de API
- **IC-DOC-005**: Manual de usuario básico

### 3.3 Estado de Congelación

#### 3.3.1 Funcionalidades Congeladas
- **Autenticación**: Login/logout básico
- **Inscripciones**: Inscripción de materias
- **Pagos**: Procesamiento básico de pagos
- **Dashboard**: Panel básico de usuario

#### 3.3.2 Configuraciones Congeladas
- **Base de datos**: Esquema inicial
- **API**: Endpoints básicos
- **Frontend**: Componentes principales
- **Infraestructura**: Configuración mínima

#### 3.3.3 Restricciones
- **No modificaciones** sin RFC aprobado
- **No cambios** en esquema de base de datos
- **No cambios** en API pública
- **No cambios** en flujo de autenticación

### 3.4 Criterios de Congelación

#### 3.4.1 Funcionalidad
- **100% de funcionalidades core** implementadas
- **Tests unitarios** ≥ 80% de cobertura
- **Tests de integración** ≥ 70% de cobertura
- **0 bugs críticos** pendientes

#### 3.4.2 Calidad
- **Code review** completado
- **Security scan** sin vulnerabilidades críticas
- **Performance** dentro de límites aceptables
- **Documentación** básica completa

#### 3.4.3 Infraestructura
- **Deploy** exitoso en preproducción
- **Health checks** funcionando
- **Monitoring** básico configurado
- **Backup** funcionando

### 3.5 Proceso de Descongelación

#### 3.5.1 Requisitos
- **RFC** aprobado por CAB
- **Impact analysis** completado
- **Testing** exhaustivo
- **Rollback plan** preparado

#### 3.5.2 Pasos
1. **Crear** nueva rama desde BL-1
2. **Implementar** cambios aprobados
3. **Testing** completo
4. **Code review** obligatorio
5. **Aprobación** final
6. **Crear** nueva baseline BL-2

## 4. CONTROL DE VERSIONES DE ICs

### 4.1 Versionado de ICs

#### 4.1.1 Formato
```
IC-{COMPONENTE}-{NUMERO}-v{MAJOR}.{MINOR}.{PATCH}
```

#### 4.1.2 Ejemplos
- `IC-FE-001-v1.0.0` - Primera versión de componentes
- `IC-BE-015-v1.1.0` - Segunda versión de tests backend
- `IC-DB-003-v2.0.0` - Tercera versión de esquemas

### 4.2 Trazabilidad de Cambios

#### 4.2.1 Registro de Cambios
- **Fecha**: Timestamp del cambio
- **Autor**: Desarrollador responsable
- **RFC**: Número de RFC asociado
- **Descripción**: Descripción del cambio
- **Impacto**: Análisis de impacto

#### 4.2.2 Ejemplo de Registro
```
IC-FE-001-v1.1.0
Fecha: 2024-01-15 14:30:00
Autor: Juan Pérez
RFC: RFC-001
Descripción: Agregado componente de notificaciones
Impacto: Bajo - Nuevo componente sin dependencias
```

### 4.3 Dependencias entre ICs

#### 4.3.1 Mapeo de Dependencias
- **IC-FE-003** depende de **IC-BE-004**
- **IC-BE-003** depende de **IC-DB-003**
- **IC-PG-001** depende de **IC-BE-002**
- **IC-INF-005** depende de todos los ICs de código

#### 4.3.2 Matriz de Dependencias
| IC | Depende de | Impacto |
|----|------------|---------|
| IC-FE-003 | IC-BE-004 | Alto |
| IC-BE-003 | IC-DB-003 | Alto |
| IC-PG-001 | IC-BE-002 | Medio |
| IC-INF-005 | Todos | Crítico |

## 5. HERRAMIENTAS DE GESTIÓN DE ICs

### 5.1 Herramientas Recomendadas
- **Git**: Control de versiones
- **GitHub**: Repositorio central
- **GitHub Issues**: Seguimiento de cambios
- **GitHub Projects**: Gestión de ICs
- **Confluence**: Documentación de ICs

### 5.2 Proceso de Actualización de ICs

#### 5.2.1 Identificación
1. **Análisis** de cambio requerido
2. **Identificación** de ICs afectados
3. **Evaluación** de dependencias
4. **Creación** de RFC

#### 5.2.2 Implementación
1. **Aprobación** de RFC
2. **Creación** de rama de desarrollo
3. **Implementación** de cambios
4. **Testing** exhaustivo
5. **Code review** obligatorio

#### 5.2.3 Liberación
1. **Merge** a rama principal
2. **Tagging** de nueva versión
3. **Actualización** de baseline
4. **Notificación** a stakeholders
5. **Documentación** de cambios

