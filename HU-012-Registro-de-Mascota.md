# HU-012 — Registro de Mascota

> 👤 **Responsable:** Duvan Doncel · 🌿 **Rama:** `feature/HU-012-registro-mascota` · 🔀 **Merge a develop:** `36a76ff`

## 📋 Identificación

| Campo              | Valor                                   |
| ------------------ | --------------------------------------- |
| **ID**             | HU-012                                  |
| **Título**         | Registro de mascota                     |
| **Módulo**         | Mascotas                                |
| **Prioridad**      | Alta                                    |
| **Estado**         | ✅ Terminada (en `develop`)              |
| **RF asociado**    | RF-012                                  |
| **Depende de**     | HU-001 (cliente registrado), HU-008 (cuenta de staff) |
| **Responsable**    | Duvan Doncel                            |
| **Commits**        | 5                                       |
| **Tests nuevos**   | 8 backend + 4 frontend                  |

---

## 📖 Historia

> **Como** miembro del staff,
> **quiero** registrar la mascota de un cliente con sus datos básicos,
> **para** que ese cliente pueda luego agendar citas y reportar síntomas desde la app.

---

## ✅ Criterios de Aceptación

| CA | Criterio | Estado | Cómo se verifica |
| -- | -------- | ------ | ---------------- |
| CA-012.1 | Campos nombre, especie, raza, género y edad | ✅ **corregido** (nombre vacío, sexo libre) | ambos archivos de test |
| CA-012.2 | Cliente inexistente → *"Cliente no encontrado."* | ✅ | ambos archivos de test |
| CA-012.3 | La mascota queda en el listado de ese cliente | ✅ **mejorado** | ambos archivos de test |

---

## 🛠️ Qué se desarrolló

### 1. 🐞 Se podía registrar una mascota sin nombre (CA-012.1)
- **Causa:** `name: z.string().min(1).max(100).trim()`. Igual que en HU-010, `"   "` pasaba `min(1)` y después quedaba en `""`.
- **Solución:** `.trim()` primero. Además, la pantalla valida el nombre antes de enviar.

### 2. El sexo era texto libre (CA-012.1)
- **Problema:** se podía guardar `"M"`, `"macho"`, `"Macho "` o cualquier otro texto, y eso después dificulta filtrar o mostrar la información.
- **Solución:** el backend acepta solo `macho` o `hembra`, sin importar mayúsculas. Un valor vacío cuenta como "sin especificar". En la pantalla el campo pasó a ser una lista (*Sin especificar / Macho / Hembra*). Las mascotas ya registradas con otro texto se pueden seguir editando: el campo aparece en "Sin especificar".

### 3. Mensajes en inglés y validaciones de edad y peso
- Una edad con decimales respondía *"Expected integer, received float"*. Ahora: *"La edad debe ser un número entero de años."*
- La edad va de 0 a 40 años (antes el máximo era 100) y el peso debe ser mayor a 0. Cada error aparece debajo de su campo.

### 4. Listado del cliente (CA-012.3)
- El listado ahora muestra también el **sexo y la edad** (*"Canina, Criollo, macho, 3 años"*).
- Si el listado no se puede cargar, se muestra el error. Antes quedaba vacío, como si el cliente no tuviera mascotas.

---

## 🧾 Commits

| # | Hash | Tipo | Mensaje | Archivos | Líneas |
| - | ---- | ---- | ------- | -------- | ------ |
| 1 | `e5c86ac` | fix | nombre de solo espacios, sexo macho/hembra y mensajes en español | `pets.schema.ts` | +37 −5 |
| 2 | `40d6e6d` | fix | validar el formulario, sexo como lista y errores de carga del listado | `StaffPetsPage.tsx` | +64 −12 |
| 3 | `a56e276` | test | pruebas de aceptación del registro de mascota | `hu-012-registro-mascota.test.ts` | +171 |
| 4 | `b8a9f18` | test | pruebas del registro de mascota desde el panel de staff | `StaffPetsPage.test.tsx` | +125 |
| 5 | `aad6e0d` | docs | nombre sin espacios, sexo macho/hembra, rango de edad y listado | `HU-012…md`, `RF-012…md` | +11 −4 |

