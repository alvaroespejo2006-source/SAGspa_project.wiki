# HU-008 — Creación de Cuenta de Staff

> 👤 **Responsable:** Duvan Doncel · 🌿 **Rama:** `feature/HU-008-creacion-cuenta-staff` · 🔀 **Merge a develop:** `f69767a`

## 📋 Identificación

| Campo              | Valor                                   |
| ------------------ | --------------------------------------- |
| **ID**             | HU-008                                  |
| **Título**         | Creación de cuenta de staff             |
| **Módulo**         | Autenticación                           |
| **Prioridad**      | Media                                   |
| **Estado**         | ✅ Terminada (en `develop`)              |
| **RF asociado**    | RF-008                                  |
| **Depende de**     | HU-002 (login con rol), HU-003 (verificación del correo) |
| **Responsable**    | Duvan Doncel                            |
| **Commits**        | 7                                       |
| **Tests nuevos**   | 9 backend + 4 frontend                  |
| **Endpoint nuevo** | `GET /api/v1/staff`                     |

---

## 📖 Historia

> **Como** miembro del staff ya autenticado,
> **quiero** crear una cuenta para un nuevo compañero de trabajo,
> **para** que también pueda usar el panel administrativo sin que yo tenga que tocar la base de datos.

---

## ✅ Criterios de Aceptación

> La HU numeraba sus criterios como **CA-003.x** (copiados de HU-003). Se corrigieron a **CA-008.x**.

| CA | Criterio | Estado | Cómo se verifica |
| -- | -------- | ------ | ---------------- |
| CA-008.1 | Un cliente no puede crear staff (403) ni ve la opción en el menú | ✅ **alineado** (mensaje en español) | `hu-008-creacion-staff.test.ts` |
| CA-008.2 | El formulario tiene nombre, apellido, correo y contraseña | ✅ **corregido** (validaciones) | `StaffCreateAccountPage.test.tsx` |
| CA-008.3 | Correo ya registrado → mensaje de error | ✅ | ambos archivos de test |
| CA-008.4 | La cuenta queda con `role = 'staff'` y **aparece en el listado de staff** | ✅ **nuevo** (no existía el listado) | ambos archivos de test |

---

## 🛠️ Qué se desarrolló

### 1. No existía el listado de staff (CA-008.4)
- **Problema:** el criterio pide que la cuenta nueva "aparezca en el listado de staff", pero no había ningún listado, ni en la API ni en la pantalla.
- **Solución:**
  - Nuevo `GET /api/v1/staff` (solo staff): nombre, correo, si ya verificó el correo y fecha. Primero la más reciente, nunca clientes ni `hashedPassword`.
  - La pantalla **Nueva cuenta de staff** muestra el equipo debajo del formulario y lo recarga al crear una cuenta. La nueva aparece arriba con la etiqueta *"Pendiente de verificar"*.

### 2. El formulario no validaba nada (CA-008.2)
- **Problema:** los errores solo llegaban del servidor, de a uno, y sin indicar en qué campo estaban.
- **Solución:** cada campo valida antes de enviar, con las mismas reglas del backend: nombre y apellido solo con letras, correo válido, y la contraseña dice qué requisito le falta (mismo helper que HU-001).
- El mensaje de éxito ahora avisa que se envió un correo y que la cuenta **debe activarse antes de iniciar sesión**. Antes solo decía *"creada correctamente"*, y el compañero nuevo recibía 403 al intentar entrar sin saber por qué.

### 3. Mensaje del 403 en inglés (CA-008.1)
- `requireRole` respondía *"Forbidden — required role: staff"*. Además de estar en inglés, le decía a quien probaba qué rol abre la ruta. Ahora dice *"No tienes permiso para realizar esta acción."* Aplica a **todos** los endpoints solo para staff.

### 4. 🐞 Mismo bug de correo que HU-002
- `createStaffSchema` aplicaba `.email()` antes de `.trim()`: un correo con espacios respondía 422. Ahora primero normaliza, así `" ANA@spa.com "` se detecta como duplicado de `ana@spa.com`.

---

## 🧾 Commits

| # | Hash | Tipo | Mensaje | Archivos | Líneas |
| - | ---- | ---- | ------- | -------- | ------ |
| 1 | `346537b` | fix | mensaje del 403 en español y correo normalizado al crear staff | `auth.middleware.ts`, `auth.schema.ts` | +7 −2 |
| 2 | `66454fb` | feat | listado de cuentas de staff en GET /api/v1/staff | `users.service.ts`, `staff.controller.ts`, `staff.router.ts` | +46 −1 |
| 3 | `8053bdb` | feat | listado del equipo de staff en la pantalla de creación | `StaffCreateAccountPage.tsx`, `api/staff.ts`, `types/staff.ts` | +78 −4 |
| 4 | `26580a7` | fix | validar el formulario y avisar que la cuenta debe verificar su correo | `StaffCreateAccountPage.tsx` | +57 −6 |
| 5 | `e6924b9` | test | pruebas de aceptación de la creación y el listado de staff | `hu-008-creacion-staff.test.ts` | +121 |
| 6 | `f19adfc` | test | pruebas de la pantalla de creación de staff y su listado | `StaffCreateAccountPage.test.tsx` | +115 |
| 7 | `5a89f8c` | docs | numeración CA-008, listado, mensajes 403/409 y verificación del correo | `HU-008…md`, `RF-008…md`, `api-endpoints.md` | +40 −12 |

