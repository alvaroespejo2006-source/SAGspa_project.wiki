# HU-004 — Cambio de Contraseña

> 👤 **Responsable:** Duvan Doncel · 🌿 **Rama:** `feature/HU-004-cambio-password` · 🔀 **Merge a develop:** `8230595`

## 📋 Identificación

| Campo              | Valor                                   |
| ------------------ | --------------------------------------- |
| **ID**             | HU-004                                  |
| **Título**         | Cambio de contraseña                    |
| **Módulo**         | Autenticación                           |
| **Prioridad**      | Media                                   |
| **Estado**         | ✅ Terminada (en `develop`)              |
| **RF asociado**    | RF-004                                  |
| **Depende de**     | HU-002 (Login — requiere estar autenticado) |
| **Responsable**    | Duvan Doncel                            |
| **Commits**        | 8                                       |
| **Tests nuevos**   | 6 backend + 5 frontend (+1 test existente actualizado) |
| **Migración BD**   | `20261016060000_user_password_changed_at` |

---

## 📖 Historia

> **Como** usuario autenticado (cliente o staff),
> **quiero** cambiar mi contraseña escribiendo la actual y la nueva,
> **para** mantener mi cuenta segura sin tener que cerrar sesión.

---

## ✅ Criterios de Aceptación

| CA | Criterio | Estado | Cómo se verifica |
| -- | -------- | ------ | ---------------- |
| CA-004.1 | Contraseña actual incorrecta → *"La contraseña actual es incorrecta."* y **sigo con la sesión abierta** | ✅ **corregido** | ambos archivos de test |
| CA-004.2 | Nueva igual a la actual → *"La nueva contraseña debe ser diferente a la actual."* | ✅ **alineado** | ambos archivos de test |
| CA-004.3 | Cambio exitoso → mensaje de confirmación; la nueva funciona y la anterior no | ✅ | ambos archivos de test |
| CA-004.4 | Nueva contraseña débil → indica el requisito *(nuevo)* | ✅ **corregido** | ambos archivos de test |
| CA-004.5 | Las demás sesiones abiertas se cierran *(nuevo)* | ✅ **nuevo** | `hu-004-cambio-password.test.ts` |

---

## 🛠️ Qué se desarrolló

### 1. 🐞 Equivocarse de contraseña podía cerrar la sesión (CA-004.1)
- **Causa:** el backend respondía **401** cuando la contraseña actual era incorrecta. El interceptor de Axios (`fe/src/api/axios.ts`) trata todo 401 como "sesión expirada": renovaba los tokens, **reintentaba el cambio** y, si el refresh fallaba, **mandaba al usuario al login**.
- **Solución:** responde **400** con código `INVALID_CURRENT_PASSWORD`. El 401 queda reservado para problemas con el token.

### 2. El mensaje de "nueva = actual" no coincidía (CA-004.2)
- El backend decía *"no puede ser igual a la actual"* y el frontend y la HU decían *"debe ser diferente a la actual"*. Se unificó al texto de la HU.
- **Decisión del equipo:** el RF decía 400, pero esta validación vive en el schema Zod y responde **422**, igual que el resto de validaciones de datos. Se actualizó el RF.

### 3. 🔒 Cambiar la contraseña cierra las demás sesiones (CA-004.5)
- **Problema:** después de cambiar la contraseña, cualquier `refreshToken` emitido antes seguía sirviendo **hasta 7 días**. Si alguien había robado la sesión, la conservaba.
- **Solución:**
  - Nueva columna `users.password_changed_at` (migración `20261016060000_user_password_changed_at`).
  - `change-password` y `reset-password` la actualizan.
  - `/auth/refresh` rechaza los refresh tokens emitidos **antes** de ese momento: 401 *"Tu contraseña cambió. Inicia sesión de nuevo."*
  - `change-password` devuelve **tokens nuevos**; el frontend los guarda, así **esta** sesión sigue activa.
- **Límite conocido:** los access tokens ya emitidos siguen valiendo hasta que expiran (máx. 15 min), porque se validan sin consultar la base.

