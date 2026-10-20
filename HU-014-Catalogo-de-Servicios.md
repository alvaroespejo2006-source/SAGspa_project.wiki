# HU-014 — Gestión del Catálogo de Servicios

> 👤 **Responsable:** Yesid Valencia · 🌿 **Rama:** `feature/HU-014-catalogo-servicios` · 🔀 **Merge a develop:** `2f72493`

## 📋 Identificación

| Campo              | Valor                                   |
| ------------------ | --------------------------------------- |
| **ID**             | HU-014                                  |
| **Título**         | Gestión del catálogo de servicios       |
| **Módulo**         | Servicios                               |
| **Estado**         | ✅ Terminada (en `develop`)              |
| **RF asociado**    | RF-014                                  |
| **Responsable**    | Yesid Valencia                          |
| **Commits**        | 6                                       |
| **Tests nuevos**   | 9 backend + 4 frontend                  |

---

## 📖 Historia

> **Como** miembro del staff,
> **quiero** crear, editar y desactivar servicios de grooming con su precio y duración,
> **para** mantener el catálogo actualizado (por ejemplo, cuando suben los precios cada año) sin depender de un desarrollador.

---

## ✅ Criterios de Aceptación

| CA | Criterio | Estado | Cómo se verifica |
| -- | -------- | ------ | ---------------- |
| CA-014.1 | Crear servicio → aparece en el catálogo de los clientes | ✅ **corregido** (validaciones) | ambos archivos de test |
| CA-014.2 | Editar precio → se refleja de inmediato | ✅ **nuevo** (la pantalla no permitía editar) | ambos archivos de test |
| CA-014.3 | Con citas → se desactiva en vez de borrarse | ✅ **mejorado** (ahora lo explica) | ambos archivos de test |
| CA-014.4 | El cliente solo ve los activos con nombre y precio | ✅ | `hu-014…test.ts` |

---

## 🛠️ Qué se desarrolló

### 1. No se podía editar un servicio (CA-014.2)
- **Problema:** el endpoint `PUT /services/:id` existía, pero la pantalla del staff solo tenía *Crear*, *Desactivar* y *Eliminar*. Para subir el precio había que borrar el servicio y crearlo de nuevo, y eso no se puede hacer si tiene citas.
- **Solución:** botón **Editar** en cada servicio. Carga los datos en el mismo formulario, que cambia a *"Guardar cambios"*; también se puede cancelar.

### 2. "Eliminar" sin confirmación ni explicación (CA-014.3)
- Un clic borraba el servicio sin preguntar. Si tenía citas, el servicio seguía en la lista (inactivo) y no se entendía por qué.
- Ahora pide confirmación, y el backend devuelve un `message`: *"El servicio tiene citas asociadas, así que se desactivó en lugar de eliminarse."* o *"Servicio eliminado."*

### 3. Validaciones (CA-014.1)
- 🐞 Mismo bug de orden que en sprints anteriores: `.min(2)` antes de `.trim()`, así que `"    "` pasaba como nombre válido.
- 🐞 Un precio mayor de lo que admite la columna `Decimal(10, 2)` hacía fallar la base de datos con **500**. Ahora el tope es 99.999.999 y la duración va de 1 a 480 minutos.
- Al **editar**, zod respondía en inglés. Ahora crear y editar usan las mismas reglas y los mismos mensajes, y la pantalla valida antes de enviar.

---

## 🧾 Commits

| # | Hash | Tipo | Mensaje | Líneas |
| - | ---- | ---- | ------- | ------ |
| 1 | `f70b2ea` | fix | validaciones en español, nombre sin espacios y topes de precio y duración | +32 −9 |
| 2 | `1f8af32` | feat | al eliminar, la respuesta dice si se borró o se desactivó | +10 −1 |
| 3 | `cb61069` | feat | editar servicios (precio incluido), validaciones y confirmación al eliminar | +132 −28 |
| 4 | `211f104` | test | pruebas de aceptación del catálogo de servicios | +167 |
| 5 | `1556068` | test | pruebas de crear, editar y eliminar desde el staff | +100 |
| 6 | `27e2aa4` | docs | edición desde la pantalla, topes y mensaje al eliminar | +11 −4 |

**Autor:** Yesid Valencia `<ysvalenciarejercito@gmail.com>`

---

## 🧪 Pruebas

**Backend — `be/src/tests/hu-014-catalogo-servicios.test.ts` (9 tests)**
- crear → aparece en el catálogo público; editar el precio → el catálogo lo muestra
- eliminar con citas → `softDeleted: true`, mensaje y deja de verse; sin citas → se borra
- público solo activos / staff todos; 422 con nombre de espacios, precio fuera de rango y errores de edición en español; un cliente recibe 403

**Frontend — `fe/src/__tests__/pages/StaffServicesPage.test.tsx` (4 tests)**
- valida y crea; edita el precio; confirma y explica la desactivación; cancelar la confirmación no elimina

### Prueba manual
1. Como staff: **Catálogo de servicios** → crear *Baño*, $40.000, 60 min.
2. **Editar** → cambiar a $45.000 → *"Cambios guardados…"*. Como cliente, en 🟢 aparece *"desde $45.000"*.
3. Agendar una cita con ese servicio; como staff, **Eliminar** → confirmar → mensaje de desactivación.

---

## 📂 Archivos involucrados

| Capa | Archivo | Cambio |
| ---- | ------- | ------ |
| BE | `be/src/modules/services/services.schema.ts` | ✏️ reglas compartidas y mensajes |
| BE | `be/src/modules/services/services.controller.ts` | ✏️ `message` al eliminar |
| BE | `be/src/tests/hu-014-catalogo-servicios.test.ts` | 🆕 |
| FE | `fe/src/pages/staff/StaffServicesPage.tsx` | ✏️ editar, validar, confirmar |
| FE | `fe/src/api/services.ts` | ✏️ `deleteService` devuelve el mensaje |
| FE | `fe/src/__tests__/pages/StaffServicesPage.test.tsx` | 🆕 |
| Docs | `HU-014…md`, `RF-014…md` | ✏️ (también corrige la ruta de RN-145: `/services/staff?active=false`) |

---

## 🏁 Definición de Hecho (DoD)

- [x] Criterios verificados · [x] Pruebas en verde · [x] Lint y build · [x] Mergeado a `develop` (`2f72493`) · [x] Documentación
- [ ] PR revisado por otro integrante en GitHub (pendiente)