**Autor de todos los commits:** Duvan-Doncel `<valentinapaiba1227@gmail.com>`

---

## 📏 Reglas de Negocio

| ID     | Regla |
| ------ | ----- |
| RN-120 | Solo el staff registra mascotas. |
| RN-121 | `clientId` debe ser un usuario con `role = 'client'` (si es staff → 404). |
| RN-122 | `name` obligatorio, sin contar los espacios *(corregido)*. |
| RN-123 / RN-126 | `species`: `canina` o `felina`, elegida de una lista. |
| RN-125 | `pathology` vacía se guarda como "No aplica". |
| RN-130 | *(nueva)* `gender`: `macho` o `hembra` (opcional). |
| RN-131 | *(nueva)* `age` entero de 0 a 40; `weight` mayor a 0; mensajes en español. |

---

## 🔄 Flujo técnico

```
/staff/mascotas
  buscar cliente ──▶ GET /staff/clients?q=… ──▶ elegir ──▶ GET /pets?clientId=…
  Registrar ──▶ validateForm: nombre (trim), especie, edad entera 0–40, peso > 0
           ──▶ POST /pets { clientId, name, species, breed, gender, age, … }
                 cliente no existe o es staff ──▶ 404 "Cliente no encontrado."
                 nombre de solo espacios ──▶ 422 "El nombre de la mascota es requerido."
                 sexo ≠ macho/hembra ──▶ 422
                 201 ──▶ "Mascota registrada correctamente."
           ──▶ GET /pets?clientId=… ──▶ "Max — Canina, Criollo, macho, 3 años"
  El cliente la ve en GET /pets/me ──▶ selector de 🟢 y 🟡
```

---

## 🧪 Pruebas

**Backend — `be/src/tests/hu-012-registro-mascota.test.ts` (8 tests)**
- se registra con los datos de la HU (nombre recortado, sexo normalizado) y aparece en `/pets/me` y en `/pets?clientId=`
- 404 con un cliente inexistente y con el id de un staff
- 422 con un nombre de solo espacios (no se guarda), un sexo inválido y una edad con decimales; un sexo vacío queda `null`
- un cliente no puede registrar → 403

**Frontend — `fe/src/__tests__/pages/StaffPetsPage.test.tsx` (4 tests)**
- campos de la HU, validación de nombre y especie, error "Cliente no encontrado." y la mascota en el listado

### Prueba manual
1. Como staff: **Registrar mascota** → buscar un cliente por nombre → elegirlo.
2. Dejar el nombre con espacios y la especie vacía → errores debajo de cada campo.
3. Registrar *Max*, canina, criollo, macho, 3 años → aparece en el listado.
4. Iniciar sesión como ese cliente → 🟢 y 🟡 ya están habilitados y Max aparece en el selector.

---

## 📂 Archivos involucrados

| Capa | Archivo | Cambio en esta HU |
| ---- | ------- | ----------------- |
| BE | `be/src/modules/pets/pets.schema.ts` | ✏️ `name`, 🆕 `PET_GENDERS`, mensajes de `age`/`weight` |
| BE | `be/src/tests/hu-012-registro-mascota.test.ts` | 🆕 |
| FE | `fe/src/pages/staff/StaffPetsPage.tsx` | ✏️ validaciones, lista de sexo, listado, errores de carga |
| FE | `fe/src/__tests__/pages/StaffPetsPage.test.tsx` | 🆕 |
| Docs | `HU-012…md`, `RF-012…md` | ✏️ |

---

## 🏁 Definición de Hecho (DoD)

- [x] Todos los criterios de aceptación verificados.
- [x] Pruebas automáticas en verde.
- [x] Sin errores de lint y build correcto.
- [x] Mergeado a `develop` (`36a76ff`).
- [x] Documentación actualizada.
- [ ] PR revisado por otro integrante en GitHub (pendiente).
