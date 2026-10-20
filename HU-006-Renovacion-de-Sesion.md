# HU-006 — Renovación de Sesión

> 👤 **Responsable:** Yesid Valencia · 🌿 **Rama:** `feature/HU-006-renovacion-sesion` · 🔀 **Merge a develop:** `0863a3e`

## 📋 Identificación

| Campo              | Valor                                   |
| ------------------ | --------------------------------------- |
| **ID**             | HU-006                                  |
| **Título**         | Renovación de sesión                    |
| **Módulo**         | Autenticación                           |
| **Prioridad**      | Media                                   |
| **Estado**         | ✅ Terminada (en `develop`)              |
| **RF asociado**    | RF-006                                  |
| **Depende de**     | HU-002 (login entrega los tokens), HU-004 (refresh anteriores al cambio de contraseña) |
| **Responsable**    | Yesid Valencia                          |
| **Commits**        | 6                                       |
| **Tests nuevos**   | 7 backend + 6 frontend                  |

---

## 📖 Historia

> **Como** usuario con sesión iniciada,
> **quiero** que mi sesión se mantenga activa mientras uso la app,
> **para** no tener que iniciar sesión de nuevo cada 15 minutos.

---

## ✅ Criterios de Aceptación

| CA | Criterio | Estado | Cómo se verifica |
| -- | -------- | ------ | ---------------- |
| CA-006.1 | `accessToken` expirado + `refreshToken` válido → se renueva solo, sin que lo note | ✅ **corregido** | ambos archivos de test |
| CA-006.2 | `refreshToken` expirado → login con *"Tu sesión expiró. Inicia sesión de nuevo para continuar."* | ✅ **corregido** | ambos archivos de test |
| CA-006.3 | Un corte de red durante la renovación **no** cierra la sesión *(nuevo)* | ✅ **nuevo** | `axios-refresh.test.tsx` |

---

## 🛠️ Qué se desarrolló

### 1. 🐞 El límite de intentos del login también bloqueaba la renovación (CA-006.1)
- **Causa:** el rate limit de `/api/v1/auth` (10 peticiones cada 15 min **por IP**, compartidas entre todos los endpoints de auth) también contaba `/auth/refresh`. En el spa, todo el staff sale a internet por la **misma IP**: unos pocos logins bastaban para que el refresh respondiera **429**, y el frontend sacaba a todos al login.
- **Solución:** `/auth/refresh` ya no cuenta en el límite de login y tiene uno propio, más amplio (100 cada 15 min). Una prueba agota el límite del login y comprueba que el refresh sigue respondiendo 200. **Sin la corrección, esa prueba falla con 429.**

### 2. 🐞 Cualquier fallo del refresh cerraba la sesión (CA-006.3)
- **Problema:** el interceptor de Axios (`fe/src/api/axios.ts`) borraba los tokens y mandaba al login ante **cualquier** error del refresh: sin internet, un 429 o un 500. Aunque la sesión seguía siendo válida, el usuario perdía lo que estaba haciendo.
- **Solución:** la sesión solo se cierra si el backend **rechaza** el refresh token (401/403). En los demás casos, la acción falla con su mensaje (*"No se pudo conectar con el servidor."*) y los tokens se conservan.

### 3. El login no decía por qué se había cerrado la sesión (CA-006.2)
- **Problema:** se redirigía a `/login` sin ningún mensaje.
- **Solución:** se redirige a `/login?sesion=expirada` y el login muestra *"Tu sesión expiró. Inicia sesión de nuevo para continuar."* Si ya está en `/login`, no recarga.

### 4. Lo que ya funcionaba y quedó cubierto con pruebas
- Si varias peticiones reciben 401 a la vez, se hace **un solo** refresh y todas lo esperan.
- El backend rechaza un refresh expirado, un access token enviado como refresh, uno firmado con otra clave y uno de una cuenta eliminada.
- Duraciones: access 15 min, refresh 7 días.

### ⚠️ Límite conocido (documentado en RF-006)
Los tokens son JWT sin estado: al rotar, el refresh token anterior **no** se invalida; sigue sirviendo hasta que expira o hasta que el usuario cambia su contraseña (HU-004). Para invalidarlo de verdad habría que guardar los refresh tokens en la base de datos. Queda propuesto para un sprint futuro.

---

## 🧾 Commits

| # | Hash | Tipo | Mensaje | Archivos | Líneas |
| - | ---- | ---- | ------- | -------- | ------ |
| 1 | `e5326f4` | fix | límite propio para /auth/refresh, separado del de login | `be/src/app.ts` | +24 −1 |
| 2 | `7506680` | fix | cerrar la sesión solo cuando el backend rechaza el refresh token | `fe/src/api/axios.ts` | +31 −6 |
| 3 | `82d2f11` | feat | aviso de sesión expirada en el login | `LoginPage.tsx` | +12 −1 |
| 4 | `8c5ec53` | test | pruebas de aceptación de la renovación de sesión | `hu-006-renovacion-sesion.test.ts` | +124 |
| 5 | `e7f6455` | test | pruebas del interceptor y del aviso en el login | `axios-refresh.test.tsx` | +113 |
| 6 | `27bded8` | docs | límite propio del refresh, cierre de sesión solo por rechazo y límite de la rotación | `HU-006…md`, `RF-006…md`, `api-endpoints.md` | +39 −18 |

