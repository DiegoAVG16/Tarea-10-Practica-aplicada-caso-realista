# FLUJO DE CONTROL DE CAMBIOS - UNIANDES Inscripciones & Pagos

## 1. ESTRUCTURA DE RAMAS

### 1.1 Ramas Principales
- **`main`**: Rama de producción, siempre estable
- **`develop`**: Rama de desarrollo, integración de features

### 1.2 Ramas de Soporte
- **`feature/*`**: Nuevas funcionalidades
- **`hotfix/*`**: Correcciones urgentes en producción
- **`release/*`**: Preparación de releases
- **`bugfix/*`**: Corrección de bugs en desarrollo

### 1.3 Convención de Nombres
- **Feature**: `feature/TICKET-123-descripcion-corta`
- **Hotfix**: `hotfix/TICKET-456-descripcion-corta`
- **Release**: `release/v1.2.0`
- **Bugfix**: `bugfix/TICKET-789-descripcion-corta`

## 2. FLUJO DE DESARROLLO

### 2.1 Desarrollo de Features

#### 2.1.1 Creación de Feature
```bash
# 1. Crear rama desde develop
git checkout develop
git pull origin develop
git checkout -b feature/TICKET-123-inscripcion-materias

# 2. Trabajar en la feature
git add .
git commit -m "feat: implementar inscripción de materias"
git push origin feature/TICKET-123-inscripcion-materias
```

#### 2.1.2 Integración de Feature
```bash
# 1. Crear Pull Request a develop
# 2. Code Review obligatorio
# 3. Tests automáticos deben pasar
# 4. Merge después de aprobación

# 5. Limpiar rama local
git checkout develop
git pull origin develop
git branch -d feature/TICKET-123-inscripcion-materias
```

### 2.2 Preparación de Release

#### 2.2.1 Creación de Release
```bash
# 1. Crear rama de release desde develop
git checkout develop
git pull origin develop
git checkout -b release/v1.2.0

# 2. Actualizar versiones y changelog
# 3. Commit de preparación
git add .
git commit -m "chore: preparar release v1.2.0"
git push origin release/v1.2.0
```

#### 2.2.2 Finalización de Release
```bash
# 1. Merge a main
git checkout main
git pull origin main
git merge --no-ff release/v1.2.0
git tag -a v1.2.0 -m "Release version v1.2.0"
git push origin main --tags

# 2. Merge a develop
git checkout develop
git merge --no-ff release/v1.2.0
git push origin develop

# 3. Eliminar rama de release
git branch -d release/v1.2.0
git push origin --delete release/v1.2.0
```

### 2.3 Hotfixes en Producción

#### 2.3.1 Creación de Hotfix
```bash
# 1. Crear rama desde main
git checkout main
git pull origin main
git checkout -b hotfix/TICKET-456-fix-payment-error

# 2. Implementar fix
git add .
git commit -m "fix: corregir error en procesamiento de pagos"
git push origin hotfix/TICKET-456-fix-payment-error
```

#### 2.3.2 Finalización de Hotfix
```bash
# 1. Merge a main
git checkout main
git merge --no-ff hotfix/TICKET-456-fix-payment-error
git tag -a v1.2.1 -m "Hotfix version v1.2.1"
git push origin main --tags

# 2. Merge a develop
git checkout develop
git merge --no-ff hotfix/TICKET-456-fix-payment-error
git push origin develop

# 3. Eliminar rama de hotfix
git branch -d hotfix/TICKET-456-fix-payment-error
git push origin --delete hotfix/TICKET-456-fix-payment-error
```

## 3. PROCESO DE CODE REVIEW

### 3.1 Requisitos de Pull Request

#### 3.1.1 Información Obligatoria
- **Título**: Descriptivo y claro
- **Descripción**: Contexto, cambios, testing
- **Tickets**: Referencias a Jira/Trello
- **Screenshots**: Para cambios de UI
- **Checklist**: Criterios de revisión

#### 3.1.2 Template de Pull Request
```markdown
## Descripción
Breve descripción de los cambios realizados.

## Tipo de Cambio
- [ ] Bug fix
- [ ] Nueva funcionalidad
- [ ] Breaking change
- [ ] Documentación

## Tickets Relacionados
- Closes #123
- Relates to #456

## Testing
- [ ] Tests unitarios pasando
- [ ] Tests de integración pasando
- [ ] Tests E2E pasando
- [ ] Pruebas manuales completadas

## Screenshots (si aplica)
[Agregar screenshots aquí]

## Checklist
- [ ] Código revisado por mí mismo
- [ ] Documentación actualizada
- [ ] Tests agregados/actualizados
- [ ] No breaking changes
```

### 3.2 Proceso de Revisión

#### 3.2.1 Asignación de Revisores
- **Desarrollador Senior**: Revisión técnica obligatoria
- **QA Engineer**: Revisión de testing
- **DevOps Engineer**: Revisión de infraestructura (si aplica)
- **Product Owner**: Revisión de funcionalidad (si aplica)

