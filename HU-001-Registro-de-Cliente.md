# HU-001 — Registro de Cliente

> 👤 **Responsable:** Alvaro Espejo · 🌿 **Rama:** `feature/HU-001-registro-cliente` · 🔀 **Merge a develop:** `a02b80f`

## 📋 Identificación

| Campo              | Valor                                   |
| ------------------ | --------------------------------------- |
| **ID**             | HU-001                                  |
| **Título**         | Registro de cliente                     |
| **Módulo**         | Autenticación                           |
| **Prioridad**      | Alta                                    |
| **Estado**         | ✅ Terminada (en `develop`)              |
| **RF asociado**    | RF-001                                  |
| **Depende de**     | —                                       |
| **Habilita a**     | HU-002 (Login), HU-003 (Verificación de email) |
| **Responsable**    | Alvaro Espejo                           |
| **Commits**        | 6                                       |
| **Tests nuevos**   | 8 backend + 7 frontend                  |

---

## 📖 Historia

> **Como** dueño de una mascota,
> **quiero** crear una cuenta con mi documento, nombre, teléfono, correo y contraseña,
> **para** poder agendar citas, reportar síntomas de mi mascota y comprar productos en Super Amigos Grooming Spa.

---

## ✅ Criterios de Aceptación

| CA | Criterio | Estado | Cómo se verifica |
| -- | -------- | ------ | ---------------- |
| CA-001.1 | El formulario tiene documento, nombre, apellido, teléfono, correo, contraseña y confirmación | ✅ | `RegisterForm.test.tsx` |
| CA-001.2 | Teléfono vacío → *"El teléfono es obligatorio."* | ✅ **corregido** | `RegisterForm.test.tsx`, `hu-001-registro.test.ts` |
| CA-001.3 | Contraseña débil → indica **qué** requisito falta | ✅ **corregido** | `RegisterForm.test.tsx` |
| CA-001.4 | Contraseñas distintas → *"Las contraseñas no coinciden."* | ✅ | `RegisterForm.test.tsx` |
| CA-001.5 | Registro exitoso con rol `client` y aviso de revisar el correo | ✅ | ambos archivos de test |
| CA-001.6 | Correo o documento duplicado → *"El email o el documento ya están registrados."* | ✅ | ambos archivos de test |
| CA-001.7 | No puede iniciar sesión hasta verificar el correo | ✅ | `hu-001-registro.test.ts` |
| CA-001.8 | El enlace del correo activa la cuenta | ✅ | ver [[HU-003\|HU-003-Verificacion-de-Email]] |
| CA-001.9 | El botón *"Crear cuenta"* se deshabilita mientras carga | ✅ **corregido** | `RegisterForm.test.tsx` |

---

## 🛠️ Qué se desarrolló

La HU ya tenía una implementación base. Al compararla contra los criterios de aceptación se encontraron **3 brechas**, y se corrigieron:

### 1. El teléfono vacío no decía que era obligatorio (CA-001.2)
- **Antes:** con el teléfono vacío, el frontend y el backend respondían *"El teléfono debe tener entre 7 y 15 dígitos."*
- **Ahora:** si está vacío o no se envía, responden *"El teléfono es obligatorio."*. El mensaje de dígitos queda solo para un teléfono mal escrito.
- **Archivos:** `be/src/modules/auth/auth.schema.ts`, `fe/src/components/auth/RegisterForm.tsx`

### 2. 🐞 El botón "Crear cuenta" no se deshabilitaba al enviar (CA-001.9)
- **Causa:** el botón recibía `disabled={!acceptedLegal}`. El componente `<Button>` usa `disabled ?? isLoading`, así que al pasarle `false` se anulaba el deshabilitado automático mientras cargaba. Resultado: **se podía enviar el registro dos veces**.
- **Solución:** `disabled={!acceptedLegal || isLoading}`.

