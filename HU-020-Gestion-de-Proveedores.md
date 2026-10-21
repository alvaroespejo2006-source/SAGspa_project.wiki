# HU-020 — Gestión de Proveedores

> 👤 **Responsable:** Duvan Doncel · 🌿 **Rama:** `feature/HU-020-gestion-proveedores` · 🔀 **Merge a develop:** `71a5b59`

## 📋 Identificación

| Campo              | Valor                                   |
| ------------------ | --------------------------------------- |
| **ID**             | HU-020                                  |
| **Título**         | Gestión de proveedores                  |
| **Módulo**         | Inventario                              |
| **Estado**         | ✅ Terminada (en `develop`)              |
| **RF asociado**    | RF-020                                  |
| **Responsable**    | Duvan Doncel                            |
| **Commits**        | 6                                       |
| **Tests nuevos**   | 7 backend + 3 frontend                  |

---

## 📖 Historia

> **Como** miembro del staff,
> **quiero** registrar y editar los proveedores con sus datos de contacto,
> **para** saber a quién pedirle reabastecimiento de productos.

---

## ✅ Criterios de Aceptación

| CA | Criterio | Estado | Cómo se verifica |
| -- | -------- | ------ | ---------------- |
| CA-020.1 | Crear → aparece en el listado | ✅ **corregido** (validaciones) | ambos archivos de test |
| CA-020.2 | Editar datos de contacto | ✅ **nuevo** (la pantalla no permitía editar) | ambos archivos de test |
| CA-020.3 | Con pedidos → se desactiva en vez de borrarse | ✅ **mejorado** (ahora lo explica) | ambos archivos de test |

---

## 🛠️ Qué se desarrolló

### 1. No se podía editar un proveedor (CA-020.2)
- Es la misma falta que tenían servicios (HU-014) y productos (HU-015): el endpoint `PUT` existía, pero la pantalla no tenía botón **Editar**. Si un proveedor cambiaba de teléfono, había que borrarlo y crearlo de nuevo, y eso no se puede hacer si tiene pedidos.
- Ahora **Editar** carga sus datos en el formulario. Si se deja vacío un dato de contacto, por ejemplo un correo que ya no existe, ese dato **se borra**. Antes no había forma de quitarlo.

### 2. Validaciones (CA-020.1)
- 🐞 `name` tenía `.min(2)` antes de `.trim()`, y `email` tenía `.email()` antes de `.trim()`: un correo pegado con espacios respondía 422. Es el mismo bug que se corrigió en el login (HU-002).
- El teléfono era texto libre. Ahora solo acepta números, espacios, `+`, `-` y paréntesis (de 7 a 20), con el mismo formato que los teléfonos de emergencia (HU-011).
- El correo se guarda en minúsculas, un campo opcional vacío se guarda como `null` y los mensajes al editar están en español.

### 3. Eliminar (CA-020.3)
- Pide confirmación, y el backend explica si el proveedor se borró o se desactivó por tener pedidos, igual que en servicios y productos.

---

## 🧾 Commits

| # | Hash | Tipo | Mensaje | Líneas |
| - | ---- | ---- | ------- | ------ |
| 1 | `2fa2a4e` | fix | validaciones en español, correo y teléfono normalizados y campos que se pueden borrar | +51 −11 |
| 2 | `303656b` | feat | al eliminar, la respuesta dice si se borró o se desactivó | +8 −1 |
| 3 | `396461b` | feat | editar proveedores, validaciones y confirmación al eliminar | +146 −33 |
| 4 | `fdcf7e5` | test | pruebas de aceptación de la gestión de proveedores | +129 |
| 5 | `2e15884` | test | pruebas de crear, editar y eliminar proveedores | +92 |
| 6 | `5dcb984` | docs | edición, formato de teléfono y correo, campos que se borran y mensaje al eliminar | +11 −4 |

**Autor:** Duvan-Doncel `<valentinapaiba1227@gmail.com>`

---

## 🧪 Pruebas

**Backend — `be/src/tests/hu-020-gestion-proveedores.test.ts` (7 tests)**
- crear → aparece en el listado; correo con espacios y mayúsculas normalizado y opcionales vacíos → `null`
- editar el teléfono y borrar el correo con `""`
- eliminar con pedidos → desactiva y lo explica; sin pedidos → borra
- 422 con nombre de espacios, teléfono con letras y correo inválido; un cliente → 403

**Frontend — `fe/src/__tests__/pages/StaffSuppliersPage.test.tsx` (3 tests)**
- valida el teléfono y crea; edita y borra el correo; mensaje de desactivación con confirmación

---

## 📂 Archivos involucrados

| Capa | Archivo | Cambio |
| ---- | ------- | ------ |
| BE | `be/src/modules/suppliers/suppliers.schema.ts` | ✏️ reglas compartidas, formato, campos que se borran |
| BE | `be/src/modules/suppliers/suppliers.controller.ts` | ✏️ `message` al eliminar |
| BE | `be/src/tests/hu-020-gestion-proveedores.test.ts` | 🆕 |
| FE | `fe/src/pages/staff/StaffSuppliersPage.tsx` | ✏️ editar, validar, confirmar |
| FE | `fe/src/api/suppliers.ts` | ✏️ `deleteSupplier` devuelve el mensaje |
| FE | `fe/src/__tests__/pages/StaffSuppliersPage.test.tsx` | 🆕 |
| Docs | `HU-020…md`, `RF-020…md` | ✏️ |

---

## 🏁 Definición de Hecho (DoD)

- [x] Criterios verificados · [x] Pruebas en verde · [x] Lint y build · [x] Mergeado a `develop` (`71a5b59`) · [x] Documentación
- [ ] PR revisado por otro integrante en GitHub (pendiente)