#### 3.2.2 Criterios de Aprobación
- **Mínimo 2 aprobaciones** para features
- **Mínimo 1 aprobación** para hotfixes
- **Todos los tests** deben pasar
- **Code coverage** no debe disminuir
- **Security scan** sin vulnerabilidades críticas

### 3.3 Reglas de Merge

#### 3.3.1 Estrategia de Merge
- **Squash and merge**: Para features
- **Merge commit**: Para releases
- **Rebase and merge**: Para hotfixes

#### 3.3.2 Protección de Ramas
- **main**: Protegida, requiere PR
- **develop**: Protegida, requiere PR
- **release/***: Protegida, requiere PR

## 4. AUTOMATIZACIÓN

### 4.1 GitHub Actions / CI/CD

#### 4.1.1 Workflow de Feature
```yaml
name: Feature CI
on:
  pull_request:
    branches: [develop]
    types: [opened, synchronize]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'
      - name: Install dependencies
        run: npm ci
      - name: Run tests
        run: npm test
      - name: Run linting
        run: npm run lint
      - name: Run security scan
        run: npm audit
```

#### 4.1.2 Workflow de Release
```yaml
name: Release CI
on:
  push:
    branches: [main]
    tags: ['v*']

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Deploy to production
        run: |
          # Deploy logic here
          echo "Deploying to production"
```

### 4.2 Hooks de Git

#### 4.2.1 Pre-commit Hook
```bash
#!/bin/sh
# Pre-commit hook
npm run lint
npm run test
npm run build
```

#### 4.2.2 Commit-msg Hook
```bash
#!/bin/sh
# Commit message validation
commit_regex='^(feat|fix|docs|style|refactor|test|chore)(\(.+\))?: .{1,50}'

if ! grep -qE "$commit_regex" "$1"; then
    echo "Invalid commit message format!"
    exit 1
fi
```

## 5. GESTIÓN DE VERSIONES

### 5.1 Semantic Versioning

#### 5.1.1 Estructura de Versión
- **MAJOR**: Cambios incompatibles (v2.0.0)
- **MINOR**: Nuevas funcionalidades compatibles (v1.1.0)
- **PATCH**: Correcciones de bugs (v1.0.1)

#### 5.1.2 Pre-release Versions
- **Alpha**: v1.1.0-alpha.1
- **Beta**: v1.1.0-beta.1
- **Release Candidate**: v1.1.0-rc.1

### 5.2 Changelog

#### 5.2.1 Formato de Changelog
```markdown
# Changelog

## [1.2.0] - 2024-01-15

### Added
- Nueva funcionalidad de inscripción de materias
- Sistema de notificaciones por email

### Changed
- Mejorado el rendimiento de la API
- Actualizada la interfaz de usuario

### Fixed
- Corregido error en procesamiento de pagos
- Solucionado problema de carga de datos

### Security
- Actualizadas dependencias vulnerables
- Mejorada validación de entrada
```

## 6. PROCESO DE RELEASE

### 6.1 Release Quincenal

#### 6.1.1 Planificación (Semana 1)
- **Lunes**: Planning meeting
- **Martes-Jueves**: Desarrollo
- **Viernes**: Code freeze

#### 6.1.2 Preparación (Semana 2)
- **Lunes**: Testing y bug fixes
- **Martes**: Code review final
- **Miércoles**: Release candidate
- **Jueves**: Auditoría y aprobación
- **Viernes**: Release a producción

### 6.2 Release de Emergencia

#### 6.2.1 Proceso de Hotfix
1. **Identificación** del problema crítico
2. **Creación** de rama hotfix
3. **Implementación** de la corrección
4. **Testing** rápido pero exhaustivo
5. **Aprobación** de emergencia
6. **Deploy** inmediato a producción

## 7. MÉTRICAS Y MONITOREO

### 7.1 Métricas de Desarrollo
- **Tiempo promedio de PR**: ≤ 2 días
- **Tasa de aprobación**: ≥ 95%
- **Tiempo de merge**: ≤ 1 hora
- **Tasa de rollback**: ≤ 2%

### 7.2 Métricas de Calidad
- **Code coverage**: ≥ 80%
- **Tasa de bugs**: ≤ 5%
- **Tiempo de resolución**: ≤ 4 horas
- **Satisfacción del equipo**: ≥ 4.0/5

## 8. HERRAMIENTAS Y CONFIGURACIÓN

### 8.1 Herramientas Requeridas
- **Git**: Control de versiones
- **GitHub**: Repositorio remoto
- **GitHub Actions**: CI/CD
- **SonarQube**: Análisis de código
- **Snyk**: Security scanning

### 8.2 Configuración del Repositorio
- **Branch protection**: main, develop
- **Required status checks**: Tests, linting, security
- **Required reviews**: 2 aprobaciones
- **Dismiss stale reviews**: Habilitado
- **Restrict pushes**: Solo admins
