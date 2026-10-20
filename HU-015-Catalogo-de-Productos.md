# HU-015 — Ver Catálogo de Productos

> 👤 **Responsable:** Juan Rodriguez · 🌿 **Rama:** `feature/HU-015-catalogo-productos` · 🔀 **Merge a develop:** `2051160`

## 📋 Identificación

| Campo              | Valor                                   |
| ------------------ | --------------------------------------- |
| **ID**             | HU-015                                  |
| **Título**         | Ver catálogo de productos               |
| **Módulo**         | Tienda                                  |
| **Estado**         | ✅ Terminada (en `develop`)              |
| **RF asociado**    | RF-015                                  |
| **Responsable**    | Juan Rodriguez                          |
| **Commits**        | 7                                       |
| **Tests nuevos**   | 9 backend + 4 frontend                  |

---

## 📖 Historia

> **Como** cliente,
> **quiero** ver el catálogo de productos disponibles (juguetes, artículos, medicamentos) con su precio,
> **para** decidir qué agregar a mi carrito.

---

## ✅ Criterios de Aceptación

| CA | Criterio | Estado | Cómo se verifica |
| -- | -------- | ------ | ---------------- |
| CA-015.1 | Productos activos con nombre, precio y **categoría** | ✅ **corregido** (no mostraba la categoría) | ambos archivos de test |
| CA-015.2 | `stock = 0` → **"Agotado"** y no se puede agregar | ✅ **corregido** (decía "Sin stock") | ambos archivos de test |
| CA-015.3 | El staff crea, **edita (precio y stock)** y desactiva | ✅ **nuevo** (la pantalla no permitía editar) | ambos archivos de test |

---

## 🛠️ Qué se desarrolló

### 1. El staff no podía editar precio ni stock (CA-015.3)
- Es la misma falta que en servicios (HU-014): la pantalla no tenía **Editar**. Si llegaba mercancía o cambiaba un precio, no había cómo actualizarlo.
- Ahora el botón **Editar** carga el producto en el formulario (el campo pasa a llamarse *Stock*). Eliminar pide confirmación, y el backend explica si el producto se borró o se desactivó por tener pedidos o ventas.

### 2. La tienda no mostraba la categoría ni "Agotado" (CA-015.1, CA-015.2)
- La categoría se guardaba pero no se mostraba. Ahora aparece debajo del nombre.
- Un producto sin stock decía *"Sin stock"*; la HU pide la etiqueta **"Agotado"**. Ahora aparece en rojo junto al nombre, y el botón de agregar queda deshabilitado. El backend también rechaza el pedido con 409.
- Si el catálogo no carga, se muestra el error en lugar de *"Todavía no hay productos disponibles"*.

### 3. Validaciones (los mismos bugs de servicios)
- `.min(2)` antes de `.trim()`; mensajes en inglés al editar; un precio enorme respondía 500. Ahora el stock va de 0 a 100.000, y una categoría vacía se guarda como `null`.

### 📝 Corrección en la documentación
Al documentar RF-015 vimos que las reglas que agregamos a RF-014 en HU-014 (RN-150 y RN-151) **chocaban** con la numeración de RF-015, que va de RN-150 a RN-157. Se renumeraron como RN-149.1 y RN-149.2.

---

## 🧾 Commits

| # | Hash | Tipo | Mensaje | Líneas |
| - | ---- | ---- | ------- | ------ |
| 1 | `9e00c24` | fix | validaciones en español, nombre sin espacios y topes de precio y stock | +39 −11 |
| 2 | `465109a` | feat | al eliminar, la respuesta dice si se borró o se desactivó | +8 −1 |
| 3 | `bb93b2e` | feat | editar productos (precio y stock), validaciones y confirmación al eliminar | +138 −31 |
| 4 | `a7e289c` | fix | la tienda muestra la categoría y marca "Agotado" | +23 −5 |
| 5 | `8b5e7a4` | test | pruebas de aceptación del catálogo de productos | +143 |
| 6 | `4755534` | test | pruebas del catálogo en la tienda y en el staff | +108 |
| 7 | `3a4819e` | docs | edición de precio y stock, "Agotado", topes y mensaje al eliminar | +14 −7 |

**Autor:** Juan Rodriguez `<wikimrpikels@gmail.com>`

---

## 🧪 Pruebas

**Backend — `be/src/tests/hu-015-catalogo-productos.test.ts` (9 tests)**
- catálogo público solo activos, con precio y categoría; un agotado sigue visible pero el pedido responde 409
- el staff crea y edita precio y stock; eliminar con pedidos desactiva y lo explica; sin historial borra
- 422 con nombre de espacios, precio fuera de rango y stock negativo; categoría vacía → `null`; un cliente recibe 403

**Frontend — `fe/src/__tests__/pages/ProductCatalog.test.tsx` (4 tests)**
- categoría y "Agotado" con el botón deshabilitado; editar precio y stock; validar el stock; mensaje de desactivación

### Prueba manual
1. Como staff: **Catálogo de productos** → crear *Pelota*, categoría *Juguetes*, $12.000, stock 1.
2. Como cliente: en la tienda aparece *Juguetes* y *1 disponibles*.
3. Como staff: **Editar** → stock 0. Como cliente: aparece **Agotado** y no se puede agregar.

---

## 📂 Archivos involucrados

| Capa | Archivo | Cambio |
| ---- | ------- | ------ |
| BE | `be/src/modules/products/products.schema.ts` | ✏️ reglas compartidas y mensajes |
| BE | `be/src/modules/products/products.controller.ts` | ✏️ `message` al eliminar |
| BE | `be/src/tests/hu-015-catalogo-productos.test.ts` | 🆕 |
| FE | `fe/src/pages/staff/StaffProductsPage.tsx` | ✏️ editar, validar, confirmar |
| FE | `fe/src/pages/client/ShopPage.tsx` | ✏️ categoría, "Agotado", error de carga |
| FE | `fe/src/api/products.ts` | ✏️ `deleteProduct` devuelve el mensaje |
| FE | `fe/src/__tests__/pages/ProductCatalog.test.tsx` | 🆕 |
| Docs | `HU-015…md`, `RF-015…md`, `RF-014…md` | ✏️ |

---

## 🏁 Definición de Hecho (DoD)

- [x] Criterios verificados · [x] Pruebas en verde · [x] Lint y build · [x] Mergeado a `develop` (`2051160`) · [x] Documentación
- [ ] PR revisado por otro integrante en GitHub (pendiente)
