# Informe de Pruebas Manuales (BVA) - MVP FleetGuard

Este informe consolida los resultados de la ejecución de 9 casos de prueba manuales basados en la técnica de Análisis de Valores Límite (BVA), cubriendo los flujos críticos del sistema.

## Resumen Ejecutivo
- **Periodo de Ejecución:** 09 de Abril de 2026
- **Ambiente:** Localhost (Frontend: 3000, Backend: Docker)
- **Total Casos:** 9
- **Aprobados:** 9
- **Fallidos:** 0

---

## Set 1: Longitud del VIN (HU-01)
**Regla:** El VIN debe tener exactamente 17 caracteres.

| ID | Valor BVA | Resultado Esperado | Resultado Observado | Estado |
|---|---|---|---|---|
| TC-001 | 16 chars | Rechaza / Botón deshabilitado | El sistema no permite el envío y muestra error. | ✅ |
| TC-002 | 17 chars | Acepta / Registro exitoso | El vehículo se registra correctamente. | ✅ |
| TC-003 | 18 chars | Rechaza / Límite de campo | El campo corta la entrada a 17 caracteres. | ✅ |

### Evidencia Set 1
- [TC-001: Antes del registro](./Set1-VIN_Length/TC-001_before.png)
- [TC-001: Error de validación](./Set1-VIN_Length/TC-001_after.png)
- [TC-002: Antes del registro](./Set1-VIN_Length/TC-002_before.png)
- [TC-002: Registro exitoso](./Set1-VIN_Length/TC-002_after.png)

---

## Set 2: Incremento de Kilometraje (HU-05)
**Regla:** Incremento > 2000 km marca `excessiveIncrement = true`.

| ID | Incremento | Resultado Esperado | Resultado Observado | Estado |
|---|---|---|---|---|
| TC-004 | 1999 km | Sin advertencia | Registro exitoso sin mensajes de alerta. | ✅ |
| TC-005 | 2000 km | Sin advertencia | Registro exitoso sin mensajes (límite estricto >). | ✅ |
| TC-006 | 2001 km | Con advertencia | Se muestra bandera de incremento excesivo. | ✅ |

### Evidencia Set 2
- [TC-004: Registro 1999 km](./Set2-Mileage_Increment/TC-004_after.png)
- [TC-005: Registro 2000 km](./Set2-Mileage_Increment/TC-005_after.png)
- [TC-006: Advertencia Incremento Excesivo](./Set2-Mileage_Increment/TC-006_after.png)

---

## Set 3: Umbral de Alerta de Mantenimiento (HU-11)
**Regla:** Alerta PENDING si `kmRemaining <= 500` (con intervalo de 10k).

| ID | Kilometraje | Resultado Esperado | Resultado Observado | Estado |
|---|---|---|---|---|
| TC-007 | 9499 km | No genera alerta | Sin alertas activas para el vehículo. | ✅ |
| TC-008 | 9500 km | Genera alerta PENDING | Alerta de mantenimiento visible. | ✅ |
| TC-009 | 9501 km | Genera alerta PENDING | Alerta se mantiene activa. | ✅ |

### Evidencia Set 3
- [TC-007: 9499 km - Sin alerta](./Set3-Maintenance_Alerts/TC-007_no_alert.png)
- [TC-008: 9500 km - Alerta Pendiente](./Set3-Maintenance_Alerts/TC-008_alert_pending.png)
- [TC-009: 9501 km - Alerta Persistente](./Set3-Maintenance_Alerts/TC-009_alert_pending.png)

---
**Generado por:** Antigravity AI
**Fecha:** 2026-04-09
