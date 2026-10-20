# HU-005 — Recuperación de Contraseña

> 👤 **Responsable:** Alvaro Espejo · 🌿 **Rama:** `feature/HU-005-recuperacion-password` · 🔀 **Merge a develop:** `1549f56`

## 📋 Identificación

| Campo              | Valor                                   |
| ------------------ | --------------------------------------- |
| **ID**             | HU-005                                  |
| **Título**         | Recuperación de contraseña              |
| **Módulo**         | Autenticación                           |
| **Prioridad**      | Media                                   |
| **Estado**         | ✅ Terminada (en `develop`)              |
| **RF asociado**    | RF-005                                  |
| **Depende de**     | HU-001 (cuenta registrada), HU-004 (`passwordChangedAt` cierra sesiones) |
| **Responsable**    | Alvaro Espejo                           |
| **Commits**        | 8                                       |
| **Tests nuevos**   | 8 backend + 6 frontend                  |
| **Endpoint nuevo** | `POST /api/v1/auth/reset-password/validate` |

---

## 📖 Historia

> **Como** usuario que olvidó su contraseña,
> **quiero** solicitar un enlace de recuperación a mi correo y definir una nueva contraseña,
> **para** recuperar el acceso a mi cuenta sin depender del staff.

---

## ✅ Criterios de Aceptación

| CA | Criterio | Estado | Cómo se verifica |
| -- | -------- | ------ | ---------------- |
| CA-005.1 | Al pedir el enlace veo *"Si el correo está registrado, recibirás un enlace de recuperación."* exista o no el correo | ✅ **alineado** | ambos archivos de test |
| CA-005.2 | Enlace con más de 1 hora → al **abrirlo** veo que expiró | ✅ **corregido** | ambos archivos de test |
| CA-005.3 | Enlace válido + contraseña correcta → login con mensaje de éxito | ✅ **corregido** | ambos archivos de test |
| CA-005.4 | Enlace ya usado → lo indica y deja pedir otro *(nuevo)* | ✅ **nuevo** | `hu-005-recuperacion-password.test.ts` |

---

## 🛠️ Qué se desarrolló

### 1. El aviso de "enlace expirado" llegaba tarde y era genérico (CA-005.2)
- **Problema:** el backend respondía lo mismo para todo: *"El token es inválido o ha expirado."* Además, el usuario solo se enteraba **después** de escribir dos veces la nueva contraseña.
- **Solución:**
  - Cada caso tiene su código, igual que la verificación de email en HU-003: `TOKEN_INVALID`, `TOKEN_ALREADY_USED`, `TOKEN_EXPIRED`.
  - Nuevo endpoint `POST /auth/reset-password/validate`, que revisa el enlace **sin consumirlo**. `/reset-password` lo llama al abrirse: si el enlace no sirve, muestra el motivo y el botón *"Solicitar un nuevo enlace"* en lugar del formulario.
  - El token va en el body (POST), no en la URL, para que no quede en los logs de acceso.

### 2. Al terminar no se llegaba al login con el mensaje (CA-005.3)
- **Problema:** la página mostraba el éxito 2,5 segundos y luego saltaba al login **sin ningún mensaje**.
- **Solución:** redirige de inmediato a `/login` pasando el mensaje en el `state` del router. El login muestra *"Contraseña restablecida correctamente. Ya puedes iniciar sesión con tu nueva contraseña."*

### 3. Solo servía el último enlace pedido (RN-056)
- **Problema:** si el usuario pedía el correo tres veces, los tres enlaces quedaban activos durante una hora.
- **Solución:** al pedir uno nuevo, los anteriores sin usar se marcan como usados (en la misma transacción que crea el nuevo).

### 4. Mensajes y validaciones de `/forgot-password` (CA-005.1)
- El texto de la API y de la pantalla no coincidía con la HU (*"…en breve"*, *"Si el email existe…"*). Se unificó al de la HU.
- 🐞 **Mismo bug que HU-002:** el schema aplicaba `.email()` antes de `.trim()`, así que un correo pegado con espacios respondía 422. Ahora primero normaliza.
- La pantalla aceptaba cualquier texto que tuviera una `@`; ahora usa la misma regla de correo que el registro.
- 🐞 Si se superaba el límite de intentos (429), la pantalla igual decía *"recibirás un enlace"*. Ahora muestra el aviso del límite.
- La nueva contraseña indica **qué requisito falta** (mismo helper que HU-001: `fe/src/utils/password.ts`).

