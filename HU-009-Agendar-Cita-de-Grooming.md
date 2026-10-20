# HU-009 — Agendar Cita de Grooming (🟢)

> 👤 **Responsable:** Alvaro Espejo · 🌿 **Rama:** `feature/HU-009-cita-grooming` · 🔀 **Merge a develop:** `70b13aa`

## 📋 Identificación

| Campo              | Valor                                   |
| ------------------ | --------------------------------------- |
| **ID**             | HU-009                                  |
| **Título**         | Agendar cita de grooming                |
| **Módulo**         | Semáforo                                |
| **Prioridad**      | Alta                                    |
| **Estado**         | ✅ Terminada (en `develop`)              |
| **RF asociado**    | RF-009                                  |
| **Depende de**     | HU-012 (mascotas registradas), HU-014 (catálogo de servicios) |
| **Responsable**    | Alvaro Espejo                           |
| **Commits**        | 8                                       |
| **Tests nuevos**   | 11 backend + 10 frontend                |
| **Variable nueva** | `BUSINESS_TIMEZONE` (por defecto `America/Bogota`) |

---

## 📖 Historia

> **Como** cliente,
> **quiero** elegir la opción verde del semáforo y agendar una cita seleccionando una de mis mascotas registradas, el servicio, la fecha y la hora,
> **para** reservar un turno de grooming sin tener que llamar o ir presencialmente al local.

---

## ✅ Criterios de Aceptación

| CA | Criterio | Estado | Cómo se verifica |
| -- | -------- | ------ | ---------------- |
| CA-009.1 | Veo las tres opciones del semáforo | ✅ | `AppointmentPage.test.tsx` |
| CA-009.2 | Formulario con mis mascotas, servicio, fecha y hora | ✅ | `AppointmentPage.test.tsx` |
| CA-009.2b | Sin mascotas → aviso para acercarse a GroomingSpa | ✅ **corregido** | `AppointmentPage.test.tsx` |
| CA-009.3 | Hoy o antes → *"La cita debe ser a partir de mañana"* | ✅ **corregido** (bug de zona horaria) | ambos archivos de test |
| CA-009.4 | Fuera de 9:00–18:00 → *"La hora debe estar entre las 9:00am y las 6:00pm"* | ✅ **corregido** | ambos archivos de test |
| CA-009.5 | Éxito → la cita quedó *pendiente* y la confirmarán | ✅ **corregido** | ambos archivos de test |
| CA-009.6 | "Mis citas" con el estado de cada una | ✅ **corregido** | ambos archivos de test |

---

## 🛠️ Qué se desarrolló

### 1. 🐞 Desde las 7:00 p.m. no se podía agendar para mañana (CA-009.3)
- **Causa:** "mañana" se calculaba en **UTC**, tanto en el backend (`minimumAllowedDate`) como en el selector de fecha (`toISOString()`). Colombia está en UTC-5: a las 7:30 p.m. del 19 de octubre, en UTC ya es el 20, así que "mañana" pasaba a ser el **21** y la cita del 20 se rechazaba.
- **Solución:**
  - Backend: nuevo `be/src/utils/dates.ts` que calcula "hoy" en la zona horaria del negocio (`BUSINESS_TIMEZONE`, por defecto `America/Bogota`).
  - Frontend: la fecha mínima se arma con la fecha **local** del navegador.
  - Una prueba congela el reloj a las 7:30 p.m. de Colombia y agenda para el día siguiente. **Con el código anterior esa prueba falla con 400.**

### 2. 🐞 Los errores de validación se veían como JSON (toda la app)
- **Causa:** el middleware `validate` del backend responde 422 con `message` = `'[{"field":"date","message":"..."}]'`, y las pantallas lo mostraban tal cual.
- **Solución:** `fe/src/api/axios.ts` convierte ese JSON en las frases legibles. El contrato del backend no cambió. Esto mejora **todos** los formularios de la app.

### 3. La pantalla no validaba fecha ni hora (CA-009.3, CA-009.4)
- Antes no había validación en el navegador: el error llegaba del servidor y con otro texto (*"…no se permite hoy ni fechas anteriores"*). Ahora cada campo muestra el mensaje exacto de la HU, y el backend usa el mismo texto, con los códigos `DATE_TOO_SOON` y `OUTSIDE_BUSINESS_HOURS`.