### 3. La contraseña débil mostraba un mensaje genérico (CA-001.3)
- **Antes:** *"La contraseña debe tener 8+ caracteres, mayúscula, minúscula y número."*, aunque solo faltara una cosa.
- **Ahora:** lista solo lo que falta, por ejemplo *"A la contraseña le falta: una mayúscula, un número."*
- **Nuevo archivo:** `fe/src/utils/password.ts` con `getMissingPasswordRequirements()`, reutilizable en otros formularios.

---

## 🧾 Commits

| # | Hash | Tipo | Mensaje | Archivos | Líneas |
| - | ---- | ---- | ------- | -------- | ------ |
| 1 | `4a9e57e` | feat | mensaje de teléfono obligatorio en el registro (CA-001.2) | `auth.schema.ts`, `RegisterForm.tsx` | +11 −2 |
| 2 | `4057448` | fix | deshabilitar 'Crear cuenta' mientras se envía el registro (CA-001.9) | `RegisterForm.tsx` | +4 −1 |
| 3 | `f1639f4` | feat | indicar qué requisito de la contraseña falta (CA-001.3) | `RegisterForm.tsx`, `utils/password.ts` | +20 −2 |
| 4 | `aa706ed` | test | pruebas del formulario de registro | `RegisterForm.test.tsx` | +142 |
| 5 | `e34a96c` | docs | estado, responsable y mensajes reales de la API | `HU-001…md`, `RF-001…md` | +29 −15 |
| 6 | `abb4399` | test | pruebas de aceptación del registro de cliente | `hu-001-registro.test.ts` | +107 |

**Autor de todos los commits:** Alvaro Enrique `<alvaroespejo2006@gmail.com>`

```bash
# Ver los commits de esta HU
git log --oneline develop..feature/HU-001-registro-cliente   # (antes del merge)
git log --oneline 851616f..feature/HU-001-registro-cliente   # (después del merge)
```

---

## 📏 Reglas de Negocio

| ID     | Regla                                                                                   |
| ------ | --------------------------------------------------------------------------------------- |
| RN-001 | El `email` debe tener formato válido y ser **único**. Se guarda en minúsculas.           |
| RN-002 | El `documentId` (cédula) debe ser **único** y tener entre 4 y 20 dígitos.               |
| RN-003 | El `phone` es **obligatorio** (7 a 15 dígitos).                                          |
| RN-004 | `firstName` y `lastName`: entre 2 y 100 caracteres, solo letras.                         |
| RN-005 | `password`: mínimo 8 caracteres, al menos 1 mayúscula, 1 minúscula y 1 número.           |
| RN-006 | La contraseña se guarda como **hash bcrypt (12 rondas)**.                                |
| RN-007 | El usuario creado aquí **siempre** recibe `role = client`, aunque el body envíe otro.    |
| RN-008 | El usuario se crea con `isEmailVerified = false`.                                        |
| RN-009 | El token de verificación expira en **24 horas**.                                         |
| RN-010 | El token de verificación es de **un solo uso**.                                          |
| RN-011 | La respuesta nunca incluye `hashedPassword`.                                             |

---

## 🔄 Flujo técnico

```
RegisterForm.tsx ──(valida en el cliente)──▶ authApi.register()
      │
      ▼
POST /api/v1/auth/register
      │
      ├─ validate(registerSchema) ──── falla ──▶ 422 VALIDATION_ERROR
      ├─ ¿email o documento existen? ── sí ────▶ 409 CONFLICT
      ├─ bcrypt.hash(password, 12)
      ├─ INSERT users (role=client, isEmailVerified=false)
      ├─ INSERT email_verification_tokens (expira en 24 h)
      ├─ envía correo → {FRONTEND_URL}/verify-email?token=...
      ▼
201 { success: true, data: { ...usuario sin hashedPassword } }
```

---

## 🔌 Contrato de la API

`POST /api/v1/auth/register` — sin autenticación.