---

## 🧾 Commits

| # | Hash | Tipo | Mensaje | Archivos | Líneas |
| - | ---- | ---- | ------- | -------- | ------ |
| 1 | `407c0ff` | fix | normalizar el correo y usar el mensaje de la HU en forgot-password | `auth.schema.ts`, `auth.controller.ts` | +5 −2 |
| 2 | `621d2b8` | feat | diferenciar enlace inválido, usado y expirado, y endpoint para validarlo | `auth.service.ts`, `auth.controller.ts`, `auth.router.ts`, `auth.schema.ts` | +88 −19 |
| 3 | `b3355a5` | feat | revisar el enlace al abrir /reset-password e indicar qué requisito falta | `ResetPasswordPage.tsx`, `api/auth.ts`, `types/auth.ts` | +80 −14 |
| 4 | `2a85463` | feat | mostrar en el login el mensaje de contraseña restablecida | `LoginPage.tsx` | +16 −1 |
| 5 | `c986c14` | fix | mensaje de la HU, validación del correo y aviso de límite en /forgot-password | `ForgotPasswordPage.tsx` | +22 −6 |
| 6 | `15e2663` | test | pruebas de aceptación de la recuperación de contraseña | `hu-005-recuperacion-password.test.ts` | +147 |
| 7 | `7165101` | test | pruebas de la recuperación de contraseña | `PasswordRecovery.test.tsx` | +139 |
| 8 | `2da642c` | docs | códigos de error del enlace, endpoint de validación y mensajes reales | `HU-005…md`, `RF-005…md`, `api-endpoints.md` | +73 −19 |

**Autor de todos los commits:** Alvaro Enrique `<alvaroespejo2006@gmail.com>`

---

## 📏 Reglas de Negocio

| ID     | Regla |
| ------ | ----- |
| RN-050 | `forgot-password` siempre responde 200 con el mismo mensaje — no revela si el correo existe. |
| RN-051 | El enlace expira 1 hora después de crearse. |
| RN-052 | El enlace es de un solo uso. |
| RN-053 | La nueva contraseña cumple los mismos requisitos que en el registro. |
| RN-054 | El token se genera con `crypto.randomBytes(32)` (256 bits). |
| RN-055 | Todos los endpoints de recuperación tienen rate limit. |
| RN-056 | *(nueva)* Al pedir un enlace nuevo, los anteriores sin usar dejan de servir. |
| RN-057 | *(nueva)* Cada fallo del enlace tiene su propio código de error. |

---

## 🔄 Flujo técnico

```
/forgot-password ──▶ POST /auth/forgot-password { email }
        trim + minúsculas + formato ── falla ──▶ 422
        ¿existe el usuario? ── no ──▶ 200 (mismo mensaje)
        UPDATE tokens anteriores SET used = true   ┐ una transacción
        INSERT token nuevo (expira en 1 h)          ┘
        correo con {FRONTEND_URL}/reset-password?token=…  ──▶ 200

/reset-password?token=… (al abrirse)
        POST /auth/reset-password/validate { token }
          no existe ──▶ 400 TOKEN_INVALID       ┐
          used      ──▶ 400 TOKEN_ALREADY_USED  ├─▶ aviso + "Solicitar un nuevo enlace"
          expirado  ──▶ 400 TOKEN_EXPIRED       ┘
          válido    ──▶ 200 ──▶ muestra el formulario

        POST /auth/reset-password { token, newPassword }
          mismas validaciones del token + fortaleza (422)
          UPDATE users SET hashed_password, password_changed_at   ┐ una transacción
          UPDATE token SET used = true                            ┘
          200 ──▶ navigate('/login', { state: { successMessage } })
```

---

## 🔌 Contrato de la API

`POST /api/v1/auth/reset-password/validate` — **nuevo**, sin autenticación.

