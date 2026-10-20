# HU-016 — Armar Carrito y Confirmar Pedido

> 👤 **Responsable:** Duvan Doncel · 🌿 **Rama:** `feature/HU-016-carrito-pedido` · 🔀 **Merge a develop:** `d012efe`

## 📋 Identificación

| Campo              | Valor                                   |
| ------------------ | --------------------------------------- |
| **ID**             | HU-016                                  |
| **Título**         | Armar carrito y confirmar pedido        |
| **Módulo**         | Tienda                                  |
| **Estado**         | ✅ Terminada (en `develop`)              |
| **RF asociado**    | RF-016                                  |
| **Depende de**     | HU-015 (catálogo de productos)          |
| **Responsable**    | Duvan Doncel                            |
| **Commits**        | 5                                       |
| **Tests nuevos**   | 8 backend + 5 frontend                  |

---

## 📖 Historia

> **Como** cliente,
> **quiero** agregar productos a un carrito y confirmar el pedido,
> **para** apartarlos y pagarlos presencialmente cuando los recoja en GroomingSpa.

---

## ✅ Criterios de Aceptación

| CA | Criterio | Estado | Cómo se verifica |
| -- | -------- | ------ | ---------------- |
| CA-016.1 | Botón **"Agregar al carrito"** (cantidad 1 o suma) | ✅ **nuevo** (solo había +/−) | `ShopCart.test.tsx` |
| CA-016.2 | Cada línea con cantidad, precio unitario y total general | ✅ **nuevo** (solo se veía el total) | `ShopCart.test.tsx` |
| CA-016.3 | Confirmar → pedido registrado, se paga en el local | ✅ **alineado** | ambos archivos de test |
| CA-016.4 | Si alguien más lo agotó → dice qué producto | ✅ **corregido** (bug de stock negativo) | ambos archivos de test |
| CA-016.5 | "Mis pedidos" con pendiente, completado o cancelado | ✅ **corregido** (decía "Completada") | ambos archivos de test |

---

## 🛠️ Qué se desarrolló

### 1. 🐞 Con compras simultáneas el stock quedaba negativo (CA-016.4)
- **Causa:** `createOrder` **leía** el stock, comparaba y **después** lo descontaba. Si varios clientes confirmaban a la vez, todos leían "queda 1" antes de que alguno descontara.
- **Evidencia:** con el código anterior, **5 pedidos simultáneos por 1 sola unidad se confirmaron los 5 y el stock quedó en −4.**
- **Solución:** el descuento es un `UPDATE` **condicional y atómico** (`WHERE stock >= cantidad`). Postgres bloquea la fila: el primero descuenta y los demás no encuentran stock, así que su transacción se revierte. Con el arreglo, de los 5 pedidos se confirma 1 y el stock queda en 0.
- Las líneas repetidas del mismo producto se **suman** antes de validar.

### 2. Mensajes que dicen qué producto (CA-016.4)
- Antes: *"Producto no encontrado: 3f2a…-…"*, que le mostraba un UUID al cliente, o *"Stock insuficiente para el producto: Correa"*.
- Ahora: *"\"Correa\" se agotó. Quítalo del carrito para continuar."*, *"Solo quedan 2 unidades de \"Correa\"…"* o *"\"Correa\" ya no está disponible…"*, con los códigos `OUT_OF_STOCK` y `PRODUCT_UNAVAILABLE`.
- En la pantalla, el carrito **no se vacía**: se recarga el stock, la línea afectada se marca en rojo y *Confirmar* queda deshabilitado hasta ajustarla.

### 3. El carrito no se veía (CA-016.1, CA-016.2)
- Antes cada producto tenía `−  0  +` y debajo solo un total, sin un carrito visible.
- Ahora hay un botón **"Agregar al carrito"** y una sección **🛒 Tu carrito**. Cada línea muestra precio unitario, cantidad (con −/+), subtotal y la opción *Quitar*, y al final el **Total**. No deja agregar más de lo que hay en stock (máximo 99 por producto).

### 4. Mensajes de la HU (CA-016.3, CA-016.5)
- Al confirmar: *"¡Pedido registrado! Págalo en el local cuando lo recojas en GroomingSpa."*
- "Mis pedidos" decía *"Completada"*, en femenino, porque reutilizaba la etiqueta de las citas. Ahora dice **Pendiente / Completado / Cancelado**, y los pendientes recuerdan que se pagan al recogerlos.

---

## 🧾 Commits

