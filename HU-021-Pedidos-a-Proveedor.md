# HU-021 — Pedidos a Proveedor

> 👤 **Responsable:** Alvaro Espejo · 🌿 **Rama:** `feature/HU-021-pedidos-proveedor` · 🔀 **Merge a develop:** `749e209`

## 📋 Identificación

| Campo              | Valor                                   |
| ------------------ | --------------------------------------- |
| **ID**             | HU-021                                  |
| **Título**         | Pedidos a proveedor                     |
| **Módulo**         | Inventario                              |
| **Estado**         | ✅ Terminada (en `develop`)              |
| **RF asociado**    | RF-021                                  |
| **Depende de**     | HU-020 (proveedores), HU-015 (productos) |
| **Responsable**    | Alvaro Espejo                           |
| **Commits**        | 5                                       |
| **Tests nuevos**   | 8 backend + 4 frontend                  |

---

## 📖 Historia

> **Como** miembro del staff,
> **quiero** crear un pedido a un proveedor y marcarlo como recibido cuando llegue la mercancía,
> **para** que el stock de esos productos se actualice automáticamente.

---

## ✅ Criterios de Aceptación

| CA | Criterio | Estado | Cómo se verifica |
| -- | -------- | ------ | ---------------- |
| CA-021.1 | Crear el pedido → queda en estado "pedido" (`ordered`) | ✅ **corregido** (filas descartadas en silencio) | ambos archivos de test |
| CA-021.2 | Recibir → el stock sube según la cantidad | ✅ **mejorado** (fecha y mensaje) | ambos archivos de test |
| CA-021.3 | No se puede recibir dos veces | ✅ **corregido** (se sumaba varias veces) | ambos archivos de test |

---

## 🛠️ Qué se desarrolló

### 1. 🐞 Recibir al mismo tiempo sumaba el stock varias veces (CA-021.3)
- **Causa:** es el mismo patrón que en HU-018 y HU-019. Se leía el estado del pedido, se sumaba el stock y al final se marcaba como recibido. Si dos personas lo marcaban casi a la vez, las dos pasaban la revisión.
- **Evidencia:** con el código anterior, de **20 recepciones simultáneas, 3 se aplicaron**: un pedido de 10 unidades sumó 30.
- **Solución:** el pedido se marca como `received` **primero**, con un `UPDATE … WHERE status = 'ordered'`. Solo esa petición suma el stock; las demás reciben *"Este pedido ya fue marcado como recibido: el stock ya se sumó."*

### 2. 🐞 La fecha de recepción usaba el día UTC
- Sin fecha, se usaba `new Date()`: desde las 7:00 p.m. el pedido quedaba "recibido" al día siguiente. Ahora es **hoy en Colombia**. La prueba congela el reloj a las 7:30 p.m. y falla con el código anterior.

### 3. 🐞 Las filas incompletas se perdían en silencio (CA-021.1)
- Si a una fila le faltaba el costo o la cantidad, la pantalla **la quitaba** y creaba el pedido sin ese producto, sin avisar. Ahora dice *"El costo unitario de la fila 1 debe ser mayor a 0."* y no envía nada.

### 4. Otros
- Solo se ofrecen **proveedores activos**, y el backend rechaza los desactivados (`SUPPLIER_INACTIVE`).
- Las líneas repetidas del mismo producto se suman. Hay topes de cantidad y de costo; antes un costo enorme hacía fallar la base de datos.
- Recibir pide confirmación (*"Se sumarán 10 unidades al stock."*) y después dice lo que se sumó (*"+10 Pelota"*). Cada pedido muestra la fecha y el **costo total**.

---

## 🧾 Commits

| # | Hash | Tipo | Mensaje | Líneas |
| - | ---- | ---- | ------- | ------ |
| 1 | `0e30ead` | fix | recibir de forma atómica, fecha de Colombia y proveedor activo | +61 −19 |
| 2 | `b268bdd` | fix | validar el pedido, solo proveedores activos y confirmación al recibir | +117 −28 |
| 3 | `bdde672` | test | pruebas de los pedidos a proveedor, incluidas recepciones simultáneas | +135 |
| 4 | `5f7b98f` | test | pruebas de los pedidos a proveedor del staff | +114 |
| 5 | `cd0ce1f` | docs | recepción atómica, proveedor activo, fecha de Colombia y validaciones | +13 −4 |

**Autor:** Alvaro Enrique `<alvaroespejo2006@gmail.com>`

---

## 🧪 Pruebas

**Backend — `be/src/tests/hu-021-pedidos-proveedor.test.ts` (8 tests)**
- crear → `ordered` sin tocar el stock; líneas repetidas sumadas; proveedor desactivado → 400
- recibir suma el stock; **a las 7:30 p.m. de Colombia la fecha es ese mismo día**
- recibir dos veces → 400 y no suma; **20 recepciones simultáneas → se suma una sola vez**
- cantidad decimal y costo fuera de rango → 422; cliente → 403

**Frontend — `fe/src/__tests__/pages/StaffSupplierOrdersPage.test.tsx` (4 tests)**
- solo proveedores activos; avisa la fila incompleta y luego crea; recibir con confirmación y mensaje; aviso si ya se recibió

---

## 🏁 Definición de Hecho (DoD)

- [x] Criterios verificados · [x] Pruebas en verde · [x] Lint y build · [x] Mergeado a `develop` (`749e209`) · [x] Documentación
- [ ] PR revisado por otro integrante en GitHub (pendiente)