### 4. 🐞 Mensaje equivocado con los campos vacíos (CA-004.4)
- Con todo vacío, `'' === ''` hacía que apareciera *"debe ser diferente a la actual"* en vez del requisito de fortaleza. Ahora esa comparación solo se hace si la nueva contraseña ya es válida.

---

## 🧾 Commits

| # | Hash | Tipo | Mensaje | Archivos | Líneas |
| - | ---- | ---- | ------- | -------- | ------ |
| 1 | `44337b9` | fix | contraseña actual incorrecta responde 400 INVALID_CURRENT_PASSWORD | `error.middleware.ts`, `auth.service.ts`, `auth.test.ts` | +14 −5 |
| 2 | `d534004` | refactor | mismo mensaje que la HU cuando la nueva es igual a la actual | `auth.schema.ts` | +1 −1 |
| 3 | `27bf6ed` | feat | cerrar las demás sesiones al cambiar la contraseña | `schema.prisma`, migración, `auth.controller.ts`, `auth.service.ts`, `security.ts` | +45 −8 |
| 4 | `73967e6` | feat | guardar los tokens nuevos después de cambiar la contraseña | `fe/src/api/auth.ts` | +7 −1 |
| 5 | `acd2620` | fix | orden de las validaciones de la nueva contraseña | `ChangePasswordPage.tsx` | +4 −2 |
| 6 | `609b5c2` | test | pruebas de aceptación del cambio de contraseña | `hu-004-cambio-password.test.ts` | +138 |
| 7 | `2c0b006` | test | pruebas de la página de cambio de contraseña | `ChangePasswordPage.test.tsx` | +104 |
| 8 | `9ea3f99` | docs | 400 por contraseña actual incorrecta y cierre de sesiones | `HU-004…md`, `RF-004…md`, `api-endpoints.md`, `database-schema.md` | +55 −21 |

**Autor de todos los commits:** Duvan-Doncel `<valentinapaiba1227@gmail.com>`

> ⚠️ Esta HU incluye una **migración de base de datos**. Después de bajar `develop`, cada integrante debe ejecutar:
> ```bash
> cd be && pnpm db:migrate && pnpm db:generate
> ```
> Con Docker basta con `docker compose up -d --build`, porque el entrypoint aplica las migraciones.

---

## 📏 Reglas de Negocio

| ID     | Regla                                                                                 |
| ------ | ------------------------------------------------------------------------------------- |
| RN-030 | Requiere `accessToken` válido. El `userId` sale **solo** del token, nunca del body.   |
| RN-031 | `currentPassword` debe coincidir con el hash guardado.                                |
| RN-032 | `newPassword` cumple los mismos requisitos que en el registro.                        |
| RN-033 | `newPassword` no puede ser igual a `currentPassword`.                                 |
| RN-034 | La nueva se guarda como hash bcrypt (12 rondas).                                      |
| RN-035 | *(nueva)* Al cambiar o restablecer la contraseña, los refresh tokens anteriores dejan de servir. |
| RN-036 | *(nueva)* Contraseña actual incorrecta → **400**, no 401.                              |

---

## 🔄 Flujo técnico

```
ChangePasswordPage ──(valida)──▶ authApi.changePassword() ──▶ POST /api/v1/auth/change-password
                                                                 │  Authorization: Bearer <access>
          authenticate (JWT) ─────────────── falla ──▶ 401 (el interceptor intenta refresh)
          validate(changePasswordSchema) ─── falla ──▶ 422 (débil o igual a la actual)
          bcrypt.compare(currentPassword) ── no ────▶ 400 INVALID_CURRENT_PASSWORD
          UPDATE users SET hashed_password, password_changed_at = now()
          genera accessToken + refreshToken nuevos
                                                                 ▼
          200 { message, data: { accessToken, refreshToken } } ──▶ localStorage (sesión actual sigue)

Otra sesión: POST /auth/refresh con un refresh anterior
          iat < password_changed_at ──▶ 401 "Tu contraseña cambió. Inicia sesión de nuevo."
```