**Request**
```json
{
  "documentId": "1012345678",
  "firstName": "Laura",
  "lastName": "Gómez",
  "phone": "3001234567",
  "email": "laura@example.com",
  "password": "Secreta123"
}
```

**201 — creado**
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "documentId": "1012345678",
    "firstName": "Laura",
    "lastName": "Gómez",
    "phone": "3001234567",
    "email": "laura@example.com",
    "role": "client",
    "isEmailVerified": false,
    "createdAt": "2026-10-16T12:00:00.000Z"
  }
}
```

**409 — duplicado**
```json
{ "success": false, "error": { "code": "CONFLICT", "message": "El email o el documento ya están registrados." } }
```

| Código | Cuándo                              |
| ------ | ----------------------------------- |
| 201    | Registro exitoso                     |
| 409    | Email o documento ya registrados     |
| 422    | Algún campo no pasa la validación    |
| 429    | Superó el rate limit de `/auth`      |

---

## 🧪 Pruebas

**Backend — `be/src/tests/hu-001-registro.test.ts` (8 tests)**
- retorna 409 si el documento ya está registrado con otro correo
- retorna 409 si el correo ya existe escrito con otras mayúsculas
- retorna 422 *"El teléfono es obligatorio."* si el teléfono está vacío
- retorna 422 *"El teléfono es obligatorio."* si no se envía el teléfono
- crea al usuario como `client` sin verificar aunque el body envíe `role=staff`
- guarda la contraseña como hash bcrypt de 12 rondas
- crea un token de verificación de un solo uso que expira en 24 h
- bloquea el login con 403 mientras el correo no esté verificado

**Frontend — `fe/src/__tests__/components/RegisterForm.test.tsx` (7 tests)**
- CA-001.1, CA-001.2, CA-001.3, CA-001.4, CA-001.5, CA-001.6 y CA-001.9

```bash
cd be && pnpm vitest run src/tests/hu-001-registro.test.ts
cd fe && pnpm vitest run src/__tests__/components/RegisterForm.test.tsx
```

### Prueba manual
1. `docker compose up -d` y abrir http://localhost:5173/register
2. Dejar el teléfono vacío → debe decir *"El teléfono es obligatorio."*
3. Contraseña `secreta` → debe decir *"A la contraseña le falta: al menos 8 caracteres, una mayúscula, un número."*
4. Registro válido → el botón muestra el spinner y no se puede volver a pulsar.
5. Abrir Mailpit (http://localhost:8025) → debe estar el correo con el enlace de verificación.

---

## 📂 Archivos involucrados

| Capa | Archivo | Cambio en esta HU |
| ---- | ------- | ----------------- |
| BE | `be/src/modules/auth/auth.schema.ts` | ✏️ mensaje de teléfono obligatorio |
| BE | `be/src/modules/auth/auth.service.ts` | — (registro y token) |
| BE | `be/src/tests/hu-001-registro.test.ts` | 🆕 |
| FE | `fe/src/components/auth/RegisterForm.tsx` | ✏️ teléfono, contraseña, botón |
| FE | `fe/src/utils/password.ts` | 🆕 |
| FE | `fe/src/__tests__/components/RegisterForm.test.tsx` | 🆕 |
| Docs | `docs/requisitos/HUs/HU-001-registro-cliente.md`, `RFs/RF-001-registro-cliente.md` | ✏️ |

---

## 🏁 Definición de Hecho (DoD)

- [x] Todos los criterios de aceptación verificados.
- [x] Pruebas automáticas en verde (backend 80/80, frontend 52/52 en `develop`).
- [x] Sin errores de lint (`pnpm lint` en `be/` y `fe/`).
- [x] Build del frontend sin errores (`pnpm build`).
- [x] Mergeado a `develop` (`a02b80f`).
- [x] Documentación (HU, RF y wiki) actualizada.
- [ ] PR revisado por otro integrante en GitHub (pendiente: la rama aún no está subida).
