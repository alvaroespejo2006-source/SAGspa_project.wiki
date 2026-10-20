# HU-007 — Perfil de Usuario

> 👤 **Responsable:** Juan Rodriguez · 🌿 **Rama:** `feature/HU-007-perfil-usuario` · 🔀 **Merge a develop:** `07149bf`

## 📋 Identificación

| Campo              | Valor                                   |
| ------------------ | --------------------------------------- |
| **ID**             | HU-007                                  |
| **Título**         | Perfil de usuario                       |
| **Módulo**         | Autenticación                           |
| **Prioridad**      | Media                                   |
| **Estado**         | ✅ Terminada (en `develop`)              |
| **RF asociado**    | RF-007                                  |
| **Depende de**     | HU-002 (login), HU-006 (renovación de sesión) |
| **Responsable**    | Juan Rodriguez                          |
| **Commits**        | 7                                       |
| **Tests nuevos**   | 10 backend + 5 frontend                 |

---

## 📖 Historia

> **Como** usuario autenticado,
> **quiero** que la app muestre mis datos (nombre, correo, rol),
> **para** confirmar que inicié sesión con la cuenta correcta.

---

## ✅ Criterios de Aceptación

| CA | Criterio | Estado | Cómo se verifica |
| -- | -------- | ------ | ---------------- |
| CA-007.1 | Tras iniciar sesión veo mi nombre en la cabecera | ✅ **corregido** (no se veía en celular) | ambos archivos de test |
| CA-007.2 | Token manipulado o corrupto → me lleva al login | ✅ **corregido** | ambos archivos de test |

---

## 🛠️ Qué se desarrolló

### 1. 🐞 En el celular no se veía el nombre (CA-007.1)
- **Causa:** el nombre en `Navbar.tsx` tenía la clase `hidden sm:flex`, que lo oculta en pantallas de menos de 640 px. En un celular la cabecera solo mostraba el icono de salir.
- **Solución:** el nombre se ve en todos los tamaños (recortado si es muy largo). Desde 640 px también se ven el **rol** y el **correo** (*"Cliente · ana@correo.com"*), que pide la historia y antes no aparecían.

### 2. 🐞 `/users/me` respondía 404 cuando la cuenta ya no existía (CA-007.2)
- **Problema:** el RF-007 dice que una cuenta eliminada responde **401**, pero el código respondía **404**. Para el frontend no es lo mismo: un 401 lo trata como sesión inválida y lleva al login.
- **Solución:** responde 401 *"Tu sesión no es válida. Inicia sesión de nuevo."*

### 3. Mensajes del middleware en inglés y algoritmo fijo (CA-007.2)
- Los 401 decían *"Missing or invalid Authorization header"* o *"Invalid or expired token"*, y el frontend muestra el mensaje tal cual. Ahora están en español.
- `jwt.verify` acepta **solo HS256**: un token manipulado no puede elegir otro algoritmo en su cabecera. Una prueba confirma que un token sin firma (`alg: none`) se rechaza.

### 4. 🐞 Sin conexión, al recargar se perdía la sesión
- **Problema:** al cargar la app, si `getMe()` fallaba **por cualquier motivo** (incluso con el servidor caído), `AuthContext` borraba los tokens.
- **Solución:** solo los borra si el backend responde 401/403. Sin conexión, las rutas protegidas igual llevan al login, pero al recargar con conexión la sesión vuelve. Es el mismo criterio que HU-006 aplicó al interceptor.

---

## 🧾 Commits

| # | Hash | Tipo | Mensaje | Archivos | Líneas |
| - | ---- | ---- | ------- | -------- | ------ |
| 1 | `cf704b0` | fix | mensajes del middleware de autenticación en español y solo HS256 | `auth.middleware.ts` | +9 −4 |
| 2 | `28bc71d` | fix | /users/me responde 401 si la cuenta del token ya no existe | `users.service.ts` | +5 −2 |
| 3 | `00328a1` | fix | mostrar nombre, rol y correo en la cabecera, también en celular | `Navbar.tsx` | +18 −4 |
| 4 | `b8f298b` | fix | borrar la sesión al cargar el perfil solo si el token fue rechazado | `AuthContext.tsx` | +10 −3 |
| 5 | `3711e0d` | test | pruebas de aceptación del perfil de usuario | `hu-007-perfil-usuario.test.ts` | +135 |
| 6 | `90f20b1` | test | pruebas de la cabecera y de la carga del perfil | `UserProfile.test.tsx` | +110 |
| 7 | `f5affc7` | docs | mensajes de 401, cuenta eliminada, cabecera y respuesta real de /users/me | `HU-007…md`, `RF-007…md`, `api-endpoints.md` | +40 −16 |

**Autor de todos los commits:** Juan Rodriguez `<wikimrpikels@gmail.com>`

