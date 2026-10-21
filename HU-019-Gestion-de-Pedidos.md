# HU-019 — Gestión de Pedidos

> 👤 **Responsable:** Juan Rodriguez · 🌿 **Rama:** `feature/HU-019-gestion-pedidos` · 🔀 **Merge a develop:** `27ea899`

## 📋 Identificación

| Campo              | Valor                                   |
| ------------------ | --------------------------------------- |
| **ID**             | HU-019                                  |
| **Título**         | Gestión de pedidos                      |
| **Módulo**         | Panel del staff                         |
| **Estado**         | ✅ Terminada (en `develop`)              |
| **RF asociado**    | RF-019                                  |
| **Depende de**     | HU-016 (el cliente confirma el pedido)  |
| **Responsable**    | Juan Rodriguez                          |
| **Commits**        | 6                                       |
| **Tests nuevos**   | 6 backend + 4 frontend                  |

---

## 📖 Historia

> **Como** miembro del staff,
> **quiero** ver los pedidos de productos pendientes de recoger y marcarlos como pagados/entregados,
> **para** llevar el control de qué se apartó y qué ya se cobró.

---

## ✅ Criterios de Aceptación

| CA | Criterio | Estado | Cómo se verifica |
| -- | -------- | ------ | ---------------- |
| CA-019.1 | Pendientes con cliente, productos, cantidades y total | ✅ **mejorado** (lista por estado) | ambos archivos de test |
| CA-019.2 | Completado con el pago registrado | ✅ | ambos archivos de test |
| CA-019.3 | Cancelar devuelve el stock reservado | ✅ **corregido** (stock devuelto varias veces) | ambos archivos de test |

---

## 🛠️ Qué se desarrolló

### 1. 🐞 Cancelar al mismo tiempo devolvía el stock varias veces (CA-019.3)
- **Causa:** `updateOrderStatus` leía el pedido, comprobaba que estuviera pendiente, **devolvía el stock** y al final lo cerraba. Si dos personas del staff cancelaban el mismo pedido casi a la vez, las dos pasaban la revisión y las dos devolvían las unidades.
- **Evidencia:** en un pedido de 2 unidades con stock 5 → 3, al cancelarlo **20 veces a la vez** con el código anterior, el stock quedó en **7 en una corrida y en 23 en otra**, cuando debía volver a 5. Con 5 cancelaciones el bug a veces no aparecía, así que la prueba usa 20.
- **Solución:** el pedido se cierra **primero** con un `UPDATE … WHERE status = 'pending'`. Solo la petición que lo cierra devuelve el stock; las demás reciben *"Este pedido ya está cancelado y no se puede modificar."* (`ORDER_FINAL_STATE`).

### 2. Listar "por estado" (CA-019.1)
- La HU dice *"Lista los pedidos por estado"*, pero el endpoint solo devolvía los pendientes. Ahora `GET /staff/orders?status=pending|completed|cancelled` (por defecto `pending`), y la pantalla tiene pestañas **Pendientes · Completados · Cancelados**. En las dos últimas no hay botones.

### 3. Pantalla
- Cada pedido muestra la **fecha** y si está **pagado**.
- Cancelar pide confirmación (*"¿Cancelar el pedido de Ana Ríos? El stock volverá a estar disponible."*) y cada acción muestra un mensaje de resultado.
- Estados en masculino: *Completado / Cancelado*, como en "Mis pedidos" (HU-016).
- La HU decía `PUT /api/v1/orders/:id`; el real es `/api/v1/staff/orders/:id`. Se corrigió.

---

## 🧾 Commits

| # | Hash | Tipo | Mensaje | Líneas |
| - | ---- | ---- | ------- | ------ |
| 1 | `287cf95` | fix | cerrar el pedido de forma atómica para no devolver el stock dos veces | +19 −11 |
| 2 | `7b04f7c` | feat | listar los pedidos del staff por estado con `?status=` | +24 −6 |
| 3 | `4ec0f5a` | feat | pedidos por estado, fecha del pedido y confirmación al cancelar | +136 −43 |
| 4 | `145f9ef` | test | pruebas de la gestión de pedidos, incluidas cancelaciones simultáneas | +118 |
| 5 | `d65dc74` | test | pruebas de los pedidos del staff por estado | +87 |
| 6 | `aa8bf3c` | docs | pedidos por estado, cierre atómico, mensajes y ruta real | +13 −6 |

**Autor:** Juan Rodriguez `<wikimrpikels@gmail.com>`

---

## 🧪 Pruebas

**Backend — `be/src/tests/hu-019-gestion-pedidos.test.ts` (6 tests)**
- pendientes con cliente, productos y total; completar → `paid` y pasa a la lista de completados
- cancelar → stock 3 → 5 y pasa a cancelados
- **20 cancelaciones simultáneas → solo 1 se aplica y el stock queda en 5**
- un pedido cerrado no se mueve (mensaje en español y stock intacto); filtro inválido → 422; cliente → 403

**Frontend — `fe/src/__tests__/pages/StaffOrdersPage.test.tsx` (4 tests)**
- datos del pedido pendiente; completar con mensaje; cancelar con confirmación; pestaña de completados sin botones

---

## 📂 Archivos involucrados

| Capa | Archivo | Cambio |
| ---- | ------- | ------ |
| BE | `be/src/modules/orders/orders.service.ts` | ✏️ cierre atómico, 🆕 `listOrdersByStatus` |
| BE | `be/src/modules/orders/orders.controller.ts` | ✏️ `?status=` |
| BE | `be/src/tests/hu-019-gestion-pedidos.test.ts` | 🆕 |
| FE | `fe/src/pages/staff/StaffOrdersPage.tsx` | ✏️ pestañas, fecha, confirmación, mensajes |
| FE | `fe/src/api/orders.ts` | ✏️ `listOrdersByStatus` |
| FE | `fe/src/__tests__/pages/StaffOrdersPage.test.tsx` | 🆕 |
| Docs | `HU-019…md`, `RF-019…md` | ✏️ |

---

## 🏁 Definición de Hecho (DoD)

- [x] Criterios verificados · [x] Pruebas en verde · [x] Lint y build · [x] Mergeado a `develop` (`27ea899`) · [x] Documentación
- [ ] PR revisado por otro integrante en GitHub (pendiente)
