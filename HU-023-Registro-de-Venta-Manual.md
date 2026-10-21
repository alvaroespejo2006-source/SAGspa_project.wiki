# HU-023 — Registro de Venta Manual

> 👤 **Responsable:** Juan Rodriguez · 🌿 **Rama:** `feature/HU-023-venta-manual` · 🔀 **Merge a develop:** `dc37fc7`

## 📋 Identificación

| Campo              | Valor                                   |
| ------------------ | --------------------------------------- |
| **ID**             | HU-023                                  |
| **Título**         | Registro de venta manual (mostrador)    |
| **Módulo**         | Tienda                                  |
| **Estado**         | ✅ Terminada (en `develop`)              |
| **RF asociado**    | RF-023                                  |
| **Depende de**     | HU-015 (productos), HU-001 (clientes con cuenta) |
| **Responsable**    | Juan Rodriguez                          |
| **Commits**        | 5                                       |
| **Tests nuevos**   | 8 backend + 4 frontend                  |

---

## 📖 Historia

> **Como** miembro del staff,
> **quiero** registrar una venta de productos hecha directamente en el mostrador,
> **para** que el inventario y el reporte de ventas queden correctos aunque el cliente no haya usado el carrito de la app.

---

## ✅ Criterios de Aceptación

| CA | Criterio | Estado | Cómo se verifica |
| -- | -------- | ------ | ---------------- |
| CA-023.1 | Venta sin cuenta → queda registrada y descuenta el stock | ✅ **mejorado** (mensaje con total) | ambos archivos de test |
| CA-023.2 | Venta a un cliente con cuenta → vinculada a su perfil | ✅ **mejorado** (búsqueda avisa) | ambos archivos de test |
| CA-023.3 | Stock insuficiente → lo impide y dice qué producto | ✅ **corregido** (ventas simultáneas) | ambos archivos de test |

---

## 🛠️ Qué se desarrolló

### 1. 🐞 Ventas simultáneas podían dejar el stock negativo (CA-023.3)
- **Causa:** es el mismo bug que tenían los pedidos de la app (HU-016). `createSale` **leía** el stock y **después** lo descontaba.
- **Evidencia:** con el código anterior, de **20 ventas simultáneas de la última unidad, se registraron 2**.
- **Solución:** un `UPDATE … WHERE stock >= cantidad`, el mismo mecanismo de HU-016. Esto también protege el caso de una venta de mostrador y un pedido de la app al mismo tiempo, porque los dos descuentan del mismo producto con la misma condición.

### 2. Mensajes que dicen qué producto (CA-023.3)
- Antes: *"Producto no encontrado: 3f2a…"*, con el UUID del producto. Ahora: *"Solo quedan 1 unidades de \"Correa\"."* o *"No hay existencias de \"Correa\"."*
- En la pantalla, la venta en curso **no se pierde**: se recarga el stock y la línea afectada se marca. Los productos sin stock dicen **Agotado**.

### 3. Pantalla (CA-023.1, CA-023.2)
- Al registrar: *"Venta registrada por $20.000 a nombre de Don Pedro. El stock ya se descontó."*
- La búsqueda de cliente **no hacía nada** con menos de 2 letras y no avisaba cuando no encontraba a nadie. Ahora lo dice y sugiere registrar la venta sin cuenta.
- Un nombre de comprador vacío se guarda como "sin nombre", y las líneas repetidas se suman.

---

## 🧾 Commits

| # | Hash | Tipo | Mensaje | Líneas |
| - | ---- | ---- | ------- | ------ |
| 1 | `5e7ee12` | fix | descontar el stock de forma atómica y nombrar el producto | +48 −17 |
| 2 | `35ca8d0` | fix | mensaje con total y comprador, aviso de búsqueda y stock recargado | +86 −21 |
| 3 | `c9835ac` | test | pruebas de la venta de mostrador, incluidas ventas simultáneas | +142 |
| 4 | `85d89ea` | test | pruebas de la venta de mostrador | +119 |
| 5 | `f0b1928` | docs | descuento atómico, mensajes de producto agotado y comprador opcional | +11 −3 |

**Autor:** Juan Rodriguez `<wikimrpikels@gmail.com>`

---

## 🧪 Pruebas

**Backend — `be/src/tests/hu-023-venta-manual.test.ts` (8 tests)**
- sin cuenta → `completed`/`paid` y stock descontado; nombre vacío → `null`
- vinculada a un cliente; cliente inexistente → 404
- stock insuficiente → 409 con el nombre y sin descontar nada; líneas repetidas sumadas
- **20 ventas simultáneas de la última unidad → solo 1** (con el código anterior, 2)
- venta vacía → 422; cliente → 403

**Frontend — `fe/src/__tests__/pages/StaffSalesPage.test.tsx` (4 tests)**
- venta sin cuenta con mensaje de total; buscar y asociar un cliente; búsqueda sin resultados; producto agotado al registrar

---

## 🏁 Definición de Hecho (DoD)

- [x] Criterios verificados · [x] Pruebas en verde · [x] Lint y build · [x] Mergeado a `develop` (`dc37fc7`) · [x] Documentación
- [ ] PR revisado por otro integrante en GitHub (pendiente)