---

## 📏 Reglas de Negocio

| ID     | Regla |
| ------ | ----- |
| RN-070 | Requiere access token válido; el `userId` sale solo del token. |
| RN-071 | La respuesta nunca incluye `hashedPassword`. |
| RN-072 | La respuesta incluye `role` e `isEmailVerified`. |
| RN-073 | El `userId` viene del token, nunca de la URL ni del body (evita IDOR). |
| RN-074 | *(nueva)* Solo HS256; un token manipulado, sin firma o de tipo `refresh` → 401. |
| RN-075 | *(nueva)* El frontend solo borra la sesión si `/users/me` responde 401/403. |

---

## 🔄 Flujo técnico

```
App carga ──▶ ¿hay accessToken? ── no ──▶ visitante
                   │ sí
                   ▼
           GET /users/me  (Authorization: Bearer <access>)
             authenticate: HS256 + firma + type=access ── falla ──▶ 401
               └─ interceptor (HU-006) intenta refresh ── falla ──▶ /login?sesion=expirada
             usuario no existe ──▶ 401 (antes 404)
             200 { firstName, lastName, email, role, … }
                   ▼
           AuthContext.user ──▶ Navbar: "Ana" + "Cliente · ana@correo.com"

getMe() falla:
   401/403 ──▶ borra tokens, user = null ──▶ ProtectedRoute ──▶ /login   (CA-007.2)
   red     ──▶ conserva tokens, user = null ──▶ /login (al recargar con conexión, vuelve)
```

---

## 🔌 Contrato de la API

`GET /api/v1/users/me` — **requiere** `Authorization: Bearer <accessToken>`.

**200**
```json
{
  "success": true,
  "data": {
    "id": "uuid", "documentId": "1000000001", "firstName": "Ana", "lastName": "Ríos",
    "phone": "3001234567", "email": "ana@correo.com", "role": "client",
    "isEmailVerified": true, "createdAt": "…", "updatedAt": "…"
  }
}
```

| Código | Cuándo | Mensaje |
| ------ | ------ | ------- |
| 401 | Sin header `Authorization` | Debes iniciar sesión para continuar. |
| 401 | Token manipulado, corrupto, sin firma o expirado | Tu sesión no es válida o expiró. Inicia sesión de nuevo. |
| 401 | Refresh token en lugar de access token | Tu sesión no es válida. Inicia sesión de nuevo. |
| 401 | La cuenta ya no existe *(antes 404)* | Tu sesión no es válida. Inicia sesión de nuevo. |

---

## 🧪 Pruebas

**Backend — `be/src/tests/hu-007-perfil-usuario.test.ts` (10 tests)**
- datos del cliente sin `hashedPassword`; `role: "staff"` para staff
- 401: sin token, manipulado (rol cambiado), corrupto, sin firma, refresh en lugar de access, expirado y cuenta eliminada
- `?id=<otro>` en la URL no cambia el perfil devuelto (IDOR)

**Frontend — `fe/src/__tests__/components/UserProfile.test.tsx` (5 tests)**
- la cabecera muestra nombre, rol y correo (cliente y staff) y no está oculta en celular
- token inválido → login y tokens borrados; servidor caído → tokens conservados

### Prueba manual
1. Iniciar sesión como cliente → la cabecera dice el nombre y *"Cliente · correo"*.
2. DevTools → modo celular (por ejemplo, 375 px) → el nombre se sigue viendo.
3. Cambiar una letra del `accessToken` **y** del `refreshToken` en Local Storage y recargar → llega al login.

---

## 📂 Archivos involucrados

| Capa | Archivo | Cambio en esta HU |
| ---- | ------- | ----------------- |
| BE | `be/src/middlewares/auth.middleware.ts` | ✏️ mensajes en español, `algorithms: ['HS256']` |
| BE | `be/src/modules/users/users.service.ts` | ✏️ 401 si la cuenta no existe |
| BE | `be/src/tests/hu-007-perfil-usuario.test.ts` | 🆕 |
| FE | `fe/src/components/layout/Navbar.tsx` | ✏️ nombre, rol y correo |
| FE | `fe/src/context/AuthContext.tsx` | ✏️ borra la sesión solo con 401/403 |
| FE | `fe/src/__tests__/components/UserProfile.test.tsx` | 🆕 |
| Docs | `HU-007…md`, `RF-007…md`, `api-endpoints.md` | ✏️ |

---

## 🏁 Definición de Hecho (DoD)

- [x] Todos los criterios de aceptación verificados.
- [x] Pruebas automáticas en verde.
- [x] Sin errores de lint y build correcto.
- [x] Mergeado a `develop` (`07149bf`).
- [x] Documentación actualizada.
- [ ] PR revisado por otro integrante en GitHub (pendiente).