**Autor de todos los commits:** Duvan-Doncel `<valentinapaiba1227@gmail.com>`

---

## 📏 Reglas de Negocio

| ID     | Regla |
| ------ | ----- |
| RN-001 | Solo un staff autenticado puede crear otra cuenta de staff. |
| RN-002 | Un cliente que lo intente recibe 403. |
| RN-003 | El correo es único en todo el sistema (clientes y staff). |
| RN-004 | La contraseña cumple las mismas reglas que en el registro. |
| RN-005 | *(nueva)* El correo se normaliza (`trim` + minúsculas) antes de validar y de buscar duplicados. |
| RN-006 | *(nueva)* La cuenta nueva verifica su correo antes de poder iniciar sesión. |
| RN-007 | *(nueva)* `GET /api/v1/staff` lista solo staff, sin `hashedPassword`, la más reciente primero. |

---

## 🔄 Flujo técnico

```
/staff/nueva-cuenta (ProtectedRoute role="staff"; un cliente vuelve a /app)
   al abrir ──▶ GET /api/v1/staff ──▶ listado del equipo
   enviar  ──▶ valida en el navegador ── falla ──▶ error debajo de cada campo
           ──▶ POST /api/v1/staff { firstName, lastName, email, password }
                authenticate ── falla ──▶ 401
                requireRole('staff') ── cliente ──▶ 403 "No tienes permiso…"
                validate(createStaffSchema) ── falla ──▶ 422
                ¿correo existe? ── sí ──▶ 409 "El email ya está registrado."
                INSERT users (role = 'staff', is_email_verified = false)
                token de verificación + correo
                201 ──▶ "Cuenta de staff creada. Enviamos un correo a …"
           ──▶ GET /api/v1/staff ──▶ la nueva aparece arriba "Pendiente de verificar"
```

---

## 🔌 Contrato de la API

`GET /api/v1/staff` — **nuevo**, requiere token de staff.

```json
{
  "success": true,
  "data": [
    { "id": "uuid", "firstName": "Laura", "lastName": "Gómez", "email": "laura@groomingspa.com",
      "isEmailVerified": false, "createdAt": "2026-10-19T19:20:00.000Z" }
  ]
}
```

| Endpoint | Código | Cuándo | Mensaje |
| -------- | ------ | ------ | ------- |
| `POST /staff` | 201 | Cuenta creada | — |
| `POST /staff` | 409 | Correo ya registrado | El email ya está registrado. |
| `POST /staff` | 422 | Datos inválidos | según el campo |
| ambos | 401 | Sin sesión | Debes iniciar sesión para continuar. |
| ambos | 403 | Quien llama es cliente | No tienes permiso para realizar esta acción. |

---

## 🧪 Pruebas

**Backend — `be/src/tests/hu-008-creacion-staff.test.ts` (9 tests)**
- 403 para un cliente al crear y al listar; 401 sin sesión
- 409 con el correo de otro staff y con el de un cliente en mayúsculas y con espacios
- se crea con `role: "staff"` y aparece primera en el listado, sin `hashedPassword`
- el listado no incluye clientes; la cuenta nueva no entra hasta verificar el correo; 422 con contraseña débil

**Frontend — `fe/src/__tests__/pages/StaffCreateAccountPage.test.tsx` (4 tests)**
- campos del formulario y listado inicial
- errores de validación por campo, correo duplicado, y la cuenta nueva aparece en el listado

### Prueba manual
1. Iniciar sesión como staff → **Nueva cuenta de staff** → se ve el equipo actual.
2. Enviar con el correo de un cliente existente → *"El email ya está registrado."*
3. Crear una cuenta válida → mensaje con el correo y la cuenta aparece arriba como *"Pendiente de verificar"*.
4. Abrir Mailpit, activar la cuenta e iniciar sesión con ella → entra al panel de staff.
5. Iniciar sesión como cliente y escribir `/staff/nueva-cuenta` en la URL → vuelve a `/app`.

---

## 📂 Archivos involucrados

| Capa | Archivo | Cambio en esta HU |
| ---- | ------- | ----------------- |
| BE | `be/src/middlewares/auth.middleware.ts` | ✏️ mensaje de `requireRole` |
| BE | `be/src/modules/auth/auth.schema.ts` | ✏️ `createStaffSchema` normaliza el correo |
| BE | `be/src/modules/users/users.service.ts` | 🆕 `listStaff` |
| BE | `be/src/modules/staff/staff.controller.ts`, `staff.router.ts` | 🆕 `GET /` |
| BE | `be/src/tests/hu-008-creacion-staff.test.ts` | 🆕 |
| FE | `fe/src/pages/staff/StaffCreateAccountPage.tsx` | ✏️ validaciones, listado, mensaje |
| FE | `fe/src/api/staff.ts`, `fe/src/types/staff.ts` | 🆕 `listStaff`, `StaffSummary` |
| FE | `fe/src/__tests__/pages/StaffCreateAccountPage.test.tsx` | 🆕 |
| Docs | `HU-008…md`, `RF-008…md`, `api-endpoints.md` | ✏️ |

---

## 🏁 Definición de Hecho (DoD)

- [x] Todos los criterios de aceptación verificados.
- [x] Pruebas automáticas en verde.
- [x] Sin errores de lint y build correcto.
- [x] Mergeado a `develop` (`f69767a`).
- [x] Documentación actualizada.
- [ ] PR revisado por otro integrante en GitHub (pendiente).