```json
{ "token": "9f2c…" }
```

| Código | Cuándo | `error.code` | Mensaje |
| ------ | ------ | ------------ | ------- |
| 200 | Enlace vigente | — | El enlace de recuperación es válido. |
| 400 | No existe | `TOKEN_INVALID` | El enlace de recuperación no es válido. |
| 400 | Ya se usó o se pidió uno más reciente | `TOKEN_ALREADY_USED` | Este enlace ya fue utilizado. Solicita uno nuevo si aún necesitas cambiar tu contraseña. |
| 400 | Más de 1 hora | `TOKEN_EXPIRED` | El enlace de recuperación expiró. Solicita uno nuevo. |
| 422 | Falta el token | `VALIDATION_ERROR` | — |

`POST /api/v1/auth/reset-password` responde los mismos 400, más 422 si la contraseña es débil.

---

## 🧪 Pruebas

**Backend — `be/src/tests/hu-005-recuperacion-password.test.ts` (8 tests)**
- mismo mensaje de la HU para un correo registrado y uno que no existe
- acepta el correo con espacios y mayúsculas
- invalida el enlace anterior al pedir uno nuevo
- `TOKEN_EXPIRED` al validar y al usar un enlace expirado
- `TOKEN_ALREADY_USED` y `TOKEN_INVALID`
- validar un enlace vigente no lo consume
- restablecer: la nueva funciona, la anterior no y el enlace no se reutiliza

**Frontend — `fe/src/__tests__/pages/PasswordRecovery.test.tsx` (6 tests)**
- mensaje genérico, correo mal escrito y aviso de límite de intentos en `/forgot-password`
- enlace expirado al abrir, requisito faltante y redirección al login con el mensaje

### Prueba manual
1. En el login, clic en *"¿Olvidaste tu contraseña?"* y escribir un correo registrado.
2. Abrir Mailpit (http://localhost:8025) y hacer clic en el enlace → aparece el formulario.
3. Pedir el correo **otra vez** y abrir el **primer** enlace → *"Este enlace ya fue utilizado…"*.
4. Con el último enlace, escribir `sinmayus1` → *"A la contraseña le falta: una mayúscula."*
5. Escribir una válida → llega al login con el mensaje verde. Iniciar sesión con la nueva.

---

## 📂 Archivos involucrados

| Capa | Archivo | Cambio en esta HU |
| ---- | ------- | ----------------- |
| BE | `be/src/modules/auth/auth.service.ts` | ✏️ `requestPasswordReset`, `findValidResetToken`, 🆕 `validateResetToken` |
| BE | `be/src/modules/auth/auth.controller.ts` | ✏️ mensaje, 🆕 `validateResetToken` |
| BE | `be/src/modules/auth/auth.router.ts` | 🆕 `POST /reset-password/validate` |
| BE | `be/src/modules/auth/auth.schema.ts` | ✏️ `forgotPasswordSchema`, 🆕 `validateResetTokenSchema` |
| BE | `be/src/tests/hu-005-recuperacion-password.test.ts` | 🆕 |
| FE | `fe/src/pages/ResetPasswordPage.tsx` | ✏️ valida al abrir, requisitos, redirección |
| FE | `fe/src/pages/ForgotPasswordPage.tsx` | ✏️ mensaje, correo, 429 |
| FE | `fe/src/pages/LoginPage.tsx` | ✏️ muestra `successMessage` |
| FE | `fe/src/api/auth.ts`, `fe/src/types/auth.ts` | 🆕 `validateResetToken` |
| FE | `fe/src/__tests__/pages/PasswordRecovery.test.tsx` | 🆕 |
| Docs | `HU-005…md`, `RF-005…md`, `api-endpoints.md` | ✏️ |

---

## 🏁 Definición de Hecho (DoD)

- [x] Todos los criterios de aceptación verificados.
- [x] Pruebas automáticas en verde.
- [x] Sin errores de lint y build correcto.
- [x] Mergeado a `develop` (`1549f56`).
- [x] Documentación actualizada.
- [ ] PR revisado por otro integrante en GitHub (pendiente).