---

## 🔌 Contrato de la API

`POST /api/v1/auth/change-password` — **requiere** `Authorization: Bearer <accessToken>`.

```json
{ "currentPassword": "Secreta123", "newPassword": "NuevaClave456" }
```

**200**
```json
{
  "success": true,
  "message": "Contraseña actualizada correctamente.",
  "data": { "accessToken": "eyJ...", "refreshToken": "eyJ...", "tokenType": "bearer" }
}
```

| Código | Cuándo | `error.code` |
| ------ | ------ | ------------ |
| 200 | Cambio exitoso | — |
| 400 | Contraseña actual incorrecta | `INVALID_CURRENT_PASSWORD` |
| 401 | Sin token, o token inválido / expirado | `UNAUTHORIZED` |
| 422 | Nueva débil o igual a la actual | `VALIDATION_ERROR` |

---

## 🧪 Pruebas

**Backend — `be/src/tests/hu-004-cambio-password.test.ts` (6 tests)**
- 400 `INVALID_CURRENT_PASSWORD` con la contraseña actual incorrecta
- 422 con el mensaje de la HU si la nueva es igual a la actual
- 422 si la nueva es débil
- el login funciona con la nueva y falla con la anterior
- cambia la contraseña del dueño del token aunque el body traiga otro `userId`
- los refresh tokens anteriores se rechazan y los nuevos funcionan

**Actualizado:** `auth.test.ts` → *"should return 400 when current password is wrong"* (antes esperaba 401).

**Frontend — `fe/src/__tests__/pages/ChangePasswordPage.test.tsx` (5 tests)**
- error del servidor, nueva = actual, éxito, campos vacíos y confirmación distinta

### Prueba manual
1. Iniciar sesión en **dos navegadores** con la misma cuenta.
2. En el navegador A, ir a `/change-password` y escribir mal la contraseña actual → error, **sin** salir al login.
3. Cambiarla correctamente en A → *"Contraseña cambiada correctamente."*
4. Esperar 15 minutos (o borrar `accessToken` en el `localStorage` de B) y navegar en B → B vuelve al login.

---

## 📂 Archivos involucrados

| Capa | Archivo | Cambio en esta HU |
| ---- | ------- | ----------------- |
| BD | `be/prisma/schema.prisma` | 🆕 `User.passwordChangedAt` |
| BD | `be/prisma/migrations/20261016060000_user_password_changed_at/migration.sql` | 🆕 |
| BE | `be/src/modules/auth/auth.service.ts` | ✏️ `changeUserPassword`, `refreshTokens`, `resetUserPassword` |
| BE | `be/src/modules/auth/auth.controller.ts` | ✏️ devuelve tokens |
| BE | `be/src/modules/auth/auth.schema.ts` | ✏️ mensaje |
| BE | `be/src/utils/security.ts` | ✏️ `verifyRefreshToken` devuelve `iat` |
| BE | `be/src/middlewares/error.middleware.ts` | ✏️ `BadRequestError(message, code?)` |
| BE | `be/src/tests/hu-004-cambio-password.test.ts` | 🆕 |
| FE | `fe/src/api/auth.ts` | ✏️ guarda los tokens nuevos |
| FE | `fe/src/pages/ChangePasswordPage.tsx` | ✏️ orden de validaciones |
| FE | `fe/src/__tests__/pages/ChangePasswordPage.test.tsx` | 🆕 |
| Docs | `HU-004…md`, `RF-004…md`, `api-endpoints.md`, `database-schema.md` | ✏️ |

---

## 🏁 Definición de Hecho (DoD)

- [x] Todos los criterios de aceptación verificados.
- [x] Pruebas automáticas en verde.
- [x] Sin errores de lint y build correcto.
- [x] Migración probada (`prisma migrate diff` sin diferencias contra el schema).
- [x] Mergeado a `develop` (`8230595`).
- [x] Documentación actualizada.
- [ ] PR revisado por otro integrante en GitHub (pendiente).
