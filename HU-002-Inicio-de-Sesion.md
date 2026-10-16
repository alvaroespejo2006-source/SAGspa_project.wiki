# HU-002 — Inicio de Sesión

> 👤 **Responsable:** Yesid Valencia · 🌿 **Rama:** `feature/HU-002-inicio-sesion` · 🔀 **Merge a develop:** `daa8330`

## 📋 Identificación

| Campo              | Valor                                   |
| ------------------ | --------------------------------------- |
| **ID**             | HU-002                                  |
| **Título**         | Inicio de sesión                        |
| **Módulo**         | Autenticación                           |
| **Prioridad**      | Alta                                    |
| **Estado**         | ✅ Terminada (en `develop`)              |
| **RF asociado**    | RF-002                                  |
| **Depende de**     | HU-001 (Registro), HU-003 (Verificación de email) |
| **Habilita a**     | Todas las funciones autenticadas (citas, tienda, panel de staff…) |
| **Responsable**    | Yesid Valencia                          |
| **Commits**        | 6                                       |
| **Tests nuevos**   | 8 backend + 6 frontend                  |

---

## 📖 Historia

> **Como** usuario registrado (cliente o staff),
> **quiero** iniciar sesión con mi correo y contraseña,
> **para** acceder a la vista que me corresponde: el área de cliente (`/app`) si soy cliente, o el panel administrativo (`/staff`) si soy staff.

---

## ✅ Criterios de Aceptación

| CA | Criterio | Estado | Cómo se verifica |
| -- | -------- | ------ | ---------------- |
| CA-002.1 | Formulario con correo, contraseña y botón *"Iniciar sesión"*; valida campos vacíos y correo mal escrito | ✅ **mejorado** | `LoginForm.test.tsx` |
| CA-002.2 | Credenciales inválidas → *"Credenciales inválidas."* sin revelar si el correo existe | ✅ | ambos archivos de test |
| CA-002.3 | Correo sin verificar → 403 *"Debes verificar tu email antes de iniciar sesión…"* | ✅ | `hu-002-login.test.ts` |
| CA-002.4 | Cliente → redirige a `/app` | ✅ | ambos archivos de test |
| CA-002.5 | Staff → redirige a `/staff` | ✅ | ambos archivos de test |
| CA-002.6 | Si el access token expira, se renueva solo con el refresh token | ✅ | `hu-002-login.test.ts` |
| CA-002.7 | El botón se deshabilita mientras carga | ✅ | `LoginForm.test.tsx` |

---

## 🛠️ Qué se desarrolló

### 1. Validación en el cliente (CA-002.1)
- **Antes:** el formulario no validaba nada. Con un campo vacío llegaba al backend y el usuario veía el **JSON crudo** del error 422, por ejemplo `[{"field":"email","message":"..."}]`.
- **Ahora:** muestra el error junto a cada campo (*"El correo es obligatorio."*, *"Ingresa un correo válido…"*, *"La contraseña es obligatoria."*) y no llama a la API hasta que los datos sean válidos. También quita los espacios alrededor del correo antes de enviarlo.

### 2. 🐞 Un correo con espacios daba 422 (bug encontrado por los tests)
- **Causa:** en `loginSchema` el orden era `.email().toLowerCase().trim()`. Zod aplica las reglas en orden, así que validaba el formato **antes** de quitar los espacios.
- **Solución:** `.trim().toLowerCase().email()`. Un correo pegado como `"  LAURA@Example.com "` ahora inicia sesión.

### 3. Mensaje del rate limit en español (RN-027)
- **Antes:** al superar 10 intentos en 15 minutos aparecía *"Too many requests, please try again in 15 minutes"* y la respuesta no tenía `success: false`.
- **Ahora:** `{ success: false, error: { code: "RATE_LIMIT_EXCEEDED", message: "Demasiados intentos. Intenta de nuevo en 15 minutos." } }`.

### 4. Documentación alineada con el código
La HU y el RF hablaban de `ClienteView` y `AdminView`, que ya no existen. Se reemplazaron por las rutas reales `/app` y `/staff`.

---

## 🧾 Commits

| # | Hash | Tipo | Mensaje | Archivos | Líneas |
| - | ---- | ---- | ------- | -------- | ------ |
| 1 | `0b5f31d` | feat | validar correo y contraseña antes de iniciar sesión (CA-002.1) | `LoginForm.tsx` | +29 −1 |
| 2 | `58b2504` | fix | mensaje del rate limit de auth en español y con formato estándar (RN-027) | `app.ts` | +5 −1 |
| 3 | `e0df865` | fix | normalizar el correo antes de validarlo en el login | `auth.schema.ts` | +3 −1 |
| 4 | `5d0cd2b` | test | pruebas de aceptación del inicio de sesión | `hu-002-login.test.ts` | +145 |
| 5 | `ba150ef` | test | pruebas del formulario de inicio de sesión | `LoginForm.test.tsx` | +106 |
| 6 | `97d1b13` | docs | rutas reales /app y /staff, responsable y respuestas de la API | `HU-002…md`, `RF-002…md` | +40 −20 |

**Autor de todos los commits:** Yesid Valencia `<ysvalenciarejercito@gmail.com>`

---

## 📏 Reglas de Negocio

