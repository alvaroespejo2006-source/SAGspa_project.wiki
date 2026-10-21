# HU-022 — Reporte de Ventas

> 👤 **Responsable:** Yesid Valencia · 🌿 **Rama:** `feature/HU-022-reporte-ventas` · 🔀 **Merge a develop:** `a5c4b28`

## 📋 Identificación

| Campo              | Valor                                   |
| ------------------ | --------------------------------------- |
| **ID**             | HU-022                                  |
| **Título**         | Reporte de ventas                       |
| **Módulo**         | Reportes                                |
| **Estado**         | ✅ Terminada (en `develop`)              |
| **RF asociado**    | RF-022, RF-023                          |
| **Depende de**     | HU-019 (pedidos completados), HU-023 (ventas de mostrador) |
| **Responsable**    | Yesid Valencia                          |
| **Commits**        | 5                                       |
| **Tests nuevos**   | 6 backend + 3 frontend                  |

---

## 📖 Historia

> **Como** miembro del staff,
> **quiero** ver cuánto se ha vendido en productos en un rango de fechas,
> **para** conocer el desempeño del negocio sin llevar cuentas aparte.

---

## ✅ Criterios de Aceptación

| CA | Criterio | Estado | Cómo se verifica |
| -- | -------- | ------ | ---------------- |
| CA-022.1 | Total vendido, cantidad de pedidos y detalle por producto | ✅ **corregido** (días UTC, fecha de pago) | ambos archivos de test |
| CA-022.2 | Los cancelados no cuentan | ✅ | `hu-022…test.ts` |
| CA-022.3 | Incluye las ventas de mostrador | ✅ **mejorado** (desglose app/mostrador) | ambos archivos de test |

---

## 🛠️ Qué se desarrolló

### 1. 🐞 Los días se cortaban en UTC (CA-022.1)
- **Causa:** el rango iba de `from T00:00Z` a `to T23:59Z`, en hora UTC. Una venta hecha a las **8:00 p.m. del 10** en Colombia queda guardada como las 01:00 UTC del **11**, así que salía en el reporte del 11. Al final de un mes, lo vendido de noche pasaba al mes siguiente.
- **Solución:** nuevo `businessDayRange()` en `be/src/utils/dates.ts`. El rango va de las 00:00 a las 23:59:59 **hora Colombia** (`BUSINESS_TIMEZONE`). Las pruebas cubren una venta a las 8:00 p.m. y otra a las 11:30 p.m. del último día del rango.

### 2. 🐞 Los pedidos se contaban el día en que se hicieron, no el día en que se pagaron
- Un pedido de la app se paga al recogerlo (HU-019). Si un cliente pedía el 30 de marzo y pagaba el 2 de abril, la venta aparecía en **marzo**.
- **Solución:** al cerrar un pedido, `updateOrderStatus` fija `updatedAt`, y el reporte cuenta los pedidos completados por esa fecha. Las ventas de mostrador se cuentan por su fecha de registro.

### 3. Reporte más útil (CA-022.3)
- Muestra cuántas transacciones fueron **de la app** y cuántas **de mostrador**. El detalle por producto va ordenado del que más ingresó al que menos.
- Si la fecha inicial es posterior a la final, responde 422 con un mensaje en español; antes daba un reporte vacío sin explicación.
- La pantalla consulta el mes en curso apenas se abre, y la fecha "Hasta" usa la fecha local. Con `toISOString()`, desde las 7:00 p.m. ya marcaba mañana.

---

## 🧾 Commits

| # | Hash | Tipo | Mensaje | Líneas |
| - | ---- | ---- | ------- | ------ |
| 1 | `c8ce964` | fix | el reporte usa los días de Colombia y cuenta cada pedido el día en que se pagó | +56 −9 |
| 2 | `a126536` | fix | fecha local, consulta al abrir, rango validado y desglose app/mostrador | +59 −11 |
| 3 | `2c4ad18` | test | pruebas del reporte de ventas, incluidos los días de Colombia | +148 |
| 4 | `76f202f` | test | pruebas del reporte de ventas del staff | +82 |
| 5 | `e02d317` | docs | días de Colombia, pedidos por fecha de pago, desglose y rango validado | +14 −4 |

**Autor:** Yesid Valencia `<ysvalenciarejercito@gmail.com>`

---

## 🧪 Pruebas

**Backend — `be/src/tests/hu-022-reporte-ventas.test.ts` (6 tests)**
- suma completados y mostrador, sin cancelados ni pendientes; desglose y orden por ingresos
- **venta a las 8:00 p.m. de Colombia → cuenta en ese día**; venta a las 11:30 p.m. del último día → cuenta en el rango
- **pedido hecho en marzo y pagado en abril → cuenta en abril**; completar desde el staff fija la fecha de pago
- rango al revés → 422; cliente → 403

**Frontend — `fe/src/__tests__/pages/StaffSalesReportPage.test.tsx` (3 tests)**
- consulta al abrir con la fecha local, totales, desglose y productos; rango al revés; sin ventas

---

## 🏁 Definición de Hecho (DoD)

- [x] Criterios verificados · [x] Pruebas en verde · [x] Lint y build · [x] Mergeado a `develop` (`a5c4b28`) · [x] Documentación
- [ ] PR revisado por otro integrante en GitHub (pendiente)