| # | Hash | Tipo | Mensaje | Líneas |
| - | ---- | ---- | ------- | ------ |
| 1 | `5db091e` | fix | descontar el stock de forma atómica y nombrar el producto agotado | +49 −17 |
| 2 | `f387c45` | feat | "Agregar al carrito", carrito con subtotales y aviso de producto agotado | +168 −57 |
| 3 | `239a641` | test | pruebas del carrito y el pedido, incluida la compra simultánea | +161 |
| 4 | `5943850` | test | pruebas del carrito, la confirmación y "Mis pedidos" | +146 −1 |
| 5 | `c0df5d6` | docs | descuento atómico, mensajes, carrito con subtotales y topes | +15 −5 |

**Autor:** Duvan-Doncel `<valentinapaiba1227@gmail.com>`

---

## 📏 Reglas de Negocio

| ID     | Regla |
| ------ | ----- |
| RN-161 | El precio de cada línea sale del catálogo en el servidor, nunca del cliente. |
| RN-163 | El stock se reserva al confirmar, con un **descuento condicional y atómico** *(corregido)*. |
| RN-164 | Todo pedido nace `pending` / `unpaid`. |
| RN-166 | Cancelar devuelve el stock. |
| RN-167 | *(nueva)* Las líneas repetidas se suman. |
| RN-168 | *(nueva)* 409 `OUT_OF_STOCK` y 404 `PRODUCT_UNAVAILABLE`, con el nombre del producto. |
| RN-169 | *(nueva)* Máximo 99 unidades por producto y 50 productos distintos. |

---

## 🔄 Flujo técnico

```
Tienda ──▶ "Agregar al carrito" (estado local, tope = stock y 99)
       ──▶ 🛒 Tu carrito: línea = precio × cantidad, Total
       ──▶ Confirmar ──▶ POST /orders { items }
             suma líneas repetidas
             BEGIN
               por producto:
                 inactivo ──▶ 404 PRODUCT_UNAVAILABLE ("Correa" ya no está disponible…)
                 UPDATE products SET stock = stock - n WHERE id = … AND stock >= n
                   0 filas ──▶ 409 OUT_OF_STOCK ("Solo quedan 2…" / "se agotó") ──▶ ROLLBACK
               INSERT order (pending, unpaid, total calculado en el servidor)
             COMMIT ──▶ 201
       ◀── éxito: "¡Pedido registrado! Págalo en el local…" + carrito vacío
       ◀── 409/404: mensaje + recarga el stock + marca la línea, el carrito se conserva
```

---

## 🧪 Pruebas

**Backend — `be/src/tests/hu-016-carrito-pedido.test.ts` (8 tests)**
- total calculado y stock descontado; 409 que nombra el producto y no aparta nada (rollback); "se agotó" con stock 0
- **5 pedidos simultáneos por la última unidad → solo 1 confirmado y stock 0.** Se llama al servicio directamente para que las transacciones se solapen; con el código anterior falla con 5 confirmados y stock −4
- líneas repetidas se suman; producto inactivo → `PRODUCT_UNAVAILABLE`; 422 con carrito vacío o más de 99; "Mis pedidos" con los 3 estados

**Frontend — `fe/src/__tests__/pages/ShopCart.test.tsx` (5 tests)**
- agregar y sumar con subtotales y total; tope de stock; mensaje al confirmar y carrito vacío; producto agotado al confirmar (mensaje, línea marcada, carrito conservado); estados de "Mis pedidos"

### Prueba manual
1. Como staff: producto *Correa* con stock 1.
2. Abrir la tienda en **dos navegadores** con dos clientes distintos y agregar la Correa en ambos.
3. Confirmar en el primero → *"¡Pedido registrado!…"*.
4. Confirmar en el segundo → *"\"Correa\" se agotó…"*; la línea queda marcada y el carrito no se vacía.
5. Como staff: el stock de la Correa es **0**, no −1.

---

## 📂 Archivos involucrados

| Capa | Archivo | Cambio |
| ---- | ------- | ------ |
| BE | `be/src/modules/orders/orders.service.ts` | ✏️ descuento atómico, suma de líneas, mensajes |
| BE | `be/src/modules/orders/orders.schema.ts` | ✏️ topes y mensajes |
| BE | `be/src/middlewares/error.middleware.ts` | ✏️ `code` opcional en `NotFoundError` y `ConflictError` |
| BE | `be/src/tests/hu-016-carrito-pedido.test.ts` | 🆕 |
| FE | `fe/src/pages/client/ShopPage.tsx` | ✏️ carrito, mensajes, estados |
| FE | `fe/src/__tests__/pages/ShopCart.test.tsx` | 🆕 (y ajuste de `ProductCatalog.test.tsx`) |
| Docs | `HU-016…md`, `RF-016…md` | ✏️ |

---

## 🏁 Definición de Hecho (DoD)

- [x] Criterios verificados · [x] Pruebas en verde · [x] Lint y build · [x] Mergeado a `develop` (`d012efe`) · [x] Documentación
- [ ] PR revisado por otro integrante en GitHub (pendiente)