| ID     | Regla                                                                                         |
| ------ | --------------------------------------------------------------------------------------------- |
| RN-020 | Si el correo no existe → **401** con mensaje genérico.                                        |
| RN-021 | Si la contraseña no coincide (bcrypt) → **401** genérico.                                     |
| RN-022 | El mensaje es siempre *"Credenciales inválidas."*; la respuesta es idéntica en ambos casos.   |
| RN-023 | Contraseña correcta pero `isEmailVerified = false` → **403**.                                 |
| RN-024 | `accessToken` dura **15 minutos**.                                                            |
| RN-025 | `refreshToken` dura **7 días**.                                                               |
| RN-026 | Ambos tokens llevan `sub` (userId) y `role`, firmados con *secrets* distintos.                |
| RN-027 | Rate limit: 10 peticiones por IP cada 15 minutos en `/api/v1/auth/*`.                         |

---

## 🔄 Flujo técnico

```
LoginForm.tsx ──(valida en el cliente)──▶ AuthContext.login() ──▶ POST /api/v1/auth/login
                                                                       │
          validate(loginSchema) ─── falla ──▶ 422                       │
          busca usuario por email                                       │
          bcrypt.compare (contra un hash falso si no existe) ─ no ──▶ 401
          isEmailVerified? ─────────────────────────────────── no ──▶ 403
          genera accessToken (15 min) + refreshToken (7 días)
                                                                       ▼
          200 { success, data: { accessToken, refreshToken, user: { role } } }
                                                                       │
LoginPage: navigate(role === 'staff' ? '/staff' : '/app')  ◀───────────┘

Peticiones siguientes: Axios añade "Authorization: Bearer <accessToken>".
Si recibe 401 → POST /auth/refresh → reintenta una vez (fe/src/api/axios.ts).
```

---

## 🔌 Contrato de la API

`POST /api/v1/auth/login` — sin autenticación.

```json
{ "email": "laura@example.com", "password": "Secreta123" }
```

**200**
```json
{
  "success": true,
  "data": {
    "accessToken": "eyJ...",
    "refreshToken": "eyJ...",
    "tokenType": "bearer",
    "user": { "id": "uuid", "firstName": "Laura", "role": "client", "isEmailVerified": true }
  }
}
```

| Código | Cuándo | `error.message` |
| ------ | ------ | --------------- |
| 200 | Login exitoso | — |
| 401 | Credenciales inválidas | *Credenciales inválidas.* |
| 403 | Correo sin verificar | *Debes verificar tu email antes de iniciar sesión. Revisa tu bandeja de entrada.* |
| 422 | Body inválido | lista de errores por campo |
| 429 | Rate limit | *Demasiados intentos. Intenta de nuevo en 15 minutos.* |

`POST /api/v1/auth/refresh` — `{ "refreshToken": "eyJ..." }` → 200 con tokens nuevos, o 401.

---

## 🧪 Pruebas

**Backend — `be/src/tests/hu-002-login.test.ts` (8 tests)**
- responde exactamente igual a un correo inexistente y a una contraseña incorrecta
- 403 con el mensaje de verificar el email
- devuelve `role=client` y no expone la contraseña
- devuelve `role=staff` para una cuenta de staff
- permite iniciar sesión con el correo en mayúsculas y con espacios
- access token de 15 min y refresh de 7 días, con `sub` y `role`
- rechaza un access token usado como refresh token
- renueva la sesión con `/auth/refresh` y el nuevo access token funciona en `/users/me`

**Frontend — `fe/src/__tests__/components/LoginForm.test.tsx` (6 tests)**
- campos, validación sin llamar a la API, correo mal escrito, credenciales inválidas, entrega del perfil con su rol y estado de carga

### Prueba manual
1. Ir a http://localhost:5173/login y pulsar *"Iniciar sesión"* sin datos → errores junto a cada campo.
2. Entrar con un cliente verificado → `/app`. Entrar con un staff → `/staff`.
3. Fallar la contraseña 11 veces seguidas → *"Demasiados intentos…"*.

---

## 📂 Archivos involucrados

| Capa | Archivo | Cambio en esta HU |
| ---- | ------- | ----------------- |
| BE | `be/src/app.ts` | ✏️ mensaje del rate limit |
| BE | `be/src/modules/auth/auth.schema.ts` | ✏️ `loginSchema` normaliza antes de validar |
| BE | `be/src/modules/auth/auth.service.ts` | — (`loginUser`, `refreshTokens`) |
| BE | `be/src/utils/security.ts` | — (JWT) |
| BE | `be/src/tests/hu-002-login.test.ts` | 🆕 |
| FE | `fe/src/components/auth/LoginForm.tsx` | ✏️ validación |
| FE | `fe/src/pages/LoginPage.tsx` | — (redirección por rol) |
| FE | `fe/src/api/axios.ts` | — (refresh automático) |
| FE | `fe/src/__tests__/components/LoginForm.test.tsx` | 🆕 |
| Docs | `HU-002-login.md`, `RF-002-login.md` | ✏️ |

---

## 🏁 Definición de Hecho (DoD)

- [x] Todos los criterios de aceptación verificados.
- [x] Pruebas automáticas en verde.
- [x] Sin errores de lint y build correcto.
- [x] Mergeado a `develop` (`daa8330`).
- [x] Documentación actualizada.
- [ ] PR revisado por otro integrante en GitHub (pendiente).

## 🔎 Observaciones
- Los tokens se guardan en `localStorage`. Es simple, pero si la página sufriera un ataque XSS los tokens podrían robarse. Queda como mejora futura evaluar cookies `httpOnly`.
- Los tests desactivan el rate limit (`NODE_ENV=test`), así que RN-027 se prueba a mano.