### 4. Mensajes de la HU (CA-009.5, CA-009.6, CA-009.2b)
- Éxito: *"¡Cita agendada! Quedó en estado pendiente y te contactaremos para confirmarla."* Antes no decía "pendiente".
- Una cita `completed` se muestra como **"Atendida"**, como dice la HU (`StatusBadge` ahora acepta `label`).
- 🐞 **"Mis citas"** buscaba el nombre del servicio en el catálogo de servicios **activos**: si el staff desactivaba un servicio, sus citas aparecían como "Servicio". Ahora `GET /appointments/me` trae `pet` y `service` con su nombre.
- 🐞 Si se entraba a `/app/cita` escribiendo la URL sin tener mascotas, se veía un formulario con el selector vacío. Ahora se muestra el aviso.
- 🐞 En el menú del semáforo, un error de red se mostraba como *"Todavía no tienes mascotas registradas"*. Ahora muestra el error.

---

## 🧾 Commits

| # | Hash | Tipo | Mensaje | Archivos | Líneas |
| - | ---- | ---- | ------- | -------- | ------ |
| 1 | `c55d3c1` | fix | mostrar los mensajes de validación del backend en vez del JSON | `api/axios.ts` | +18 −1 |
| 2 | `b308a27` | fix | la fecha mínima de la cita se calcula con la hora de Colombia, no UTC | `utils/dates.ts`, `config.ts`, `appointments.service.ts`, `.env.example` | +39 −6 |
| 3 | `7ef4ed9` | feat | "Mis citas" incluye el nombre de la mascota y del servicio | `appointments.service.ts`, `api/appointments.ts`, `types/appointments.ts` | +24 −4 |
| 4 | `bcdd789` | fix | validaciones con los mensajes de la HU, fecha local, cita "pendiente" y aviso sin mascotas | `AppointmentPage.tsx`, `StatusBadge.tsx` | +200 −126 * |
| 5 | `e9fb08f` | fix | un error al cargar las mascotas no se muestra como "no tienes mascotas" | `ClientHomePage.tsx` | +13 −1 |
| 6 | `0c05b65` | test | pruebas de aceptación de agendar cita de grooming | `hu-009-cita-grooming.test.ts` | +171 |
| 7 | `b5fb262` | test | pruebas del semáforo, de agendar cita y de los mensajes de validación | `AppointmentPage.test.tsx`, `axios-errors.test.ts` | +251 |
| 8 | `ac8f402` | docs | zona horaria del negocio, códigos 400, mensajes reales y "Mis citas" con nombres | `HU-009…md`, `RF-009…md` | +26 −9 |

\* La mayor parte de esas líneas es sangría: el formulario quedó dentro de la condición "¿tiene mascotas?". Sin contar espacios, son +101 −27.

**Autor de todos los commits:** Alvaro Enrique `<alvaroespejo2006@gmail.com>`

> ⚠️ **Variable nueva:** `BUSINESS_TIMEZONE` (opcional, por defecto `America/Bogota`). Ya está en `be/.env.example`.

---

## 📏 Reglas de Negocio

| ID     | Regla |
| ------ | ----- |
| RN-090 | Solo un cliente puede agendar. |
| RN-091 | La mascota debe ser del cliente autenticado (403 si es de otro). |
| RN-092 | La cita es como mínimo para mañana, **en la hora de Colombia** *(corregido)*. |
| RN-093 | Hora entre 9:00 y 18:00 (ambas incluidas). |
| RN-094 | El servicio debe existir y estar activo. |
| RN-095 | Toda cita nace `pending`. |
| RN-098 | El precio se calcula y se congela al agendar. |

> **Decisión del equipo:** el RF decía 422 para fecha y hora. Como son reglas de negocio (dependen del reloj y del horario) y no de formato, responden **400**, igual que las demás reglas. Se actualizó el RF.

---

## 🔄 Flujo técnico

