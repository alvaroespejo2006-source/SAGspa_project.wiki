# HU-003 — Verificación de Email

> 👤 **Responsable:** Juan Rodriguez · 🌿 **Rama:** `feature/HU-003-verificacion-email` · 🔀 **Merge a develop:** `3b8e829`

## 📋 Identificación

| Campo              | Valor                                   |
| ------------------ | --------------------------------------- |
| **ID**             | HU-003                                  |
| **Título**         | Verificación de email                   |
| **Módulo**         | Autenticación                           |
| **Prioridad**      | Alta                                    |
| **Estado**         | ✅ Terminada (en `develop`)              |
| **RF asociado**    | RF-003                                  |
| **Depende de**     | HU-001 (Registro)                       |
| **Habilita a**     | HU-002 (Login)                          |
| **Responsable**    | Juan Rodriguez                          |
| **Commits**        | 7                                       |
| **Tests nuevos**   | 10 backend + 6 frontend                 |

---

## 📖 Historia

> **Como** usuario recién registrado,
> **quiero** hacer clic en el enlace de verificación que llega a mi correo,
> **para** activar mi cuenta y poder iniciar sesión.

---

## ✅ Criterios de Aceptación

| CA | Criterio | Estado | Cómo se verifica |
| -- | -------- | ------ | ---------------- |
| CA-003.1 | Token válido → cuenta activa y mensaje de éxito con enlace al login | ✅ | ambos archivos de test |
| CA-003.2 | Enlace con más de 24 h → mensaje de que **expiró** | ✅ **corregido** | ambos archivos de test |
| CA-003.3 | Enlace ya usado → mensaje de que **ya fue utilizado** | ✅ **corregido** | ambos archivos de test |
| CA-003.4 | Sin token o token inexistente → error claro, no se activa nada *(nuevo)* | ✅ | ambos archivos de test |
| CA-003.5 | Puedo pedir un enlace nuevo si el mío expiró *(nuevo)* | ✅ | ambos archivos de test |

---

## 🛠️ Qué se desarrolló

### 1. Un mensaje distinto para cada fallo del enlace (CA-003.2 y CA-003.3)
- **Antes:** el backend buscaba el token con `used = false AND expiresAt > ahora` en una sola consulta. Si no lo encontraba, **siempre** respondía *"El token de verificación es inválido o ha expirado."*, así que no cumplía la HU ni el RF.
- **Ahora:** busca el token por su valor y evalúa cada caso por separado, con un código propio:

| Caso | Código | Mensaje |
| ---- | ------ | ------- |
| No existe | `TOKEN_INVALID` | *Token de verificación inválido.* |
| Ya se usó | `TOKEN_ALREADY_USED` | *Este enlace ya fue utilizado. Tu cuenta ya está verificada, inicia sesión.* |
| Expiró | `TOKEN_EXPIRED` | *El enlace de verificación ha expirado. Solicita uno nuevo.* |

"Ya se usó" se evalúa antes que "expiró": si el enlace ya activó la cuenta, eso es lo útil para el usuario.
`BadRequestError` ahora acepta un código opcional (`be/src/middlewares/error.middleware.ts`).

### 2. Nuevo endpoint: reenviar el enlace de verificación
- **Problema:** si el enlace de 24 h expiraba, el usuario **no tenía ninguna salida**. No podía iniciar sesión (403) ni volver a registrarse (409, correo duplicado).
- **Solución:** `POST /api/v1/auth/resend-verification { email }`.
  - Si la cuenta existe y no está verificada, invalida los enlaces pendientes y envía uno nuevo.
  - **Siempre** responde el mismo mensaje, para no revelar qué correos están registrados.

### 3. 🐞 Doble verificación en desarrollo (StrictMode)
- **Causa:** en desarrollo React (`StrictMode`) ejecuta los `useEffect` dos veces. La segunda petición encontraba el token ya usado, y la pantalla podía terminar en *"No pudimos verificar tu cuenta"* aunque la cuenta sí se había activado.
- **Solución:** un `useRef` garantiza una sola petición.

### 4. La pantalla reacciona según el código
- `TOKEN_ALREADY_USED` → aviso informativo y botón **"Ir a iniciar sesión"**.
- Enlace expirado, inválido o sin token → el motivo y un **formulario para pedir un enlace nuevo**.

---

## 🧾 Commits

| # | Hash | Tipo | Mensaje | Archivos | Líneas |
| - | ---- | ---- | ------- | -------- | ------ |
| 1 | `6059352` | feat | diferenciar token inválido, usado y expirado al verificar el email | `error.middleware.ts`, `auth.service.ts` | +22 −7 |
| 2 | `b5c1e66` | feat | endpoint para reenviar el correo de verificación | `auth.controller.ts`, `auth.router.ts`, `auth.schema.ts`, `auth.service.ts` | +59 |
| 3 | `33e5ae6` | fix | evitar la doble verificación del token en /verify-email | `VerifyEmailPage.tsx` | +9 −2 |
| 4 | `45e499e` | feat | mensajes por tipo de error y reenvío del enlace en /verify-email | `VerifyEmailPage.tsx`, `api/auth.ts`, `types/auth.ts` | +111 −13 |
| 5 | `a4f6700` | test | pruebas de aceptación de la verificación de email | `hu-003-verificacion-email.test.ts` | +142 |
| 6 | `d0174d2` | test | pruebas de la página de verificación de email | `VerifyEmailPage.test.tsx` | +113 |
| 7 | `e8d333e` | docs | códigos de error por caso y endpoint de reenvío | `HU-003…md`, `RF-003…md`, `api-endpoints.md` | +83 −11 |

