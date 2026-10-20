# HU-013 — Listado de Mascotas del Cliente

> 👤 **Responsable:** Alvaro Espejo · 🌿 **Rama:** `feature/HU-013-listado-mascotas` · 🔀 **Merge a develop:** `dd458cd`

## 📋 Identificación

| Campo              | Valor                                   |
| ------------------ | --------------------------------------- |
| **ID**             | HU-013                                  |
| **Título**         | Listado de mascotas del cliente         |
| **Módulo**         | Mascotas                                |
| **Estado**         | ✅ Terminada (en `develop`)              |
| **RF asociado**    | RF-013                                  |
| **Depende de**     | HU-012 (el staff registra las mascotas) |
| **Responsable**    | Alvaro Espejo                           |
| **Commits**        | 5                                       |
| **Tests nuevos**   | 10 backend + 2 frontend                 |

---

## 📖 Historia

> **Como** cliente,
> **quiero** ver la lista de mis mascotas registradas,
> **para** elegir cuál de ellas es la que va a la cita o la que presenta el síntoma.

---

## ✅ Criterios de Aceptación

| CA | Criterio | Estado | Cómo se verifica |
| -- | -------- | ------ | ---------------- |
| CA-013.1 | Selector con los nombres de mis mascotas en cita y síntoma | ✅ (cubierto desde HU-009/HU-010) | `hu-013…test.ts`, `AppointmentPage.test.tsx` |
| CA-013.2 | Sin mascotas → aviso para acercarse a GroomingSpa | ✅ (cubierto desde HU-009/HU-010) | ambos archivos de test |
| CA-013.3 | Sección "Mis mascotas" en el inicio *(nuevo)* | ✅ **nuevo** | `ClientPets.test.tsx` |

---

## 🛠️ Qué se desarrolló

### 1. 🐞 Un id mal formado en la URL tumbaba la API (toda la app)
- **Causa:** rutas como `PUT /pets/abc` llevaban `"abc"` hasta Prisma, que fallaba con *"invalid input syntax for type uuid"*. La API respondía **500** y dejaba el error en el log. Lo comprobamos en mascotas, servicios, productos, citas, pedidos, síntomas y proveedores.
- **Solución:** nuevo `validateIdParam` en `validate.middleware.ts`, aplicado con `router.param('id', …)` en los **8 routers** que tienen `/:id`. Un id que no es UUID responde **404** *"No se encontró el recurso solicitado."* sin llegar a la base de datos.

### 2. "Mis mascotas" en el inicio (CA-013.3)
- La historia dice *"quiero **ver** la lista de mis mascotas"*, pero solo aparecían dentro de los selectores. Ahora el inicio del cliente muestra la sección **🐾 Mis mascotas**, con nombre, especie, raza y edad (*"Canina · Criollo · 3 años"*).

### 3. Lo que ya estaba cubierto
- CA-013.1 y CA-013.2 quedaron resueltos en el Sprint 3: el aviso sin mascotas, también entrando por URL, y el error de red que se mostraba como "sin mascotas". Este sprint agrega las pruebas del endpoint: solo las mascotas propias, `[]` cuando no hay y 403 para el staff.

---

## 🧾 Commits

| # | Hash | Tipo | Mensaje | Líneas |
| - | ---- | ---- | ------- | ------ |
| 1 | `67f63b6` | fix | un id mal formado en la URL responde 404 en vez de 500 | +53 −9 |
| 2 | `3de35a7` | feat | sección "Mis mascotas" en el inicio del cliente | +32 |
| 3 | `c53efe9` | test | pruebas del listado de mascotas y de ids mal formados | +81 |
| 4 | `5871e82` | test | pruebas de "Mis mascotas" en el inicio del cliente | +48 |
| 5 | `4460cbe` | docs | sección "Mis mascotas" (CA-013.3) e ids mal formados responden 404 | +11 −1 |

**Autor:** Alvaro Enrique `<alvaroespejo2006@gmail.com>`

---

## 🧪 Pruebas

**Backend — `be/src/tests/hu-013-listado-mascotas.test.ts` (10 tests)**
- `[]` sin mascotas; solo las del cliente, nunca las de otro; el staff recibe 403
- **7 rutas con `/abc`** (mascotas, servicios PUT y DELETE, productos, citas, pedidos y síntomas del staff) → 404, no 500

**Frontend — `fe/src/__tests__/pages/ClientPets.test.tsx` (2 tests)**
- la sección lista las mascotas con su descripción; sin mascotas, aviso y sin sección

### Prueba manual
1. Como cliente con dos mascotas, entrar a `/app` → aparece **Mis mascotas** con las dos.
2. Con una sesión de staff, ejecutar `PUT http://localhost:3000/api/v1/services/abc` en Postman → **404**, y en la consola del backend ya no aparece el error de Prisma.

---

## 📂 Archivos involucrados

| Capa | Archivo | Cambio |
| ---- | ------- | ------ |
| BE | `be/src/middlewares/validate.middleware.ts` | 🆕 `validateIdParam` |
| BE | 8 routers (`appointments`, `orders`, `pets`, `products`, `services`, `supplier-orders`, `suppliers`, `symptom-reports`) | ✏️ `router.param('id', validateIdParam)` |
| BE | `be/src/tests/hu-013-listado-mascotas.test.ts` | 🆕 |
| FE | `fe/src/pages/client/ClientHomePage.tsx` | ✏️ sección "Mis mascotas" |
| FE | `fe/src/__tests__/pages/ClientPets.test.tsx` | 🆕 |
| Docs | `HU-013…md` | ✏️ |

---

## 🏁 Definición de Hecho (DoD)

- [x] Criterios verificados · [x] Pruebas en verde · [x] Lint y build · [x] Mergeado a `develop` (`dd458cd`) · [x] Documentación
- [ ] PR revisado por otro integrante en GitHub (pendiente)