**Autor de todos los commits:** Yesid Valencia `<ysvalenciarejercito@gmail.com>`

> ℹ️ Al integrar a `develop` hubo un conflicto en `LoginPage.tsx` con HU-005, porque las dos historias agregan un aviso en el mismo lugar. Se resolvió dejando ambos avisos (merge `0863a3e`).

---

## 📏 Reglas de Negocio

| ID     | Regla |
| ------ | ----- |
| RN-060 | El refresh se verifica con `JWT_REFRESH_SECRET`, distinto al del access token. |
| RN-061 | El payload debe tener `type === "refresh"`. |
| RN-062 | Cuenta eliminada → 401. |
| RN-063 | Rotación: cada refresh entrega un `refreshToken` nuevo. |
| RN-064 | El `accessToken` dura 15 minutos. |
| RN-065 | El `refreshToken` dura 7 días. |
| RN-066 | *(nueva)* `/auth/refresh` tiene su propio rate limit (100 / 15 min) y no consume el del login. |
| RN-067 | *(nueva)* El frontend solo cierra la sesión si el refresh responde 401/403. |
| RN-068 | *(HU-004)* Se rechazan los refresh emitidos antes del último cambio de contraseña. |

---

## 🔄 Flujo técnico

```
Cualquier petición ──▶ 401 (access expirado)
        │
        ▼ interceptor de Axios (una sola vez por petición)
   ¿hay un refresh en curso? ── sí ──▶ espera ese mismo
        │ no
        ▼
   POST /auth/refresh { refreshToken }
        ├─ 200 ──▶ guarda los tokens nuevos ──▶ repite la petición original  (CA-006.1)
        ├─ 401/403 ──▶ borra tokens ──▶ /login?sesion=expirada              (CA-006.2)
        └─ red / 429 / 5xx ──▶ conserva tokens ──▶ la petición falla con su mensaje (CA-006.3)

Backend /auth/refresh
   refreshRateLimit (100 / 15 min) ──▶ validate ──▶ verifyRefreshToken
     firma o expiración inválida, type ≠ refresh ──▶ 401
     usuario no existe ──▶ 401
     iat < password_changed_at ──▶ 401
     ──▶ 200 { accessToken, refreshToken, tokenType }
```

---

## 🧪 Pruebas

**Backend — `be/src/tests/hu-006-renovacion-sesion.test.ts` (7 tests)**
- el access token nuevo funciona en `/users/me`
- duraciones de 15 min y 7 días
- 401 con refresh expirado, con un access token, firmado con otra clave y de una cuenta eliminada
- agotar el límite del login no bloquea el refresh (enciende el rate limit solo para esa prueba)

**Frontend — `fe/src/__tests__/api/axios-refresh.test.tsx` (6 tests)**
- renueva y repite la petición; varias peticiones comparten un refresh
- refresh rechazado → borra tokens y va a `/login?sesion=expirada`
- corte de red → no borra tokens ni redirige
- el login muestra (o no) el aviso de sesión expirada

### Prueba manual
1. Iniciar sesión y abrir DevTools → Application → Local Storage.
2. Cambiar una letra del `accessToken` y navegar a otra sección → la app sigue funcionando y el `accessToken` cambió solo.
3. Cambiar también una letra del `refreshToken` y navegar → llega al login con *"Tu sesión expiró…"*.

---

## 📂 Archivos involucrados

| Capa | Archivo | Cambio en esta HU |
| ---- | ------- | ----------------- |
| BE | `be/src/app.ts` | ✏️ `authRateLimit` omite `/refresh`, 🆕 `refreshRateLimit` |
| BE | `be/src/tests/hu-006-renovacion-sesion.test.ts` | 🆕 |
| FE | `fe/src/api/axios.ts` | ✏️ `isSessionRejected`, `endSession`, `SESSION_EXPIRED_PATH` |
| FE | `fe/src/pages/LoginPage.tsx` | ✏️ aviso `?sesion=expirada` |
| FE | `fe/src/__tests__/api/axios-refresh.test.tsx` | 🆕 |
| Docs | `HU-006…md`, `RF-006…md`, `api-endpoints.md` | ✏️ |

---

## 🏁 Definición de Hecho (DoD)

- [x] Todos los criterios de aceptación verificados.
- [x] Pruebas automáticas en verde.
- [x] Sin errores de lint y build correcto.
- [x] Mergeado a `develop` (`0863a3e`).
- [x] Documentación actualizada.
- [ ] PR revisado por otro integrante en GitHub (pendiente).
