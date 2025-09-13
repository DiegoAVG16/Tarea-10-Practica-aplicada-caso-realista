# PLANTILLA CSA (CRITERIOS DE SALIDA DE AUDITORÍA) - UNIANDES Inscripciones & Pagos

## INFORMACIÓN GENERAL
- **Release**: v1.2.0
- **Fecha**: 15 de Enero de 2024
- **Auditor**: ________________
- **Tipo de Auditoría**: [ ] Rápida (15 min) [ ] Completa (30 min) [ ] Emergencia (10 min)
- **Ambiente**: [ ] Desarrollo [ ] Preproducción [ ] Producción

## VERSIONES LIBERADAS
| Componente | Versión Anterior | Versión Nueva | Cambios |
|------------|------------------|---------------|---------|
| Frontend | v1.1.0 | v1.2.0 | +5 features, +2 fixes |
| Backend | v1.1.0 | v1.2.0 | +3 endpoints, +1 fix |
| Base de Datos | v1.1.0 | v1.2.0 | +2 tablas, +1 índice |
| Pasarela | v1.1.0 | v1.2.0 | +1 gateway, +1 fix |

## CAMBIOS APROBADOS VS. IMPLEMENTADOS
| RFC | Descripción | Estado | ICs Afectados |
|-----|-------------|--------|---------------|
| RFC-001 | Inscripción de materias | ✅ Implementado | IC-FE-002, IC-BE-002 |
| RFC-002 | Notificaciones email | ✅ Implementado | IC-FE-001, IC-BE-001 |
| RFC-003 | Reportes de inscripciones | ✅ Implementado | IC-FE-002, IC-BE-002 |
| RFC-004 | Dashboard admin | ✅ Implementado | IC-FE-002, IC-BE-001 |
| RFC-005 | Fix validación fechas | ✅ Implementado | IC-BE-003 |

## ICs AFECTADOS POR RELEASE
### Frontend (5 ICs)
- **IC-FE-001**: Componentes React - v1.2.0
- **IC-FE-002**: Páginas - v1.2.0
- **IC-FE-003**: Servicios API - v1.2.0
- **IC-FE-009**: Configuración - v1.2.0
- **IC-FE-015**: Tests - v1.2.0

### Backend (4 ICs)
- **IC-BE-001**: Controladores - v1.2.0
- **IC-BE-002**: Servicios - v1.2.0
- **IC-BE-003**: Modelos - v1.2.0
- **IC-BE-015**: Tests - v1.2.0

### Base de Datos (2 ICs)
- **IC-DB-001**: Migraciones - v1.2.0
- **IC-DB-003**: Esquemas - v1.2.0

## ESTADO DE BASELINES
| Baseline | Estado | Fecha Congelación | ICs Incluidos |
|----------|--------|-------------------|---------------|
| BL-1 | ✅ Congelado | 15/01/2024 | 25 ICs |
| BL-2 | 🔄 En Desarrollo | - | 32 ICs (estimado) |

## CRITERIOS DE CALIDAD
### Seguridad (Obligatorio)
- [ ] 0 vulnerabilidades críticas
- [ ] ≤ 2 vulnerabilidades altas
- [ ] Security scan ejecutado
- [ ] HTTPS funcionando
- [ ] Autenticación implementada

### Funcionalidad (Obligatorio)
- [ ] 100% features completadas
- [ ] 0 bugs críticos
- [ ] Tests de regresión pasando
- [ ] Smoke tests pasando
- [ ] Core features funcionando

### Rendimiento (Recomendado)
- [ ] Load time ≤ 3s
- [ ] API response ≤ 200ms
- [ ] Memory usage ≤ 80%
- [ ] CPU usage ≤ 70%
- [ ] Bundle size optimizado

### Calidad de Código (Recomendado)
- [ ] Code coverage ≥ 80%
- [ ] Linting sin errores
- [ ] Code review completado
- [ ] Duplication ≤ 3%
- [ ] Complexity ≤ 10

## MÉTRICAS DE RELEASE
| Métrica | Valor | Límite | Estado |
|---------|-------|--------|--------|
| Code Coverage | 85% | ≥ 80% | ✅ |
| Build Time | 8 min | ≤ 15 min | ✅ |
| Test Execution | 12 min | ≤ 20 min | ✅ |
| Security Score | 95/100 | ≥ 90 | ✅ |
| Performance Score | 88/100 | ≥ 85 | ✅ |

## PROBLEMAS IDENTIFICADOS
| Severidad | Descripción | IC Afectado | Plan de Acción |
|-----------|-------------|-------------|----------------|
| Baja | Dependencia desactualizada | IC-FE-009 | Actualizar en próximo sprint |
| Media | Performance en consultas | IC-DB-003 | Optimizar en BL-2 |

## DECISIÓN DE AUDITORÍA
- [ ] ✅ **APROBADO** - Release puede proceder
- [ ] ⚠️ **APROBADO CON OBSERVACIONES** - Release procede con condiciones
- [ ] ❌ **RECHAZADO** - Release bloqueado, requiere correcciones

## OBSERVACIONES
- Release cumple con todos los criterios obligatorios
- Performance mejorada 15% respecto a versión anterior
- No se detectaron problemas críticos
- Recomendación: Actualizar dependencias en próximo sprint

## FIRMAS
- **Auditor**: _________________ Fecha: _________
- **QA Lead**: _________________ Fecha: _________
- **Tech Lead**: ________________ Fecha: _________

---
**Próxima Auditoría**: 29 de Enero de 2024  
**Destinatarios**: PO, Líderes Técnicos, Equipo de Desarrollo  
**Periodicidad**: Quincenal