**Autor de todos los commits:** Juan Rodriguez `<wikimrpikels@gmail.com>`

---

## 📏 Reglas de Negocio

| ID     | Regla                                                                       |
| ------ | --------------------------------------------------------------------------- |
| RN-040 | El token debe existir en `email_verification_tokens`.                       |
| RN-041 | El token no debe estar expirado (24 h desde su creación).                   |
| RN-042 | El token no debe haber sido usado.                                          |
| RN-043 | Tras verificar, `users.isEmailVerified = true`.                             |
| RN-044 | Tras verificar, el token se marca `used = true`, en la **misma transacción**. |
| RN-045 | *(nueva)* Si el enlace expiró se puede pedir uno nuevo; los pendientes anteriores se invalidan. |
| RN-046 | *(nueva)* El reenvío responde siempre igual (exista o no la cuenta).        |

---

## 🔄 Flujo técnico

```
Correo ──▶ /verify-email?token=abc ──▶ VerifyEmailPage (useRef: 1 sola vez)
                                              │
                                              ▼
                               POST /api/v1/auth/verify-email
                                              │
          ¿existe el token? ─────────── no ──▶ 400 TOKEN_INVALID      ─┐
          ¿used = true? ─────────────── sí ──▶ 400 TOKEN_ALREADY_USED  │ → "Ir a iniciar sesión"
          ¿expiresAt <= ahora? ──────── sí ──▶ 400 TOKEN_EXPIRED      ─┤
          transacción: isEmailVerified=true + used=true                │ → formulario de reenvío
          200 "Email verificado correctamente…"                        │
                                                                       ▼
                               POST /api/v1/auth/resend-verification { email }
                               (invalida enlaces pendientes, envía uno nuevo, siempre 200)
```

---

## 🔌 Contrato de la API

### `POST /api/v1/auth/verify-email`
```json
{ "token": "a3f9c1..." }
```
**200** → `{ "success": true, "message": "Email verificado correctamente. Ya puedes iniciar sesión." }`

**400**
```json
{ "success": false, "error": { "code": "TOKEN_EXPIRED", "message": "El enlace de verificación ha expirado. Solicita uno nuevo." } }
```

### `POST /api/v1/auth/resend-verification` *(nuevo)*
```json
{ "email": "laura@example.com" }
```
**200 (siempre)**
```json
{ "success": true, "message": "Si tu cuenta está pendiente de verificación, te enviamos un nuevo enlace a tu correo." }
```
**422** → correo con formato inválido.

---

## 🧪 Pruebas

**Backend — `be/src/tests/hu-003-verificacion-email.test.ts` (10 tests)**
- activa la cuenta y marca el token como usado
- `TOKEN_EXPIRED` con su propio mensaje
- `TOKEN_ALREADY_USED` al usar el mismo enlace por segunda vez
- prioriza `TOKEN_ALREADY_USED` sobre `TOKEN_EXPIRED`
- `TOKEN_INVALID` si el token no existe
- un token expirado no activa la cuenta
- reenvío: invalida el enlace anterior y el nuevo sí activa la cuenta
- reenvío: responde igual si el correo no existe
- reenvío: no genera enlaces para una cuenta ya verificada
- reenvío: 422 con un correo mal formado

**Frontend — `fe/src/__tests__/pages/VerifyEmailPage.test.tsx` (6 tests)**
- éxito, una sola petición bajo StrictMode, expirado + reenvío, ya usado, sin token y validación del correo

### Prueba manual
1. Registrar una cuenta y abrir el enlace desde Mailpit → *"¡Cuenta verificada!"*.
2. Abrir **el mismo enlace** otra vez → *"Este enlace ya fue utilizado."* con el botón para iniciar sesión.
3. Abrir `/verify-email` sin token → aparece el formulario para pedir un enlace nuevo.

---

## 📂 Archivos involucrados

| Capa | Archivo | Cambio en esta HU |
| ---- | ------- | ----------------- |
| BE | `be/src/middlewares/error.middleware.ts` | ✏️ `BadRequestError(message, code?)` |
| BE | `be/src/modules/auth/auth.service.ts` | ✏️ `verifyEmail` · 🆕 `resendVerificationEmail` |
| BE | `be/src/modules/auth/auth.controller.ts` | 🆕 `resendVerification` |
| BE | `be/src/modules/auth/auth.router.ts` | 🆕 ruta `/resend-verification` |
| BE | `be/src/modules/auth/auth.schema.ts` | 🆕 `resendVerificationSchema` |
| BE | `be/src/tests/hu-003-verificacion-email.test.ts` | 🆕 |
| FE | `fe/src/pages/VerifyEmailPage.tsx` | ✏️ reescrita |
| FE | `fe/src/api/auth.ts`, `fe/src/types/auth.ts` | 🆕 `resendVerification` |
| FE | `fe/src/__tests__/pages/VerifyEmailPage.test.tsx` | 🆕 |
| Docs | `HU-003…md`, `RF-003…md`, `api-endpoints.md` | ✏️ |

---

## 🏁 Definición de Hecho (DoD)

- [x] Todos los criterios de aceptación verificados.
- [x] Pruebas automáticas en verde.
- [x] Sin errores de lint y build correcto.
- [x] Mergeado a `develop` (`3b8e829`).
- [x] Documentación actualizada.
- [ ] PR revisado por otro integrante en GitHub (pendiente).