```
/app ──▶ GET /pets/me ── error ──▶ muestra el error (no "sin mascotas")
           └─ [] ──▶ 🟢 y 🟡 deshabilitados + aviso CA-009.2b

/app/cita ──▶ sin mascotas ──▶ aviso, sin formulario
   enviar ──▶ validateForm (navegador)
                fecha < mañana local ──▶ "La cita debe ser a partir de mañana"
                hora fuera de 09:00–18:00 ──▶ "La hora debe estar entre…"
         ──▶ POST /appointments
                petId de otro cliente ──▶ 403
                fecha < addDays(hoy en America/Bogota, 1) ──▶ 400 DATE_TOO_SOON
                hora fuera de horario ──▶ 400 OUTSIDE_BUSINESS_HOURS
                servicio inactivo ──▶ 404
                mascota con condición que bloquea ──▶ 409 → enlace a 🟡
                201 { status: "pending", totalPrice, … }
         ──▶ "¡Cita agendada! Quedó en estado pendiente…"
         ──▶ GET /appointments/me ──▶ [{ …, pet: {name}, service: {name} }]
```

---

## 🧪 Pruebas

**Backend — `be/src/tests/hu-009-cita-grooming.test.ts` (11 tests)**
- cita para mañana → 201 `pending` con precio
- hoy → 400 `DATE_TOO_SOON` con el texto de la HU
- **19:30 en Colombia → se puede agendar para el día siguiente** (reloj congelado)
- 08:59, 18:01 y 20:00 → 400; 09:00 y 18:00 → 201
- mascota de otro cliente → 403; servicio inactivo → 404
- "Mis citas" trae nombres y estado aunque el servicio ya no esté activo

**Frontend — `AppointmentPage.test.tsx` (7) + `axios-errors.test.ts` (3)**
- semáforo con sus 3 enlaces; error de red ≠ "sin mascotas"
- sin mascotas, hoy, fuera de horario, éxito con "pendiente", y "Mis citas" con Pendiente / Confirmada / Atendida / Cancelada
- el JSON del 422 se convierte en frases, sin repetir mensajes

### Prueba manual
1. Como staff, registrar una mascota para un cliente (HU-012) y crear un servicio (HU-014).
2. Como ese cliente: 🟢 → elegir **hoy** → *"La cita debe ser a partir de mañana"*.
3. Elegir mañana a las 19:00 → *"La hora debe estar entre las 9:00am y las 6:00pm"*.
4. Elegir mañana a las 10:00 → mensaje de "pendiente" y la cita aparece en "Mis citas".
5. **Después de las 7:00 p.m.**, repetir el paso 4: ahora sí deja agendar para mañana.

---

## 📂 Archivos involucrados

| Capa | Archivo | Cambio en esta HU |
| ---- | ------- | ----------------- |
| BE | `be/src/utils/dates.ts` | 🆕 `todayInBusinessTimezone`, `addDays` |
| BE | `be/src/config.ts`, `be/.env.example` | 🆕 `BUSINESS_TIMEZONE` |
| BE | `be/src/modules/appointments/appointments.service.ts` | ✏️ fecha mínima, mensajes y códigos, "Mis citas" con nombres |
| BE | `be/src/tests/hu-009-cita-grooming.test.ts` | 🆕 |
| FE | `fe/src/api/axios.ts` | ✏️ `readableMessage` |
| FE | `fe/src/pages/client/AppointmentPage.tsx` | ✏️ validaciones, fecha local, mensajes, aviso |
| FE | `fe/src/pages/client/ClientHomePage.tsx` | ✏️ error de carga |
| FE | `fe/src/components/ui/StatusBadge.tsx` | ✏️ prop `label` |
| FE | `fe/src/api/appointments.ts`, `fe/src/types/appointments.ts` | ✏️ `MyAppointment` |
| FE | `fe/src/__tests__/pages/AppointmentPage.test.tsx`, `fe/src/__tests__/api/axios-errors.test.ts` | 🆕 |
| Docs | `HU-009…md`, `RF-009…md` | ✏️ |

---

## 🏁 Definición de Hecho (DoD)

- [x] Todos los criterios de aceptación verificados.
- [x] Pruebas automáticas en verde.
- [x] Sin errores de lint y build correcto.
- [x] Mergeado a `develop` (`70b13aa`).
- [x] Documentación actualizada.
- [ ] PR revisado por otro integrante en GitHub (pendiente).
